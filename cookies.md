---
title: Cookies
desc: How Nekosia uses cookies, local storage, and session storage.
tags: [cookies, nekosia, api, cookies policy, nekosia api cookies, cookies management, privacy, cookies usage, session cookies, third-party cookies]
canonical: cookies
createdAt: 28.07.2024
updatedAt: 13.12.2026
---

# Cookies Policy {#cookies-policy}

This page describes browser storage on nekosia.cat. The [Privacy Policy](https://nekosia.cat/documentation?page=privacy-policy) covers server logs, API sessions, Booru votes, and the Anime Images desktop app.

## What the website stores {#types-of-cookies}

- **Sign-in and sessions.** The HTTP-only `connect.sid` cookie links your browser to a session in Redis. It is configured for 52 days and can be renewed when the session changes. It lets the website recognize your session across requests. Closing your browser may leave you signed in.
- **Guest voting.** When you try to rate an image without signing in, the site sets a signed, HTTP-only cookie named `__Host-nekosia-voter` for 90 days. It lets you see and change your votes and helps prevent duplicate votes. Browsing alone does not set this cookie. Clearing it prevents the site from recognizing those votes in your browser.
- **Notices.** When you dismiss the cookie notice or Booru information panel, `cookiesAccepted` or `booruInfo` remembers your choice for 60 days. Dismissing a notice does not authorize unrelated processing.
- **Tab storage.** Session storage can remember page and documentation scroll positions and a one-time display choice for suggestive content. It normally clears when the tab session ends.
- **Older local storage entries.** Earlier versions stored a homepage effect counter and the documentation scroll position in local storage. The site no longer uses those entries. You can remove them by clearing site data.

## External services {#third-party-cookies}

Cloudflare protects the website and may use browser storage or security cookies for its challenges. See [Cloudflare's cookie information](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/cloudflare-cookies/). The registration page loads [hCaptcha](https://www.hcaptcha.com/privacy), which may use browser storage to verify requests. If you sign in through an external provider, that provider manages its own sign-in cookies.

## Managing cookies {#managing-cookies}

You can block or clear cookies and other site data in your browser settings. This can sign you out, reset choices, or prevent sign-in. Clearing cookies does not delete your account, votes, saved images, or server logs. To request deletion of personal data, email [support@nekosia.cat](mailto:support@nekosia.cat).
