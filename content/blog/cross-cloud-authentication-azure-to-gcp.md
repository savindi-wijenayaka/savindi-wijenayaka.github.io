---
title: "Cross-cloud authentication: how an Azure job calls a Google Cloud service with no keys"
slug: "cross-cloud-authentication-azure-to-gcp"
date: "2026-11-26"
excerpt: "How a job on Azure calls a private service on Google Cloud with no stored keys, and the token exchanges that make it work."
tags: ["Authentication", "Google Cloud", "Azure", "Workload Identity Federation"]
source: "native"
mediumUrl: ""
featured: false
coverImage: "/assets/blog/cross-cloud.webp"
---

Hola readers! Today we are going to talk about something that gave me quite a headache: how a service in one cloud proves its identity to a service in another cloud.

Recently, I was responsible for designing an ML service on Google Cloud, which is called by a job running on Azure. There were no stored keys, and both services were inside private networks.

Inside a single cloud, one authority handles everything, so authentication is easy. Across two clouds, nobody holds that role. Do we trust Azure, or do we trust GCP? Neither can vouch for the other alone, so they trade tokens, several in a row, like a couple dance.

Although the docs explain each piece on its own, they sadly don't give the whole picture. Grasping the overall concept was the hardest part for me, much harder than the code. So I went down a rabbit hole to find out how things work, and the why behind the how. This is a little write-up that gives you the full picture, so you do not have to go down that same rabbit hole.

One note before we start: I will assume Service A (the Azure job) can already reach Google's endpoints. Networking is a separate topic, and today is all about cross-cloud trust. Let me tell you today's outline first:

1. Why does single-cloud auth feel easy?
2. Why is cross-cloud different?
3. The visitor badge
4. The setup
5. The full chain
6. Fantastic bugs and where to find them

Let's dive into it.

### Why does single-cloud auth feel easy?

Inside one cloud, one authority knows everyone. Start with a person. When you log in to a cloud console, the cloud knows who you are and decides what you are allowed to touch. That is your ***user identity***.

Programs need the same thing. A ***workload*** is a program running in the cloud, like a job or an ML service, and nobody is sitting there to type a password for it. So it gets an identity of its own, a bit like an employee ID card: your company prints the card, and your company's own doors check it. Google Cloud calls this identity a ***service account*** (SA). Azure calls it a ***service principal*** (SP). Either way, the platform already knows which identity is attached to the workload, so the workload just asks it for a token, and the receiving service trusts that token because the same platform issued it. You give the account permission to do things, attach it to the workload, and it works.

For example, say a nightly job needs to read files from a storage bucket. You give the job's account permission to read that one bucket and nothing else. When the job runs, it shows its token. The storage service confirms the token was issued by the cloud's own ***identity provider*** (IdP), then checks that this account is allowed to read that bucket. One authority, one token: easy!

### Why is cross-cloud different?

Let's set the scene. Service B lives on Google Cloud, and Service A lives on Azure. Service A has an Azure identity, a service principal (SP). Service B only recognises Google identities, which are service accounts (SAs). So as far as Google is concerned, an Azure workload is a complete outsider. It does not matter who Service A is in Azure; Google has never heard of it.

#### The easy way

The simple option is to create a long-lived key for a Google service account and place it inside Service A. Service A sends a token made from that key with every call, and Service B validates it to establish authentication and authorisation. It works.

#### Why I did not do it

I did not want a long-lived Google key sitting inside Service A. It is a vulnerability, and a bad idea. Here is why:

- A key is just a file. Whoever holds a copy can act as that service account, from anywhere, until someone notices and revokes it.
- It has to be stored and rotated on Service A's side.
- A leak is easy to miss.
- Google's own docs caution against service account keys.

Think of it like handing out a spare key to your house. You can never be sure how many copies exist or who is holding them. A visitor pass that stops working by evening feels like a much safer deal.

![One cloud vs cross-cloud](/assets/blog/cross-cloud-authentication-azure-to-gcp-fig1-one-cloud-vs-two.png)

*Figure 1: One cloud vs cross-cloud*

#### What I did instead

The fix is a short-lived token. It expires on its own, so every problem above goes away. There is nothing to rotate, and a stolen token is useless after a short while.

But for this to work, Google has to agree to trust Azure's identity service, and in return it hands out its own short-lived token. The answer is ***federation***. If your mind slipped to federated learning, that is a good thing. Loosely, both let independent parties cooperate without handing over their private thing: data there, credentials here.

In simple terms, Google agrees to trust tokens issued by Azure's identity service (***Entra***, formerly Azure AD). Then it swaps a short-lived Entra token for a short-lived Google one. An Entra token is just a signed, short-lived proof of who the caller is. Google calls this ***Workload Identity Federation***.

Nothing permanent is stored, and every token expires quickly. Yes! It is as simple as that.

But hey, there is a price. You now deal with several tokens in a row, and each one proves something slightly different. That chain is what confused me when I started this architecture design, so let's walk through it step by step.

### The visitor badge

Think of Service A as a visitor who works for one company (Azure), trying to enter a building B owned by another (Google). The building only accepts badges printed by Google, and its doors recognise only staff members, never visitors.

So the visitor does three things.

1. **Ask the Azure ID office for a temporary card.**
2. **Show that card at Google's front desk.** The desk has a standing agreement with Azure, set up in advance, to trust visitors carrying Azure-issued short-lived ID cards. So it believes the temporary card presented to it and hands over a visitor pass. The visitor is still an outsider, but now a known one.
3. **Take the pass to Google's badge printer.** Google keeps a rule on file, written in advance by whoever set this up, stating that this visitor is allowed to act as a particular staff member. That is ***impersonation***. In simple terms, the visitor does not become that staff member, but borrows their access for a short time. So the printer prints a badge carrying the staff member's number, addressed to this one building, and it expires soon.

Now the visitor goes to the door. There are two guards:

- **Guard 1** is building security, and checks three things: is the badge really from Google, is it addressed to this building, and is this staff member allowed in at all?
- **Guard 2** sits at the reception desk inside. They check the badge again, then look up the staff member's number on the list of staff members allowed into that building. They use the number, not the name, because a new employee can share a name with someone who left, but never the same number. We will see why that matters later.

With two guards, a mistake at one door prevents the wrong person from getting in.

![The visitor badge analogy and how it relates to the real scenario](/assets/blog/cross-cloud-authentication-azure-to-gcp-fig2-visitor-badge.png)

*Figure 2: The visitor badge analogy and how it relates to the real scenario*

### The setup

Before anything runs, a few things have to exist. We will focus on the concepts here, not the commands. I put them in a fancy illustration so they don't read like boring text. Check out Figure 3.

![Setup and configs](/assets/blog/cross-cloud-authentication-azure-to-gcp-fig3-setup.png)

*Figure 3: Setup and configs*

One thing to clarify is that a ***managed identity*** is a special kind of service principal that Azure creates for you and whose credentials Azure manages, so there is no secret for you to store.

### The full chain

When the client job (Service A) starts, it reads those settings and builds an HTTP client around a token provider. Nothing is authenticated at this point; that happens on the first request.

Let's say the client now wants to call Service B. First, it has to sort out authentication. It makes three calls to get a short-lived token, one that Google Cloud's Service B will accept. Then, with that token in hand, the actual API request goes out to Service B. Service B checks the token for both authentication and authorisation, and only if both pass does the response come back. Here is the flow:

![The token dance, step by step full flow](/assets/blog/cross-cloud-authentication-azure-to-gcp-fig4-full-chain.png)

*Figure 4: The token dance, step by step full flow*

Follow the arrow colours in the figure, because each colour is one token. Let's walk through it step by step.

#### Step 0: Set up in advance

Everything from the previous section is already in place before the first request. The key point is that Google trusts Entra, with no secret shared, only a rule. That is why no secret is stored anywhere in the chain.

#### Step 1: Service A asks Azure for a token

Say Service A serves the managed identity token through its own identity endpoint, not IMDS (Instance Metadata Service). Google's ready-made credential config reads IMDS, so it does not work here. In my case, I wrote a small token supplier that hands the Google auth library a fresh Entra token whenever it asks for one.

#### Step 2: Swap the Entra token for a federated token at STS

The Entra token goes to `sts.googleapis.com`. Google checks it against the provider I configured and returns a federated access token. With the federated token in hand, Service A is now a federated principal as far as Google Cloud IAM is concerned.

> A federated principal is an external user, workload, or set of identities managed by a third-party identity provider (IdP), which is granted access to Google Cloud resources through identity federation rather than a native Google-managed account.

In simple terms, Google does not know Service A as one of its own accounts. However, it knows it as an Azure identity it was told to trust in Step 0.

But Service A has no access yet. It is still just that managed identity, and it can't call Service B yet.

#### Step 3: Impersonation of the service account

Now comes the impersonation step. Service A calls `iamcredentials.googleapis.com` and asks for an ID token for the service account that has access to Service B. Service A borrows that service account's access; it does not become it. The request carries Service B's audience and asks for the service account's email to be included.

What comes back is a Google-signed JWT with these claims:

- **Issuer:** `accounts.google.com`
- **Audience:** Service B's
- **Subject:** the service account's numeric unique ID
- **Expiry:** the token's own `exp`

One important note: only the first request pays for steps 1 to 3. After that, the token is cached and renewed 5 minutes before it expires. Without this, the client would spend more time resolving tokens than doing the work it was meant to do.

Voila! Three calls done, and Service A holds a Google ID token that is capable of invoking Service B.

#### Step 4: The classic API call

The token provider attaches `Authorization: Bearer <token>`, but only when the request host is Service B's host. For any other host it returns an empty token, so no header is sent and the token cannot reach other services.

The request now meets the two gates from the badge story:

- **Gate 1** belongs to the platform. A request it refuses never reaches Service B (or in simpler terms, your app), so nothing appears in your logs and the failure is easy to miss.
- **Gate 2** is your own code, and this is where the next few steps happen.

#### Step 5: Fetch Google's public keys

Gate 2 fetches Google's public keys from `www.googleapis.com/oauth2/v3/certs`. It caches them, limits how often it refetches and uses a short timeout. Then it verifies the signature, issuer, audience and expiry, and checks the caller against the allow list. The response codes returned to the client may look like this:

- `401`: the token is missing or invalid
- `403`: the token is valid but the caller is not on the allow list
- `503`: Gate 2 could not fetch Google's keys

#### Step 6: Service B answers Service A

If both gates pass, the response comes back to Service A. 💪

The two decisions stay separate. Google decides whether Service A may impersonate the service account. The platform and Service B decide whether that service account may call Service B.

### Fantastic bugs and where to find them

I find it easiest to read a failure by where it shows up.

- **An authentication error in Service A's logs:** one of the three calls failed. Check the Entra scope, the federation provider, the permission to act as the service account, and that Service A can reach the two Google token endpoints.
- **Rejected, with nothing in Service B's logs:** Gate 1. The audience is wrong, or the invoke permission is missing.
- **Unauthenticated, with a warning in Service B's logs:** Gate 2. The logged reason names the failed claim.
- **Forbidden:** the token is valid, but the subject is not on the allow list. Here is the trap behind the badge story. The allow list holds the service account's numeric unique ID, taken from the `sub` claim. The `email` claim is recorded but never grants access. Why does this matter? If the service account is deleted and recreated, it keeps its email but gets a new ID. Gate 2 then returns `403` until you update the allow list.
- **Unavailable:** Service B could not fetch Google's public keys.

If anything is unclear or you spot a mistake, tell me in the comments and I will help. 🤗

See you soon with another post! Happy Coding!
