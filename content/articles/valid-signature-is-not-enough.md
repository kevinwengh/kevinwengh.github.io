---
title: A Valid Signature Is Not a Live Token
description: What offline JWT validation cannot tell an API, and a layered design for live-token checks, step-up rules and device-bound passkeys.
summary: Offline JWT checks are fast and blind. How I added live-token checks, step-up rules and device-bound passkeys to an identity SDK without making every request slow, or locking people out.
date: 2026-12-27
tags: [security, distributed-systems, software-architecture]
eyebrow: Design walkthrough
hero: token-blind-spots.png
order: 3
---

An API receives an access token, checks the signature against the issuer's public key, looks at the audience and expiry, and lets the request in. No network call, about two milliseconds in my setup, and it keeps working when the identity provider is down. This is the great advantage of signed tokens, and most of the time it is the right design.

It also means that the API is reading a letter, not making a phone call. The letter says who you were and how you signed in *when it was written*. This article is about three things a letter can't tell you, and what I built in my own identity provider and its SDK (I call it Nimbus) to answer them.

## Three blind spots

![Four tokens arrive at an API that only checks signatures: a good one, a revoked one, one forged with a leaked key and one with an old sign-in. The API lets all four in, because the signature is all it looks at.](../assets/articles/token-blind-spots.png "To an offline check, a revoked token and a well-made forgery look exactly like a good token.")

**It was revoked.** The person signed out or an administrator ended the session. The signature doesn't change. Until the token expires, every API that checks offline will accept it.

**It was forged with the real key.** If a signing key leaks, an attacker doesn't steal tokens. They *print* them. And they choose what is written on them: the user, how strongly that user signed in, when, and which client key the token is bound to. This is why step-up authentication and sender-bound tokens don't help here. Both are claims inside a document that the attacker is now authorized to write.

**It is genuine, but not enough for this.** The person signed in with a password yesterday morning. Now the request wants to transfer money.

The first two need a phone call. The third needs a question to the person. They're different problems, so they get different tools.

## Part 1: Make the call, but only where it matters

OAuth already has the phone call: token introspection. The resource server asks the issuer, “is this one active?” The obvious objection is cost, so I measured it: 20 requests a second for 30 seconds, in a small Kubernetes cluster.

![Bar chart of p50 and p95 latency for no live check, asking every time, and accepting an answer up to 30 seconds old.](../assets/articles/token-latency.png "The 30-second row is a best case: every request carried the same token, so almost all were answered from the cache.")

Asking every time added about 57 ms at the median. That is far too much for every request and nothing at all for a payment. So it became a property of the route, not of the system:

```java
@RequireLiveToken(maxAgeSeconds = 0)    // ask now
@RequireLiveToken(maxAgeSeconds = 30)   // an answer up to 30 seconds old is fine
```

The details carry most of the value:

- **The age is capped at 60 seconds.** A “live” check with a ten-minute cache is an offline check with extra steps.
- **Cheap checks go first.** Signature, audience, scopes and sign-in strength are all decided before the call, so a flood of junk tokens never reaches the identity provider.
- **If the provider can't be reached, the answer is 503.** Never a quiet fall back to the offline check. A control that disappears under load is a control the attacker can switch off.

Tested live, the difference is easy to see. I revoked a token before its expiry and called two routes with it. The one that asks answered `401 invalid_token`. The one that doesn't still answered `200`.

### Telling “revoked” from “never existed”

Once the API is asking, a more valuable question becomes possible. Suppose a token with a perfect signature arrives and the issuer has no record of it. There are two explanations: we revoked it and deleted the record, or *we never issued it*. The first happens all day. The second means that somebody has your signing key.

If revocation simply deletes the row, the two look identical. So the issuer now leaves a small mark when it removes an access token: a hash and an expiry, kept only until the token would have died anyway.

![Decision diagram for a token with a valid signature: live record, revocation mark, no record at all, or an id that belongs to a different token, with the last two raising an alert.](../assets/articles/token-four-answers.png "One tiny record per revoked token turns background noise into a precise alarm.")

In PostgreSQL the mark is written by a database trigger rather than by application code. Tokens disappear through cascading deletes from at least seven different statements, and code beside each one would miss the eighth.

I had considered the cheaper alternative, counting “valid signature, no record” and alerting on a high rate. Every sign-out would add to that count, and a single forged token would be lost in it. It is worth paying for a signal you can act on when it fires *once*.

Two limits, stated plainly. A forged token shown only to APIs that never ask will not be detected, which is the best argument for putting a live check on every high-value route. And a data store that loses its last second of writes in a failover makes a good token look forged, so the first step in the runbook is to rule that out. The alert means “investigate”, not “replace the key now”.

## Part 2: Ask the person, politely

For the third blind spot the standard answer is step-up authentication: the API says that a stronger or more recent sign-in is needed, and the client goes and gets one. RFC 9470 defines how an API says so.

In code that is one annotation. In a real company, the person who knows that `/transfers` needs a passkey is often not the person who can release the service. So the same requirement can also come from configuration:

```json
{
  "id": "transfers-web",
  "match":   { "method": ["GET", "POST"], "path": ["/transfers/**"] },
  "require": { "acr": ["phr"], "maxAgeSeconds": 300 }
}
```

(`acr` is the strength of a sign-in, and `phr` means phishing-resistant: a passkey.)

One principle keeps this safe: **rules can only add.** Configuration can make a route stricter than its code and never looser. A mistake in the file can annoy someone. It can't open a door.

### When several rules match

Combining requirements sounds trivial and isn't. The obvious approach is to ask only for what is missing. Consider someone who signed in with a passkey, but too long ago:

![Comparison of asking only for the unmet requirement, which leads to a loop between password and passkey, and asking for everything at once, which finishes in one trip.](../assets/articles/token-combine-rules.png "Ask only for what is missing and you can trap people in a loop.")

“You need a fresher sign-in” is the only unmet rule. So they type their password, which is fresh, and lose the passkey strength they had. Now the other rule fails. The answer is to combine *everything that applies*, met or not: the intersection of accepted strengths, the smallest age, the union of scopes. If the intersection is empty, no sign-in could ever satisfy it, and the honest response is a 403 and an error log that names the conflicting rules.

### Redirect people, not programs

An API client needs a 401 that it can read. A person loading a page needs to be taken to the sign-in and brought back. A script inside a page needs a 401 that says where to go. Guess wrong and you get JSON in someone's browser, or an HTML page in someone's parser.

A page redirects only for a signed-in session, on a GET that is a real page navigation, when sign-in strength is the only thing missing. And it redirects **once**. A sealed one-minute cookie remembers that the trip was made, so if the person comes back and still doesn't qualify, they get an explanation instead of another lap. It is a cookie because the replicas behind the load balancer share no memory.

### Beware of what the client tells you

Rules can also match on a query parameter or header, such as `platform=web`. That is useful, and dangerous if misunderstood, because the caller chooses those values. The design can handle *omission*: if a rule reads a header that wasn't passed along, the rule applies. It can't handle a *lie*. So the guide says it in one line: use path and method for security, and use query and header only to choose who gets asked sooner.

## Part 3: “A passkey” is not one thing

Passkeys are the best sign-in most people have ever had, partly because they sync between devices. For an administrative action you may not want that. You may want the key that lives on *this* laptop and nowhere else.

Whether a passkey can be synced is something the authenticator reports, and it appears in the token as an authentication method: `hwk` for a device-bound key, `swk` for one that can be copied. So a route can ask for it. The question was how.

The tidy idea was a new, higher strength level above “phishing-resistant.” I rejected it for two reasons, and I think both generalize:

1. **It would have broken working routes.** Routes compare the strength value exactly. Someone using a *stronger* key would have arrived with an unfamiliar value and been refused everywhere that asked for a normal passkey.
2. **It would have claimed more than we know.** The standard name for that level says *hardware-protected*. What we have is the authenticator's word that the key is not backed up. Without verified attestation, that isn't proof of hardware.

So the stronger level exists only as a *request*. A client can ask for `phr-hwk`. The token that comes back still says `phr`, plus the evidence `hwk`. Ask for what you want, and state only what you know.

There was a small, human bug here as well. Asked for a device-bound passkey, a person with only a synced one saw their browser's generic prompt and a QR code, and no hint about what was wrong. The page now names the passkey it is looking for. The protocol had been right all along. It just hadn't told anyone.

## Choosing a check for a route

| Route | Reasonable choice |
| --- | --- |
| Reading your own profile | Offline check |
| A list that changes often, moderately sensitive | Live token, up to 30 seconds old |
| Changing an email address or a payout account | Live token, now, and a sign-in within five minutes |
| Transferring money | The above, with a passkey |
| Administering the identity system itself | The above, with a device-bound passkey |

None of this replaces offline validation. It sits on top of it, on the few routes where being wrong is expensive.

The mental model that helped me most is the letter and the phone call. A signature proves who wrote the letter. It can't tell you whether they've changed their mind, whether someone stole their stationery, or whether you should be asking for more than a letter in the first place.
