---
title: Rate-limits
desc: Learn about the rate limits for Nekosia and how they work. Find out what happens if you exceed the limits and how to avoid it.
tags: [ratelimits, nekosia api ratelimits, nekosia api docs ratelimits, nekosia api rate limits, nekosia api rate limiting]
canonical: ratelimits
createdAt: 28.07.2024
updatedAt: 13.12.2026
---

# Rate Limits {#ratelimits}
The Nekosia API applies rate limits to ensure the stability and security of the services.
These limits are designed to prevent server overload and ensure equal access to resources for all Users. Below are the detailed limits for different parts of the Service.

## nekosia.cat {#nekosia-cat}
The general website limit is `96 requests` per `140 seconds`. Additional limits apply to these actions. Actions listed together share a counter.

| Action | Requests | Window |
|---|---:|---|
| Local registration, sign-in, and password reset submissions | 10 | 5 minutes |
| Voting and following or unfollowing | 20 | 1 minute |
| Submitting corrections | 10 | 10 minutes |
| Newsletter unsubscribe requests | 5 | 5 minutes |

## api.nekosia.cat {#api-nekosia-cat}
- A maximum of `300 requests` to the server within `5 minutes`.

## cdn.nekosia.cat {#cdn-nekosia-cat}
- A maximum of `600 requests` to the server within `5 minutes`.

## Cloudflare Rate Limits {#cloudflare-ratelimits}
We use Cloudflare to ensure the security and stability of our services.
Therefore, Cloudflare may apply its own request limits. If these limits are exceeded, the User will receive an HTTP status code 429.

## HTTP 429 Response {#http-429}
If the rate limits are exceeded, the server will return an `HTTP 429` response, which means `Too Many Requests`.

### Consequences of Exceeding Limits {#consequences}
If you receive HTTP `429`, pause requests and follow the `Retry-After` header if present. Reduce your request rate before resuming. See the [retry rules](https://nekosia.cat/documentation?page=tos#api-retries) for server errors and access blocks. Repeated abuse or attempts to bypass limits may result in a permanent block.

A 429 response alone does not establish that an attack occurred. Separately, Cloudflare firewall events that match our reporting rules may trigger [automated abuse reports](https://nekosia.cat/documentation?page=privacy-policy#abuse-reports) to AbuseIPDB or SniffCat.

## Contact and Support {#contact-support}
If you have any questions or issues related to rate limits, contact us by sending an email to support@nekosia.cat.

## Rate Limit Changes {#rate-limit-changes}
We recommend regularly checking the API documentation, as limits may sometimes be changed by the team.
