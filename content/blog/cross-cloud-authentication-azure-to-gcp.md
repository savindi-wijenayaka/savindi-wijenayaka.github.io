---
title: "Cross-cloud authentication: how an Azure job calls a Google Cloud service with no keys"
slug: "cross-cloud-authentication-azure-to-gcp"
date: "2026-11-26"
excerpt: "How a job on Azure calls a private service on Google Cloud with no stored keys, and the token exchanges that make it work."
tags: ["Authentication", "Google Cloud", "Azure", "Workload Identity Federation"]
source: "native"
mediumUrl: ""
featured: false
---

Hola readers! Today we are going to talk about something that gave me quite a headache: how a service in one cloud proves who it is to a service in another cloud.

Recently I was responsible for designing an ML service on Google Cloud, which is called by a job running on Azure. There were no stored keys, and both services were inside private networks. Inside a single cloud, authentication is simple and straightforward, because one authority handles everything. Here, there is no such central authority. Do we trust Azure or do we trust GCP to manage everything? Sounds a bit biased, yeah? Us MLEs hate bias, apparently so do SREs 🤭. So cross-cloud authentication is a bit of a couple dance: there are several token exchanges in a row, and the docs explain each piece on its own, but sadly not the whole picture. Grasping the overall concept was the hardest part for me, much harder than the code. In this day and age, I refuse to let my brain rot, so I went down a rabbit hole to find out how things work, and the why behind the how. So this is a little write-up giving you the full picture, so you do not have to go down that same rabbit hole.

One note before we start: I will assume Service A (the Azure job) can already reach Google's endpoints. Networking is a separate topic, and today is all about cross-cloud trust. Let me tell you today's outline first:

1. Why single-cloud auth feels easy
2. Why cross-cloud is different
3. The visitor badge
4. The setup, in plain words
5. The full chain, step by step
6. What has to match
7. What breaks?

### Why single-cloud auth feels easy

Inside one cloud, one authority knows everyone. Start with a person. When you log in to a cloud console, the cloud knows who you are and decides what you are allowed to touch. That is your ***user identity***.

Programs need the same thing. A ***workload*** is a program running in the cloud, like a job or an ML service, and nobody is sitting there to type a password for it. So it gets an identity of its own, a bit like an employee ID card: your company prints the card, and your company's own doors check it. Google Cloud calls this identity a ***service account*** (SA). Azure calls it a ***service principal*** (SP). Either way, the workload asks its platform "who am I?", gets a token, and the receiving service trusts that token because the same platform issued it. You give the account permission to do things, attach it to the workload, and it works. For example, say a nightly job needs to read files from a storage bucket. You give the job's account permission to read that one bucket and nothing else. When the job runs, it shows its token. The storage service confirms the token was issued by the cloud's own identity service, the ***identity provider*** (IdP), then checks that this account is allowed to read that bucket. One authority, one token: easy!

### Why cross-cloud is different

Service B lives on Google Cloud. Service A lives on Azure. Service A has an Azure identity (an SP), while Service B only recognises Google identities (SAs). So for Google, an Azure workload is a mere outsider. I also did not want a long-lived Google key sitting inside Service A, which is a vulnerability and a bad idea. A key is just a file: whoever holds a copy can act as that service account, from anywhere, until someone notices and revokes it. It also has to be stored and rotated on Service A's side, and a leak is easy to miss. Google's own docs caution against service account keys. A short-lived token avoids all of this, because it expires on its own. So Google has to agree to trust Azure's identity service, and in return it hands out its own short-lived token.

The answer is *federation* (If your mind slipped to federated learning, and that is a good thing: loosely, both let independent parties cooperate without handing over their private thing, data there, credentials here). In simple terms, Google agrees to believe tokens issued by Azure's identity service (***Entra***, formerly Azure AD), and swaps a short-lived Entra token for a short-lived Google one. An Entra token is just a signed, short-lived proof of who the caller is. Google calls this ***Workload Identity Federation***. Nothing permanent is stored; every token expires quickly. The price is that you now deal with several tokens in a row, each one proving something slightly different. That chain is what confused me when I started this architecture design.

### The visitor badge

Think of Service A as a visitor who works for one company (Azure), trying to enter a building owned by another (Google, where Service B lives). The building only accepts badges that Google printed, and its doors only know staff members, never visitors.

So the visitor does three things. First, ask the Azure ID office for a short-lived card. Second, show that card at Google's front desk, which has a standing agreement with Azure, set up in advance, to trust visitors carrying Azure-issued short-lived ID cards. So it believes the card. The desk hands over a visitor pass: the visitor is still an outsider, but now a known one. Third, the visitor takes the pass to Google's badge printer. Google keeps a rule on file, written in advance by whoever set this up, saying this visitor is allowed to act as one particular staff member. That is ***impersonation***. In simple terms, the visitor does not become that staff member, but borrows their access for a short time. So the printer prints a badge carrying the staff member's number, addressed to this one building, and it expires soon. Now the visitor goes to the door.

At the door there are two guards. Guard 1 is building security, and checks three things: is the badge really from Google, is it addressed to this building, and is this staff member allowed in at all? Guard 2 sits at the reception desk inside. They check the badge again, then look up the staff member's number on the list of staff members allowed into that building. They use the number, not the name, because a new employee can share a name with someone who left, but never the same number. We will see why that matters later. With two guards, a mistake at one door does not let the wrong person in.

### The setup, in plain words

Before anything runs, six things have to exist. We will focus on the concepts in here, not the commands.

- On Azure, a ***managed identity*** attached to Service A's job. This is the "I am this Azure workload" starting point. Managed identity is a special kind of service principal that Azure creates for you, and Azure handles its credentials, so there is no secret for you to store.
- On Google Cloud, a federation pool and a provider. The pool is the place where Google manages identities that come from outside. The provider is the standing agreement with Azure: it says which outside identity service to believe (here, Entra), so Google can validate Azure tokens. This is the front desk from the badge story.
- A Google service account that Service A's identity is allowed to act as. This is the staff member the visitor is allowed to broww the access from.
- Permission for that service account to call Service B.
- The platform's list of accepted ***audiences***. An audience is who a token is addressed to, like the building named on the badge. Here it is Service B, so you set the list to the one audience you chose for it.
- Config inside Google's Service B: the audience it expects, and a list of allowed callers identified by the Google service account's numeric unique ID.

Service A itself only needs five settings, and none of them is a secret. They are names and addresses:

- Service B's base URL: where to call. The token is only ever sent to this host.
- Service B's audience: the building named on the badge.
- The service account email: which staff member Service A acts as.
- The federation provider's resource name: the full name of the standing agreement with Azure, so Google knows which one to use.
- The Entra token scope: what Service A asks Azure for. It names the Azure application the Entra token is for, and becomes that token's audience, so it has to match what the provider allows.

### The full chain, step by step

When the job starts, it reads those settings and builds an HTTP client around a token provider. Nothing is fetched yet. Everything below happens on the first request: three calls to get a badge, then the real one.

```
 +------------------------------+                            +----------------------------------+
 | AZURE                        |                            | GOOGLE CLOUD                     |
 | +--------------------------+ |                            | +------------------------------+ |
 | |                          |-- 2. [ Entra token ] --------->| Security Token Service       | |
 | |                          |<-- [ federated token ] --------| (Google Cloud)               | |
 | |                          | |                            | +------------------------------+ |
 | |                          | |                            | +------------------------------+ |
 | |                          |-- 3. [ federated token ] ----->| IAM Service Account          | |
 | |                          |<-- [ Google ID token ] --------| Credentials API              | |
 | |                          | |                            | | (Google Cloud)               | |
 | |        Service A         | |                            | +------------------------------+ |
 | |                          | |                            | +------------------------------+ |
 | |                          |-- 4. [ Google ID token ] ----->| Service B: Gate 1            | |
 | |                          | |                            | | platform (Google Cloud)      | |
 | |                          | |                            | | checks signature, audience   | |
 | |                          | |                            | | and invoke permission        | |
 | |                          | |                            | | fail: rejected               | |
 | +--------------------------+ |                            | +------------------------------+ |
 |      v 1. ask for a token    |                            |       |                          |
 |      ^ [ Entra token ]       |                            |       | the request passes       |
 | +--------------------------+ |                            |       v                          |
 | | Microsoft Entra ID       | |                            | +------------------------------+ |
 | | (Azure)                  | |                            | | Service B: Gate 2            | |
 | +--------------------------+ |                            | | your app (Google Cloud)      | |
 |                              |                            | | verifies signature, issuer   | |
 |                              |                            | | audience and expiry          | |
 |                              |                            | | subject must be on the       | |
 |                              |                            | | allowed list                 | |
 |                              |                            | | fail: unauthenticated        | |
 |                              |                            | | or forbidden                 | |
 |                              |                            | +------------------------------+ |
 |                              |                            |       |                          |
 |                              |                            |       | 5. get public keys       |
 |                              |                            |       |    (cached)              |
 |                              |                            |       v                          |
 |                              |                            | +------------------------------+ |
 |                              |                            | | Google OAuth2 certs          | |
 |                              |                            | | endpoint                     | |
 |                              |                            | | (Google)                     | |
 |                              |                            | +------------------------------+ |
 +------------------------------+                            +----------------------------------+

 Entra token         "I am this managed identity"
 federated token     "Google trusts that identity"
 Google ID token     "this service account may enter Service B"
```

[TODO: replace with Excalidraw image]

Call 1 gets the Entra token. In my case the Azure platform serves the managed identity token through its own local identity endpoint, so I needed a small custom token supplier to hand the Google auth library a fresh Entra token when it asks.

Call 2 is the exchange at `sts.googleapis.com`. Google checks the token against the provider you configured and returns a federated access token. The caller is now a recognised Google principal, but it is still just "that managed identity".

Call 3 is the one the docs never showed me in context. The federated principal calls `iamcredentials.googleapis.com` and asks for an ID token for the target service account. This is the impersonation step from the badge story: Service A borrows the service account's access, it does not turn into it. The request carries the audience (Service B's) and asks to include the service account's email. What comes back is a Google-signed JWT with the issuer `accounts.google.com`, your audience, the service account's numeric unique ID as the subject, and its own expiry time. The Google docs I checked describe this call and its permission (`iam.serviceAccounts.getOpenIdToken` on the service account), but none I found describes a federated principal making it. It worked in my setup, and I am telling you that as my experience, not as a documented guarantee.

Call 4 is the real request. The token provider attaches `Authorization: Bearer` only when the request host is Service B's host. For any other host it returns an empty token and no header is sent, so the token does not leak to other services.

At Service B, the two guards from the badge story are the two gates in the diagram. Gate 1 belongs to the platform. If it refuses, nothing shows up in your app's logs, so the failure is easy to miss. Gate 2 is your own code, and it is where step 5 happens: it fetches Google's public keys from `www.googleapis.com/oauth2/v3/certs`, caches them with a limited refetch rate and a short timeout, and answers "unavailable" if it cannot reach them. The email claim in the token is recorded but never used to let anyone in.

So the two decisions stay separate. Google decides whether Service A may become the service account. The platform and Service B decide whether that service account may call Service B.

### What has to match

Several strings have to agree across the boundary, and a mismatch in any one of them breaks the chain. Here is the list in one place.

| Service A side | Service B / Google side | Must match |
|---|---|---|
| Entra token scope | What the federation provider trusts | The Entra token's audience |
| Federation provider resource name | The provider that trusts the Entra issuer | Same provider |
| Service account email | The impersonation and invoke permissions | Same service account |
| Service B's audience | The platform allow-list and Service B's expected audience | Exactly the same string |
| (the service account's identity) | Service B's allowed-caller list | The numeric unique ID, not the email |

### What breaks?

I find it easiest to read a failure by where it shows up.

- An authentication error in Service A's logs: one of the three calls failed. Check the Entra scope, the federation provider, the permission to act as the service account, and that Service A can reach the two Google token endpoints.
- Rejected, with nothing in Service B's logs: Gate 1. The audience is wrong or the invoke permission is missing.
- Unauthenticated, with a warning in Service B's logs: Gate 2. The logged reason names the claim that failed.
- Forbidden: the token is valid, but the subject is not on the allow-list. Here is the trap behind the badge story. The allow-list holds the service account's unique ID. If a service account is deleted and recreated, it keeps its email but gets a new ID, and the old entry no longer matches. A new employee with the same name gets nothing.
- Unavailable: Service B could not fetch Google's public keys.

If anything is unclear, or if you spot a mistake, tell me in the comments and I will help. 🤗

See you soon with another post! Happy Coding!
