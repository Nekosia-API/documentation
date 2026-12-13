---
title: Terms of Service
desc: Rules for Nekosia Booru, the API, and the CDN, including restrictions on scraping, bulk downloads, AI training, and commercial use.
tags: [nekosia, terms of service, nekosia api, booru, user-agent, copyright, attribution, dmca, commercial use, rate limits]
canonical: tos
createdAt: 18.08.2024
updatedAt: 13.12.2026
---

# Nekosia Terms of Service {#nekosia-api-terms}

This version takes effect on publication. Existing integrations have [30 days to update their User-Agent](#api-user-agent).

## Welcome to Nekosia! 😻 {#introduction}

These terms cover the Nekosia website, including Booru, the public image API, and the CDN. By using the service, you agree to these terms. If you build an app, start with the [API rules](#api-terms-of-use). If you publish images, check the [artist credit requirements](#api-artist-attribution).

### Definitions and privacy {#definitions}

Ayomi operates Nekosia. In these terms, "we" means Nekosia and "you" means anyone using the service, with or without an account. See the [Definitions](https://nekosia.cat/documentation?page=definitions) for other terms. Our [Privacy Policy](https://nekosia.cat/documentation?page=privacy-policy) and [Cookies Policy](https://nekosia.cat/documentation?page=cookies) explain how we handle your data.

## 1. Using Nekosia responsibly {#responsible-use}

Follow the [rate limits](https://nekosia.cat/documentation?page=ratelimits) for the website, API, and CDN. If you receive an HTTP `429 Too Many Requests` response, pause your requests and follow the [retry rules](#api-retries).

**Do not evade limits or blocks.** You may use a VPN for privacy. You may not switch IP addresses, rotate proxies, VPN connections, or servers, change your `User-Agent`, or create new accounts to get around a restriction. If you think a block was a mistake, [request a review](#api-contact).

Use Nekosia lawfully. Do not distribute illegal material or malware, harass others, commit fraud, or violate anyone's privacy or intellectual property rights.

**Load and security testing.** Get our written permission before running load or stress tests, high-traffic performance tests, penetration tests, or automated vulnerability scans against Nekosia. You may test your integration through ordinary API requests within the published limits. If you discover a security issue, please report it privately to [support@nekosia.cat](mailto:support@nekosia.cat).

### Technical requirements {#technical-requirements}

Use a current browser with HTTPS support. Interactive features may require JavaScript, and sign-in and guest voting require cookies. API clients need HTTPS and JSON support. You can stop using the service at any time by discontinuing requests and, if you have an account, [requesting deletion](#booru).

### Scraping and bulk downloads {#scraping}

**Scraping Nekosia and downloading images in bulk are prohibited**, even if you stay within the rate limits. This applies across Booru, the API, and the CDN. Do not spread requests across accounts, IP addresses, or devices to work around these restrictions.

Do not systematically collect images or metadata to build an archive, mirror, or copy of the catalog. You may save individual images and cache files locally as needed to display them in your app. For example, a gallery may cache the images a visitor views. It may not download an entire category in the background.

### AI training and datasets {#ai-training}

**Do not use images or metadata obtained from Nekosia to train or fine-tune AI models.** This includes creating, expanding, or distributing datasets for that purpose. The restriction applies to commercial and noncommercial projects, including projects that use only a small number of images.

You may use an existing model to classify individual images locally, provided you follow the other rules in these terms. To the extent that we hold the relevant rights, we reserve the right to authorize text and data mining of our catalog. These restrictions do not limit rights that applicable law prevents you from waiving.

### Automated abuse reports {#abuse-reports}

Our security tools analyze Cloudflare firewall events and may automatically report a source IP address to [AbuseIPDB](https://www.abuseipdb.com/) or [SniffCat](https://sniffcat.com/) when an event matches our reporting rules. A report can include the request path and `User-Agent`. Receiving a 429 response alone does not establish that you attacked the service.

See [how reporting works](https://nekosia.cat/documentation?page=privacy-policy#abuse-reports) for details and how to request a review if you think a report was incorrect.

## 2. Booru and accounts {#booru}

You can browse public images without an account. Some features, including bookmarks and correction requests, require you to sign in. Keep your sign-in credentials private and contact us if you suspect someone else has accessed your account.

- **Profiles.** Use only content you have the right to share. Do not impersonate others or publish someone else's private information.
- **Votes and statistics.** Do not use bots, multiple accounts, or other methods to inflate views, manipulate votes or popularity rankings, steer recommendations through fake activity, or falsify API usage statistics. Do not automate bookmarking or following to manipulate these metrics.
- **Corrections.** Suggest changes in good faith. When correcting an artist credit or source, include the original source if you can. We review suggestions before publishing approved changes.

You can request account deletion by emailing [support@nekosia.cat](mailto:support@nekosia.cat). See [account retention](https://nekosia.cat/documentation?page=privacy-policy#retention) for details about unactivated and inactive accounts.

## 3. API rules {#api-terms-of-use}

### Access to the API {#api-access-to-api}

You can use the public API for free in noncommercial projects. Follow the [API documentation](https://nekosia.cat/documentation?page=getting-started) and the [API rate limits](https://nekosia.cat/documentation?page=ratelimits#api-nekosia-cat). The same rules apply when you use a wrapper or HTTP library.

**Public proxies require our prior written permission**, even if they are free. This includes endpoints that let others forward arbitrary requests to Nekosia through your server. You may run a backend for your own app, build a Discord bot, or publish a client library. Do not use any integration to conceal the identity of the calling application or help others bypass limits or blocks.

### Handling errors and retries {#api-retries}

- **Rate limits.** After a `429` response, pause requests to the affected service and reduce your request rate before resuming.
- **Retry delays.** When a response includes `Retry-After`, wait at least as long as it specifies. If you retry after repeated server errors (`5xx`), use exponential backoff, for example by doubling the delay after each failure. Limit the number of automatic retries.
- **Access blocks.** If we block your integration, stop automatic requests to the blocked resource until the restriction expires or we lift it.

### Application identification (User-Agent) {#api-user-agent}

**Every automated API request must identify the application sending it.** Set the `User-Agent` header to your application's name and current version, separated by a slash, followed by at least one of the following in parentheses.

- A working link to the project's website or repository, prefixed with `+` (preferred).
- A working public email address for project inquiries, prefixed with `contact:`. You must monitor the inbox so we can reach you about your integration.

Use your actual project details and keep them up to date. You can use your own versioning scheme. Each line below is a separate example.

```http
User-Agent: NekoBot/2.4.1 (+https://github.com/example/NekoBot)
User-Agent: AnimeGallery/2026.12 (+https://example.com)
User-Agent: NekoBot/2.4.1 (contact: dev@example.com)
User-Agent: NekoBot/2.4.1 (+https://example.com; contact: dev@example.com)
```

**Use public contact details.** Your header may appear in access logs and public abuse reports. If you choose email, we recommend a dedicated project address. Never include passwords, API keys, or end users' personal details.

A missing or empty header, a library default such as `python-requests/2.32.3`, or a name and version alone such as `MyBot/1.0` does not meet this requirement. Do not copy example values, invent contact details, impersonate browsers or other apps, or rotate identifiers to hide your application's identity.

**Exceptions.** You may keep the default header when testing individual requests manually, for example in curl or Postman. Code running directly in a browser may use the browser's own header when the browser controls it. Scheduled scripts, bots, and server-side requests from web apps must identify themselves.

**Transition period.** New integrations must comply from their first request. Integrations already in use when we first publish this requirement have 30 days from that publication date to comply. After the applicable deadline, we may restrict or block noncompliant requests without advance notice.

### Commercial use {#api-commercial-use}

**You must obtain our written permission before using the API to earn revenue or support a commercial activity.** The following examples explain how this applies to common projects.

| Project | Permission required |
|---|---|
| Free, noncommercial Discord bot or open-source app | No |
| Otherwise noncommercial project accepting voluntary donations through Ko-fi, Buy Me a Coffee, or similar services, with no perks in return | No |
| Ad-supported app or website | Yes |
| Paid app, subscription service, or bot with premium features | Yes, even if the Nekosia features are free |
| Reselling API access or redistributing the catalog through another API | Separate written permission |

To request permission, email [support@nekosia.cat](mailto:support@nekosia.cat) with a description of your project, how it uses Nekosia, and how you fund it. Commercial approval alone does not authorize scraping, bulk downloads, or AI training.

## 4. Images and attribution {#api-content}

Artists and other rights holders retain their rights to their work. Access through Booru or the API, crediting an artist, and permission to use the API commercially do not grant you a license to reproduce or distribute an image. You are responsible for complying with applicable law and obtaining any permissions your use requires.

**Selling artwork requires the appropriate rights.** Our commercial API approval alone does not authorize you to sell illustrations, include them in paid wallpaper packs, print them on merchandise for sale, or mint NFTs from them.

**Prohibited uses.** Do not use Nekosia or images obtained through it to create or distribute content that sexualizes minors, including fictional or illustrated minors. Do not create or share sexual deepfakes of a person without their consent. These restrictions also apply to edited images.

### Direct image links and the CDN {#cdn}

You may display images directly from the CDN using the URLs returned by the API in integrations that follow these terms. Do not use the CDN as a standalone file hosting service or for bulk transfers. Images may be updated or removed, and their URLs may change. Your app should handle unavailable images.

### Image ratings and metadata {#image-metadata}

Nekosia includes AI-generated images. Tags, ratings, artist credits, source links, and AI labels can be inaccurate or incomplete. Filters may miss content you want to exclude. If you build an app, you are responsible for choosing content suitable for your audience.

### Crediting artists {#api-artist-attribution}

**When you publish an image from the API, you must credit the artist if the response includes their name.** Use `attribution.artist.username`. We strongly recommend linking to the artist's profile (`attribution.artist.profile`) and original work (`source.url`) when available.

Do not claim someone else's work as your own, falsify artist credits, or deliberately remove an artist's signature or watermark. Do not strip authorship information from EXIF, IPTC, or XMP metadata to hide the origin of a work. Automatic compression or format conversion may discard metadata. If that happens, you must still provide the required artist credit when publishing the image.

### Crediting Nekosia {#api-attribution}

Crediting Nekosia is optional. We appreciate a mention or a link in your project description, such as “Powered by [Nekosia API](https://nekosia.cat).” This credit does not replace the artist's credit.

## 5. Name and logo {#api-use-of-name}

Do not use the Nekosia name or logo to imply that you own Nekosia or that we endorse, sponsor, or are affiliated with your project without our explicit written permission.

### Using the logo {#api-use-of-logo}

You may use our logo in line with the rules above. The [Nekosia logo](https://nekosia.cat/documentation?page=advertisement#logo) is available for download. We'd love to hear where you're using it. We may ask to see how the logo appears in your project.

## 6. Copyright reports and DMCA notices {#api-dmca}

If you believe an image on Booru or the API infringes your rights, email [support@nekosia.cat](mailto:support@nekosia.cat). Include the Nekosia image ID or URL and identify the original work. A link to the original post and artist profile helps us verify the source.

For a formal [DMCA notice](https://www.copyright.gov/512/), also include the following.

- Your name, mailing address, phone number, and email address.
- A statement that you believe in good faith that the rights holder, their agent, or the law has not authorized the disputed use.
- A statement that the information is accurate and, under penalty of perjury, that you are authorized to act on behalf of the owner of the exclusive right at issue.
- Your physical or electronic signature.

We review reports promptly and may contact you for clarification.

## 7. Availability and access restrictions {#api-termination-of-service}

Maintenance, outages, or security incidents may interrupt access. We cannot guarantee uninterrupted availability.

We may change or retire endpoints, revise response formats and rate limits, add or remove categories and images, or discontinue the service. Whenever possible, we will announce significant changes in advance in the [changelog](https://nekosia.cat/documentation?page=changelog).

If your integration uses a retired endpoint or causes technical problems for the service, we may ask you to update it. We will explain the issue and give you a deadline. By that date, you must update the integration or stop sending the affected requests.

We may restrict access to protect the service, address violations of these terms, or comply with legal obligations. We may act without advance notice to stop abuse or block requests that violate the application identification requirement. Serious or repeated violations may lead to a permanent block.

If you think we restricted your access by mistake, email us with the approximate time, time zone, affected feature, and any error message. Please leave out passwords and tokens.

## 8. Changes to these terms {#api-changes-to-terms}

We may update these terms to reflect changes to the service, security needs, or legal requirements. We will publish the revised terms here with an updated date and specify when material changes take effect. Where required by law, we will provide advance notice or ask for your consent.

## 9. Governing law and disputes {#api-governing-law}

Polish law and applicable European Union law govern these terms. If you are a consumer, you retain any mandatory protections that apply in your country of residence. The applicable rules on jurisdiction determine which courts may hear a dispute.

## 10. Contact and complaints {#api-contact}

Email [support@nekosia.cat](mailto:support@nekosia.cat) with questions, complaints, or requests for review. We aim to reply within 48 hours.

For complaints, describe what happened, when it happened, and how you would like us to resolve it. Include a relevant image ID, endpoint, or error message if available. Remove passwords, tokens, and session IDs. We will review the information, ask for clarification if needed, and email you the outcome and our reasons.
