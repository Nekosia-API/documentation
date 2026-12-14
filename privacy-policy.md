---
title: Privacy policy
desc: How Nekosia handles personal data on the website, Booru, image API, and Anime Images desktop app.
tags: [privacy policy, Nekosia, API, documentation, personal data, data security, cookies]
canonical: privacy-policy
createdAt: 28.07.2024
updatedAt: 14.12.2026
---

# Privacy Policy {#privacy-policy}

This policy covers the Nekosia website, Booru, the image API, and the Anime Images desktop app. You can browse public pages and request images without creating an account.

## What we don't do {#what-we-dont-do}

- We don't sell your personal data.
- We don't use advertising trackers or build advertising profiles from your searches, votes, or bookmarks. We use likes and bookmarks for [Booru recommendations](#booru).
- We don't track your activity across unrelated websites. The desktop app can keep a local history of pages you open in its built-in browser.
- We don't require an account to browse public images or use the public image API.

## Who is responsible {#data-administrator}

**Ayomi** operates Nekosia as an individual and is the controller of the personal data described here. Email [support@nekosia.cat](mailto:support@nekosia.cat) about privacy, account deletion, or any of the rights below.

## Requests and logs {#types-of-data-collected}

When you connect, the website, API, and CDN can log your IP address, the requested path and query string, HTTP method, status, response time, `User-Agent`, and the referring URL. These URLs can contain searches, tags, and usernames.

All three access loggers mask selected query values in both requested and referring URLs, including `token`, `code`, `password`, and the `id` value when `session=id`. Other parameters and paths remain visible. Older logs may contain unmasked values, including API session IDs, until log rotation removes them.

If you develop an API client, use a project link or a working public contact email in your `User-Agent`. These details can appear in logs and [automated abuse reports](#abuse-reports). Use a random session ID and keep personal information and secrets out of URLs and headers.

The website access logger excludes request bodies. Older logs may still contain submitted form fields, including email addresses and messages, until the log rotation described below removes them. Avoid including private information in public fields or correction requests.

Nekosia uses these records and short-lived request counters to operate the service, diagnose problems, enforce rate limits, and prevent abuse. The legal basis is a legitimate interest in a reliable and secure service (Article 6(1)(f) GDPR). PM2 rotates application logs on the first day of each month and when a log reaches 10 GiB. It keeps up to 5 archives per log file in addition to the current file, removing the oldest on rotation.

### Automated abuse reports {#abuse-reports}

Nekosia uses automated tools to review Cloudflare firewall events for suspected abuse, including application-layer DDoS attacks and requests flagged by firewall or rate-limit rules. The tools filter events by source and apply exclusions and repeat-report limits. A matching event can trigger a report to [AbuseIPDB](https://www.abuseipdb.com/) or [SniffCat](https://sniffcat.com/) without prior human review. A report can result from a single event and does not establish intent.

Reports include the source IP address and an abuse category. They may also include the event time, firewall action, HTTP method and protocol, request path, and `User-Agent`, including any contact email in that header. **Report details may become public.** Other services may use IP reputation data to restrict traffic, which can affect people sharing an IP address.

The controller relies on a legitimate interest in protecting Nekosia and other networks from abusive traffic (Article 6(1)(f) GDPR). The recipients manage their own publication and retention of reports.

If you think a report is incorrect, email [support@nekosia.cat](mailto:support@nekosia.cat) with the reported IP address, approximate event time and time zone, and a report link if available. The controller will review the event and request a correction or removal from the recipient if the report was inaccurate. You can also [object to this processing](https://nekosia.cat/documentation?page=privacy-policy#users-rights).

## Accounts and sign-in {#accounts}

To create a local account, you provide a username, email address, and password. The service stores a bcrypt hash of the password. The service also processes activation and password reset information, account status, sign-in times, and session details. These details help keep your account secure. Without the required details, the account or selected sign-in method is unavailable.

If you sign in with Google, Discord, X, GitHub, Twitch, or Microsoft, the provider receives your sign-in request. Depending on the provider, Nekosia receives an account ID, username, display name, email address or verification status, avatar, and other profile information such as a GitHub profile URL and location. For X accounts without an email address, a placeholder cannot receive account notices.

Article 6(1)(b) GDPR covers the processing needed to provide your account and the features you request. Security checks and abuse prevention rely on Article 6(1)(f).

## Booru profiles, votes, and recommendations {#booru}

- Your public profile can show your username, avatar, bio, and other profile information. **Bookmarks and folders are private by default for new accounts.** Existing accounts keep their previous visibility settings. You can change who can see your bookmarks and folders in your profile settings. Nekosia stores your bookmarks, folders, followed subjects, hidden tags, and display preferences to provide these features.
- When you vote, Nekosia stores the image ID, vote, and timestamps. Signed-in votes are linked to your account. **New guest votes use a signed cookie that expires after 90 days.** The server derives a separate voting key for each image. You can change or undo a vote while the cookie is valid and available. Clearing the cookie or letting it expire does not delete the vote or its key. The service keeps them to maintain vote totals until the vote or image is removed. Earlier guest votes may still contain an IP address and session ID. The new cookie cannot recover those votes. Contact support to request removal.
- To limit duplicate votes, Redis keeps a keyed hash derived from the IP address or IPv6 network and image ID, together with hashed voting identifiers, for up to 24 hours. Short-term counters also limit requests. Another browser voting on the same image from that network may need to complete Cloudflare Turnstile verification.
- For personalized recommendations, the service compares tags on images you like and bookmark, and filters out images you have already rated or bookmarked. It considers up to 200 recent entries in each category of likes, dislikes, and bookmarks. The resulting preference profile is cached for up to 10 minutes. This affects which images you see. It does not result in decisions with legal or similarly significant effects.
- If you submit a correction, Nekosia associates your account with the image and proposed changes. When Discord notifications are enabled, a notification can include your username, a thumbnail, links, and details of the changes. Approved edits can appear publicly.

Nekosia uses account data to provide requested features under Article 6(1)(b). The controller’s legitimate interests under Article 6(1)(f) are preventing duplicate votes, making suggestions relevant, and maintaining an accurate catalog. Nekosia keeps account preferences and saved items until you change or delete them or the account is removed. Correction records support review and revision history. A revision can remain without the account link after account removal.

## Image API {#api}

The API uses the category, filters, and other options you send to choose images. If you request session tracking, it stores IDs of images returned for a category using either the supplied session ID or your IP address. This helps avoid repeats. The 7-day expiration period restarts when the corresponding history is updated. The history may reset sooner when all results have been seen. The log rotation above applies separately.

Nekosia uses this information to provide the requested API functionality and prevent abuse (Article 6(1)(f), the controller’s legitimate interest in operating a useful, reliable API). Omit the session parameters if you do not want this history. If a third-party app calls Nekosia for you, its developer determines what it sends and may process data separately.

## Anime Images desktop app {#anime-images}

The app requests images from the Nekosia API and downloads them from the URLs returned. Under **Settings > Session Type**, you can choose No session, Session by ID (the default), or Session by IP address. In ID mode the app sends a random persistent identifier in the request URL. On Windows the identifier is stored in the current user's registry under `Software\NekosiaAPI` as `SessionId`. On other platforms it is in the `session-id` file in the app data folder. Changing modes stops use of the previous mode for new requests. It does not erase previous server logs or the local identifier.

**Session controls.** In **Settings > Session Type**, **Copy session ID** puts your saved ID on the system clipboard. **Reset session ID** replaces it with a new random ID. The next request in ID mode uses the new ID. Resetting it leaves your selected mode and local collection unchanged. It does not erase the old [API history](#api) or server logs.

**Network requests.** Loading images, including startup images and notification previews, can send requests to the API and CDN. The app identifies itself by name and version in its HTTP requests. Our [request logging practices](#types-of-data-collected) apply to these requests.

**Automatic error reports.** Anime Images automatically sends reports of crashes and other errors to BugSnag, a service provided by SmartBear. We use these reports to diagnose and fix problems even when the app keeps running. Choosing **No session** for the image API does not turn off error reporting.

Reports can include the operation that failed, the error type and code, and a stack trace showing method names, source file names, and line numbers. They also include the app, operating system, and .NET versions, system and process architecture, regional settings, and the time of the error in UTC and local time with your time zone. SmartBear receives your IP address when the app connects to BugSnag.

The app keeps diagnostic logs on your device. It excludes log files, raw exception messages, full source file paths, browsing history, and your Nekosia session ID from error reports. Clearing local data does not delete reports already sent. How long reports remain available depends on the [BugSnag plan we use](https://www.bugsnag.com/pricing/).

We rely on our legitimate interest in keeping the app reliable (Article 6(1)(f)). See [your right to object](#users-rights) and [international transfers](#data-processing-principles). [SmartBear's data processing addendum](https://smartbear.com/legal/data-processing-addendum/) describes its safeguards for personal data.

**Local data.** Under **Settings > Cache & Data Management**, you can clear browsing history without deleting your illustration collection. **Clear local data** also removes the collection records, generated image and collection pages, and favicons. It resets your session ID and asks the built-in browser to clear its data, including cookies and cache. Some browser data may remain depending on the platform. You may need to sign in again.

This action keeps your settings, diagnostic logs, and separately downloaded files. To remove remaining app files, close the app and remove its dedicated Nekosia API data folder and, on Windows, the SessionId value described above. Keep any files you want to retain first.

Sites you open in the built-in browser receive your requests and can use their own cookies. The app may also contact those sites to retrieve their icons. Their privacy policies apply. Nekosia cannot remotely erase files on your device.

## Email and the optional newsletter {#email-correspondence}

OVHcloud handles email delivery and storage. Nekosia sends service messages such as activation, password reset, and inactivity notices as part of providing and securing your account. To answer support requests and document their resolution, the controller processes your contact details, messages, and attachments based on the controller’s legitimate interest in handling correspondence (Article 6(1)(f)). The controller deletes correspondence within 5 months after closing a case, except where retention is legally required or necessary for legal claims.

With your consent (Article 6(1)(a)), Nekosia may email you service news, API updates, and promotional information about Nekosia. This is optional. You can withdraw consent at any time in your profile settings, through the unsubscribe link in a newsletter, or by emailing support. Withdrawal stops future newsletters and does not affect the lawfulness of earlier processing.

## Account retention {#retention}

You can request account deletion at [support@nekosia.cat](mailto:support@nekosia.cat). In addition, scheduled cleanup applies to ordinary accounts without elevated roles.

- A local account that was never activated becomes eligible for removal after 12 days.
- An active account becomes eligible after 5 years of inactivity, based on account creation and last sign-in. Where the account has a reachable email address, cleanup requires an inactivity notice followed by at least 10 days without signing in. X accounts with a placeholder address cannot receive this notice.
- These are eligibility thresholds. Cleanup runs periodically. You can request deletion without waiting for inactivity.

## Service providers and international transfers {#data-processing-principles}

Nekosia’s servers and local backups are in Poland. Only the controller has administrative access to these servers.

- Cloudflare handles public traffic and protects the service. Turnstile can receive your IP address, browser details, and interaction signals. Cloudflare also acts as a separate controller when improving bot detection. See the [Turnstile privacy notice](https://www.cloudflare.com/turnstile-privacy-policy/).
- The registration page loads [hCaptcha](https://www.hcaptcha.com/privacy) to prevent automated sign-ups. Your browser contacts hCaptcha, and Nekosia sends your IP address and challenge response to hCaptcha for verification. The legal basis is the controller's legitimate interest in preventing abuse (Article 6(1)(f)).
- Your chosen sign-in provider, Discord for enabled correction notifications, and OVHcloud for email handle the data described above. Public profile information is available to other visitors.
- Pages that load the progress bar from the Sefinek CDN or the homepage view counter from the Sefinek API send technical requests to those services, including your IP address and browser headers. Fonts are served locally. Following a donation or QR code link opens a Ko-fi resource.
- The controller may disclose information to public authorities if legally required (Article 6(1)(c)).

External providers may process information outside the European Economic Area, including in the United States. The safeguards depend on the recipient and service. The [Cloudflare data processing agreement](https://www.cloudflare.com/cloudflare-customer-dpa/) describes applicable adequacy decisions and EU standard contractual clauses. Contact support for information about a particular transfer and how to obtain a copy of the relevant safeguards.

## Cookies and browser storage {#cookies}

See the [Cookies Policy](https://nekosia.cat/documentation?page=cookies) for session duration, local preferences, and removal instructions.

## Your rights {#users-rights}

Under the GDPR, you can request access, a copy, correction, deletion, or restriction of your personal data. Portability can apply to data you provided where automated processing is based on consent or a contract.

**You may object on grounds relating to your particular situation to processing based on legitimate interests, including personalization. You can object to direct marketing at any time.**

Email [support@nekosia.cat](mailto:support@nekosia.cat) with enough information to locate your data, such as your username or the approximate request time and time zone. Do not send passwords or sign-in tokens. The controller may ask for additional information if needed to verify your identity. The controller handles rights requests to comply with legal obligations (Article 6(1)(c)).

The controller responds without undue delay, normally within one month. If the complexity or number of requests warrants an extension of up to two more months, the controller will explain why within the first month. You can complain to your local supervisory authority or to [Poland's data protection authority](https://uodo.gov.pl/).

## Changes to this policy {#changes-to-privacy-policy}

This policy is updated when practices change. A policy update does not supply consent for a new purpose.
