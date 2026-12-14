---
title: Version history
desc: Detailed version history of Nekosia API, including updates, new features, and compatibility notes.
tags: [changelog, changelogs, nekosia changelog, nekosia api changelog, nekosia api version history, nekosia version history, nekosia api docs changelog, version history, api updates, nekosia updates]
canonical: changelog
createdAt: 28.07.2024
updatedAt: 14.12.2026
---

# Changelog {#changelog}
Nekosia and Booru are continuously developed. Each new version brings new features, important security fixes, and numerous improvements.
Not all changes are documented here; we record only the most significant ones that may affect how the Service or API is used.
We use [semantic versioning](https://nekosia.cat/documentation?page=introduction#semver).

Entries are sorted from newest to oldest. Labels: `[WWW]`, `[API]`, `[CDN]`, `[CRON]`.

### [API] v1.5.0+20261214 {#api-20261214}
1. Added the optional `hideAI` parameter to `GET /api/v1/images/:category`. Set `hideAI=true` to exclude images marked as AI-generated. Omitting the parameter or setting it to `false` keeps the default behavior.

### [WWW] [API] Terms and privacy updates {#terms-20261213}

1. Automated API requests must identify the application and version, with a working project URL or a public, monitored contact email. Existing integrations have 30 days from publication to comply. See [examples and exceptions](https://nekosia.cat/documentation?page=tos#api-user-agent).
2. The [Terms of Service](https://nekosia.cat/documentation?page=tos) prohibit scraping, bulk downloads, and AI training. They also clarify the rules for donations, commercial projects, and direct image links.
3. The [Privacy Policy](https://nekosia.cat/documentation?page=privacy-policy) and [Cookies Policy](https://nekosia.cat/documentation?page=cookies) explain request logging, automated abuse reports, registration checks, and browser storage.
4. The [API rules](https://nekosia.cat/documentation?page=tos#api-terms-of-use) now cover public proxies, retries, and access blocks. The terms also clarify testing permissions, integration updates, protection of artist credits, and restrictions on image use and manipulation of statistics.

### [API] v1.4.0-rc.1+20261016 {#api-20261016}
1. Added `metadata.original.colorProfile` and `metadata.compressed.colorProfile` fields, which contain the name of the ICC color profile embedded in the image file. If the file has no color profile, the value is `null` (meaning sRGB should be assumed).

### [WWW] v1.7.0-rc.1+20261016 {#www-20261016}
1. Image color profiles and orientation are now preserved when saving metadata, so colors look just as the artist intended. Some images should now display more accurate colors.
2. Fixed an issue where keywords containing characters outside Latin-1 were saved incorrectly in the image IPTC metadata.
3. Accounts that are not activated within 12 days of registration are now deleted automatically.
4. Accounts that have not been logged into for 5 years are now deleted automatically. An email notification is sent 10 days before deletion, and simply logging in cancels it.
5. Long source links on Booru image pages are now shown as a "Click here" button.
6. Improved image protection in Booru: its pages are now guarded by a Cloudflare challenge (Managed Challenge) against mass downloading by unverified bots and scrapers, including those collecting images to train AI models. Verified bots are not blocked.
7. Refreshed the homepage with new icons and updated information about image protection, copyright and DMCA.
8. The version badge on the homepage now links to the changelog.
9. Multi-tag search in Booru now requires a free account, which protects it from automated scraping. Searching for a single tag remains available to everyone.

### [CRON] v2.5.0-rc.1+20261016 {#cron-20261016}
1. Added jobs to automatically delete accounts that were never activated after registration and accounts that have not been logged into for 5 years. Inactive accounts receive an email notification before deletion.

### [API] v1.3.0-rc.1+20261012 {#api-20261012}
1. Added the `/api/v1/image-of-the-day` endpoint.

### [WWW] v1.6.0-rc.1+20261012 {#www-20261012}
1. Added multi-tag search in Booru with tag exclusion (e.g. `cat-ears -sad`) and quick refine links in the sidebar.
2. Series and character names on image pages now link to their tag pages.
3. Added the For you feed with recommendations based on liked and bookmarked images.
4. Added following of tags, series, characters and artists, with a dedicated Following feed.
5. Added Atom feeds for the newest images and for every tag, series, character and artist.
6. Added the Catgirl of the Day to the homepage and Booru.
7. Added a profile setting to hide selected tags in Booru.
8. Added keyboard navigation between images with the left and right arrow keys.
9. Old and aliased tag URLs now redirect to their current tag page.
10. Improved image metrics with 7-day and 30-day ranges and history that runs up to the current day.
11. Moved votes and bookmarks to dedicated storage for better performance and reliability.
12. Added AI hints and an image change history with undo in the admin panel.
13. Refreshed the Booru sidebar, bookmark controls and profile settings layout.
14. Fixed various bugs.

### [WWW] v1.5.0-rc.1+20261009 {#www-20261009}
1. Improved AI-powered image tagging using the GPT-6.1-Sol model.
2. Optimized AI component workflows and overall performance.
3. Improved the image classification function used for illustrative purposes only.
4. Added titles and descriptions for AI-processed images in Booru.
5. Improved and standardized the tag input and selection panel.
6. Added missing tags and corrected existing tags across nearly all images.
7. Improved image previews and overall usability in Booru.
8. Improved Booru feed performance.
9. Reduced layout shifts caused by lazy-loaded images.
10. Improved the reliability of voting and bookmarking.
11. Enhanced account and session security.
12. Added one-click unsubscribe functionality to newsletter emails.
13. Optimized backend performance and stability.
14. Updated dependencies to their latest versions.

### [API] v1.2.7-rc.1+20261009 {#api-20261009}
1. Optimized the backend.
2. Fixed various known bugs.
3. Updated dependencies to the latest versions.

### [CDN] v2.3.2-rc.1+20261006 {#cdn-20261006}
1. Updated dependencies to the latest versions.

### [CRON] v2.4.4-rc.1+20261006 {#cron-20261006}
1. Updated dependencies to the latest versions.

### [WWW] v1.4.13-rc.1+20260906 {#www-20260906}
1. Added a profile setting to hide AI-generated images in Booru.
2. Optimized the backend.
3. Polished the Modification Request form - fixed inconsistent label spacing and field heights, restyled the dropdown arrow, and slightly enlarged the tag text for better readability.
4. Updated dependencies to the latest versions.

### [WWW] v1.4.12-rc.1+20260826 {#www-20260826}
1. Refreshed the Nekosia logo graphics in the main navigation bar and Anime Booru.
2. Replaced the homepage illustration, Discord invitation banner, and social sharing preview with new Nekosia-themed artwork.
3. Refreshed the 404 and 500 error pages with dedicated artwork and friendlier messages.
4. Updated dependencies to the latest versions.

### [WWW] v1.4.11-rc.1+20260823 {#www-20260823}
1. Refreshed the site logo and favicon set.
2. Simplified the navbar branding - removed the logo swap on scroll and the per-page logo color variants.
3. Fixed the new navbar logo rendering oversized.
4. Minor SEO and `<head>` cleanup.
5. Fixed the homepage's particle background not showing up on some non-touch laptops.
6. Reworked the homepage particle colors for better, more even visibility across the whole cover image.
7. Fixed button background gradients snapping instantly on hover/active instead of transitioning smoothly.

### [WWW] v1.4.10-rc.1+20260802 {#www-20260802}
1. The backend has been optimized.

### [WWW] v1.4.9-rc.1+20260728 {#www-20260728}
1. Added support for uploading images from DeviantArt to Nekosia (in the service's admin panel).
2. Cleaned up the code and introduced other fixes.

### [WWW] v1.4.8-rc.1+20260726 {#www-20260726}
1. Major SEO fixes and improvements.
2. Improved the frontend and backend of the documentation section.
3. Updated dependencies to the latest version.

### [WWW] v1.4.7-rc.1+20260716 {#www-20260716}
1. Optimized HTTP server clustering.
2. Reworked WebSocket server clustering by moving it to a separate process.
3. Introduced backend and frontend improvements focused on code consistency, cleanup, and optimization.
4. Updated dependencies to the latest version.

### [WWW] v1.4.6-rc.1+20260713 {#www-20260713}
1. Improvements and optimizations to documentation rendering.
2. Updated dependencies to the latest version.

### [WWW] v1.4.5-rc.1+20260617 {#www-20260617}
1. Added password reset - if you forget your password, you can now request a reset link by email straight from the login page.
2. Improved security and introduced backend optimizations.
3. Updated dependencies to the latest version.

### [WWW] v1.4.4-rc.1+20260601 {#www-20260601}
1. Images can now have multiple character names assigned (comma-separated). The `anime.character` field has been migrated to `anime.characters` (array) in the database. API v1 remains backward-compatible - the `character` field is still returned as a string. In a future API v2 release (if it happens), this field may be returned as a native array.
2. Updated dependencies to the latest version across all projects.

### [WWW] v1.4.3-rc.1+20260510 {#www-20260510}
1. Fixed known issues with oAuth2 for X.
2. Updated dependencies to the latest version.

### [WWW] v1.4.2-rc.1+20260422 {#www-20260422}
1. Improved and corrected documentation - cookies policy, privacy policy, ToS, and API endpoint descriptions.
2. Documented `session` and `id` parameters for the `/images/:category` endpoint; added clarification on the `count` field.
3. Various documentation fixes and wording improvements.
4. Updated artist usernames to their current versions and refreshed EXIF metadata across all affected images.

### [WWW] v1.4.1-rc.1+20260421 {#www-20260421}
1. Improved SEO for Booru image pages.
2. Fixed image info panel layout - shadows and hover animations were being clipped.
3. Improved live statistics on the home page (WebSocket).
4. Consolidated SVG icons into a single sprite file for faster loading.
5. Improved dialog and toast notification handling.
6. Various bug fixes and improvements.

### [WWW] v1.4.0-rc.1+20260414 {#www-20260414}
1. Removed the comments feature from Nekosia Booru.
2. Added animated particle backgrounds to role badges.
3. Added the Contributor role - awarded automatically when a modification request is accepted.
4. Various improvements and cleanup.

### [CDN] v2.3.0-rc.1+20260414 {#cdn-20260414}
1. Performance and reliability improvements.
2. Various bug fixes and code quality improvements.

### [WWW] v1.3.2-rc.1+20260407 {#www-20260407}
1. Added a newsletter system in the admin panel.
2. Added a dedicated unsubscribe page with one-click unsubscribe support (RFC 8058).
3. Replaced the markdown-based email pipeline with direct HTML templates.
4. Improved email appearance.
5. Improved role styling.
6. Improved user profile settings, reordered options and added a link to the privacy policy section on email correspondence.
7. Added a hidden Easter egg on the home page. 🐾
8. Various bug fixes and code quality improvements.

### [WWW] v1.3.1-rc.1+20260406 {#www-20260406}
1. Improved the appearance of the main page.
2. Improved error page styling.
3. Added a role system.
4. Updated the color palette for each image.
5. Added a dedicated script for toasts and dialogs.
6. Page title now cycles through cute kawaii messages while the tab is in the background.

### [WWW] v1.3.0-rc.1+20260402 {#www-20260402}
1. Redesigned and improved the appearance of the homepage and several other pages.
2. Fixed the user menu appearance in the navbar across various display scenarios.
3. Added tag-based image search in Nekosia Booru.
4. Added filtering options in Nekosia Booru.
5. Improved user settings in Nekosia Booru.
6. Added the ability to search images by artist name.
7. Introduced AI-powered image tagging (images can still only be uploaded by the administrator).
8. Login via X (formerly Twitter) now uses OAuth2.
9. Various improvements to other authentication services.
10. Improved error handling - the server now returns dedicated error pages instead of empty responses.
11. ~~Production builds now serve only minified and optimized code for faster loading.~~
12. Introduced a new metrics system available exclusively to administrators.
13. Cleaned up the database schema and collections to improve performance and workflow quality.
14. Added a Privacy Policy link in the footer.
15. Minor documentation improvements - enhanced clarity and consistency.
16. General improvements to performance, security, and code quality.

### [API] v1.2.6-rc.1+20260402 {#api-20260402}
1. The `rating` parameter is now validated - providing an invalid value results in a `400` response instead of silently falling back to `safe`.
2. The `nothing` category without `additionalTags` now returns a descriptive `400` error instead of a generic "no results found" message.
3. The `/tags` endpoint now returns only tags from images with `published: true`. Previously, it exposed tags from unpublished images.
4. Removed a non-functional category blocking condition that was never satisfied.
5. Code quality improvements and optimizations.

### [CRON] v2.4.3-rc.1+20260402 {#cron-20260402}
1. Detection of similar images has been improved.
2. General improvements to performance and code quality.

### [WWW] v1.2.15-rc.1+20260225 {#www-20260225}
1. Improved and refined the appearance of the homepage (mainly the cover).
2. Fixed certain issues with `noscript`.
3. Various bug fixes and improvements.
4. Dependencies updated to the latest stable versions.

### [WWW] v1.2.4-rc.1+20260115 {#www-20260115}
1. Performance and quality improvements.
2. Dependencies updated to the latest stable versions.
3. Other fixes.

### [WWW] 24.06.2025 {#www-20250624}
1. Performance and quality improvements.
2. Dependencies updated to the latest stable versions.
3. Updated EXIF data for each image.

### [API] 18.04.2025 {#api-20250418}
1. Updated dependencies to the latest version.
2. Added the `random` category. This category is also covered by filters by default.

### [API] 20.03.2025 {#api-20250320}
1. Updated dependencies to the latest version.
2. Added aliases for the word `ribbon`. From now on, when you use the `ribbon` category, the API will return images with ribbons in various colors.
3. Other fixes.

### [API] 20.01.2025 {#api-20250120}
1. Updated dependencies to the latest version.

### [API] 19.12.2024 {#api-20241219}
1. The minimum length of the `id` parameter was changed from 6 to 4 characters. Valid range: 4–128 characters.
2. Updated dependencies.

### [WWW] 2024-12-16 {#www-20241216}
1. Updated dependencies.
2. Other fixes.

### [API] 12.11.2024 {#api-20241112}
1. Updated `/api/v1/tags`.

### [API] 06.11.2024 {#api-20241106-b}
1. The `images` field has been removed from the API responses and replaced by `count`.

### [API] 06.11.2024 {#api-20241106-a}
1. The `identifier` field has been removed from API responses.
2. An `images` field has been added to API responses to show the number of filtered images.
3. `shadow` has been replaced with `nothing`, which serves the same purpose. Click [here](https://nekosia.cat/documentation?page=endpoints#filters) for more information.
4. The script managing tag filters has been restructured.
5. Further quality improvements have been implemented.

### [API] 04.10.2024 {#api-20241004}
1. Updated tags.
2. Added `/api/v1/tags`.
3. Updated dependencies.

### [API] 07.09.2024 {#api-20240907}
1. Added a new `rating` parameter for `/images`. The default rating in every response is `safe`.
2. The `key` field in the JSON response can now be `undefined`.
3. Minor adjustments were made.

### [WWW] 2024-08-19 {#www-20240819}
1. Released the official [nekosia.js](https://www.npmjs.com/package/nekosia.js) module.
2. Website and documentation improvements.
3. Created the `tos.md` document.

---

*The following entries have no recorded release date.*

### [CDN] v2.2.4 {#cdn-224}
1. Resolved an issue where the server would crash when a client attempted to download a large file.
2. Updated dependencies to the latest version.

### [CDN] v2.2.1 {#cdn-221}
1. Resolved an issue where a worker in the cluster would suddenly restart when handling too many requests at the same time.
2. Updated dependencies to the latest version.
3. Other fixes.

### [WWW] v1.2.12 {#www-1212}
1. Performance and quality improvements.
2. Dependencies updated to the latest stable versions.
3. UI improvements.
4. Bugfixes.
5. Documentation improvements.

### [WWW] v1.2.9 {#www-129}
1. Performance and quality improvements.
2. Dependencies updated to the latest stable versions.

### [WWW] v1.2.8 {#www-128}
1. Other optimizations.
2. Updated dependencies to the latest version.

### [WWW] v1.2.7 {#www-127}
1. Updated dependencies to the latest version.
2. Quality fixes.

### [WWW] v1.2.6 {#www-126}
1. Updated dependencies to the latest version.

### [WWW] v1.2.5 {#www-125}
1. Updated dependencies to the latest version.
2. Other quality fixes.

### [WWW] v1.2.4 {#www-124}
1. Updated dependencies to the latest version.
2. Added the Swift wrapper [jezreelbarbosa/NekosiaAPI](https://github.com/jezreelbarbosa/NekosiaAPI) to the official [documentation](https://nekosia.cat/documentation?page=wrappers).

### [WWW] v1.2.3 {#www-123}
1. Updated dependencies to the latest version.
2. Other fixes.

### [WWW] v1.2.2 {#www-122}
1. Updated dependencies to the latest version.
2. Small fixes.

### [WWW] v1.2.1 {#www-121}
1. Resolved issues related to voting functionality.
2. UI improvements.

### [WWW] v1.2.0 {#www-120}
1. Resolved issues related to voting functionality.
2. Removed specific data caching in booru that had no impact on backend performance.
3. Reset all statistics and votes.
4. Improved responsiveness and made slight UI enhancements in booru.
5. Added the ability to vote on images from their full view.
6. General performance and quality improvements.

### [WWW] v1.1.4 {#www-114}
1. Bugfixes.

### [WWW] v1.1.2 {#www-112}
1. Slightly improved the color scheme of profile tabs on Booru.
2. Corrected sentences.
3. Updated all npm modules.
4. Implemented various quality improvements and enhancements.

### [WWW] v1.1.0 {#www-110}
1. Improved the appearance of photo cards.
2. Added fields for twin images and similar images.
3. Other enhancements.
4. Bug fixes.

### [WWW] v1.0.2 {#www-102}
1. Added a full image preview feature when clicking on an image (on the Booru page).
2. Minor website and SEO tweaks.
3. Other fixes.
