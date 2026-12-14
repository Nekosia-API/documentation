---
title: API Endpoints
desc: Explore Nekosia's API documentation for seamless access to diverse anime images and related data, with detailed endpoint descriptions and session management.
tags: [nekosia, api, nekosia api, api endpoints, api documentation, image access, session management, image tags, API versions, base URL, category tags, shadow category, API sessions]
canonical: endpoints
createdAt: 28.07.2024
updatedAt: 14.12.2026
---

# API Endpoints Overview {#endpoints-overview}
Nekosia API offers various endpoints that provide access to a wide range of images and related information. Below is a list of all available endpoints along with a brief description of their functions.
It is also worth familiarizing yourself with the session mechanism, which allows for tracking displayed images for Users, helping to avoid showing duplicate images.

## Available API Versions {#available-api-versions}
Click [here](https://nekosia.cat/documentation?page=introduction#api-versions) to see the list of available API versions.

## Base URL Information {#base-url}
All API requests should be directed to the base URL [`api.nekosia.cat/api/v1`](https://api.nekosia.cat/api/v1). This URL serves as the foundation for all endpoint calls within the API.

## Tags and categories {#tags-and-categories}
### Main categories {#main-categories}
`random`, `catgirl`, `foxgirl`, `wolfgirl`, `animal-ears`, `tail`, `tail-with-ribbon`, `tail-from-under-skirt`<br>
`cute`, `cuteness-is-justice`, `blue-archive`, `girl`, `young-girl`, `maid`, `maid-uniform`, `vtuber`, `w-sitting`, `lying-down`, `hands-forming-a-heart`, `wink`, `valentine`, `headphones`<br>
`thigh-high-socks`, `knee-high-socks`, `white-tights`, `black-tights`, `heterochromia`, `uniform`, `sailor-uniform`, `hoodie`, `ribbon`, `white-hair`, `blue-hair`, `long-hair`, `blonde`, `blue-eyes`, `purple-eyes`

### More tags {#tags}
- You can find the full list of tags on the [Booru website](https://nekosia.cat/booru/tags).
- Endpoint with all tags, anime titles, and characters: [`/tags`](https://api.nekosia.cat/api/v1/tags)


## GET /images/:category {#get-image-category}
This endpoint allows you to fetch random images from a selected category.

### Parameters {#parameters}
> `/images/:category?count={int}&additionalTags={string}&blacklistedTags={string}&rating={string}&hideAI={boolean}&session={string}&id={string}`
- `:category` - Check the available tags on [our Booru page](https://nekosia.cat/booru/tags). Each image is assigned to one main category.
- `?count` (default: `1`) - The number of images to fetch (default: 1, maximum: 20). The higher the number, the longer the server response time (in milliseconds).
- `&additionalTags` - Additional tags to include when searching for images, separated by commas (up to 20).
- `&blacklistedTags` - Tags to exclude from the search results, separated by commas (up to 20).

Tags and the category are case-insensitive, and spaces or underscores work like hyphens (`Cat_Girl` is the same as `catgirl`). Known aliases resolve to their tag, for example `neko` and `cat-girl` to `catgirl`. A tag that cannot be a valid tag returns a `400` error naming the parameter.
- `&hideAI` (default: `false`) - Set to `true` to exclude images marked as AI-generated. Unlabeled images may still appear.
- `&rating` (default: `safe`) - Filters images by content rating. Accepted values: `safe` and `suggestive`. Any other value returns a `400` error. See [Content Ratings](https://nekosia.cat/documentation?page=introduction#content-ratings) for more details.
- `&session` - Optional session type used to avoid duplicates. Accepted values: `ip` and `id`.
- `&id` - Optional session identifier used when `session=id`.

### Response Structure {#response-structure}
```json
{
    "success": Boolean,
    "status": Int,
    "key": undefined || String,
    "count": Int,
    "id": String,
    "colors": { "main": "#Hex", "palette": ["#Hex1", "#Hex2", "#Hex3", "#Hex4", "#Hex5", "#Hex6", "#Hex7", "#Hex8", "#Hex9", "#Hex10", "#Hex11", "#Hex12", "#Hex13", "#Hex14"] },
    "image": {
        "original": { "url": String, "extension": String },
        "compressed": { "url": String, "extension": String }
    },
    "metadata": { "original": { "width": Int, "height": Int, "size": Int, "extension": String, "colorProfile": String || null }, "compressed": { "width": Int, "height": Int, "size": Int, "extension": String, "colorProfile": String || null } },
    "category": String,
    "tags": [String, String, String, String, String...],
    "rating": "safe" || "suggestive",
    "anime": { "title": String || null, "character": String || null },
    "source": { "url": String || null, "direct": String || null },
    "attribution": { "artist": { "username": String || null, "profile": String || null }, "copyright": String || null }
}
```
In the response above, `count` indicates how many images matched the current query after filters were applied.

`metadata.original.colorProfile` and `metadata.compressed.colorProfile` give the name of the ICC color profile embedded in the file (for example `Display P3`). `null` means the file has no profile and should be read as sRGB.

### Example Request {#example-request-1}
> **GET** /images/**cute**?**count**=3&**additionalTags**=white-hair,uniform&**blacklistedTags**=short-hair,sad,maid


### Filters {#filters}
Categories (`:category`) are essentially tags, but with additional filters applied to ensure content safety.
These filters protect users from potentially inappropriate content and ensure compliance with our policy.
Therefore, if you request catgirl images (`/images/catgirl`), you will never receive anime girl images in swimsuits, for example.

#### How to Bypass Filters? {#bypass-filters}
The Nekosia API offers a special category named `nothing`, which differs in both its operation and purpose from standard categories.
Using this category allows you to retrieve images randomly based **only** on User-specified Tags, without applying the additional safety filters that are ALWAYS assigned to each category.

The `nothing` category provides complete freedom in content selection, which is particularly useful when a user wants unrestricted access to images without the default constraints.
This means that no automatic filter, which might block some images due to their potentially inappropriate nature, will be applied.

#### Important {#bypass-filters-important}
Keep in mind that bypassing filters means that the full responsibility for the safety and appropriateness of displayed content rests solely with you.
The API serves only `safe` and `suggestive` rated images.

#### Example Request {#bypass-filters-example}
> **GET** /images/**nothing**?**count**=3&**additionalTags**=cat-ears,fox-ears,wolf-ears&**blacklistedTags**=dog-ears
> <br><br>
> `:category` - Must be set to `nothing`.<br>
> `additionalTags` - **Required.** At least one tag must be provided. Without it, the API returns a `400` error.


### Sessions {#sessions}
The API supports a session mechanism, which allows for tracking displayed images for Users. This way, you can avoid displaying duplicate images.
Sessions can be identified by the User's IP Address or a unique session identifier (e.g., an external system user ID, such as Discord).

#### Types of Sessions {#session-types}
- `ip` - Session identified based on the User's IP Address. This is useful when you do not have a unique user identifier.
- `id` - Session identified based on a unique user identifier passed in the `id` parameter. This can be, for example, a specific person's ID on Discord.

#### Session Parameters {#session-parameters}
- `session` - Type of session (`ip` or `id`).
    - `ip` - Session identified based on the User's IP Address.
    - `id` (recommended) - Session identified based on a unique user identifier.
- `id` - Unique user identifier if `session` is set to `id`. Otherwise, the parameter is ignored. The identifier must meet the following conditions:
    - Length of 4 to 128 characters.
    - No special characters such as: `!@#$%^&*()_+{}|:"<>?`

#### Example Requests {#session-example-requests}
1. Session identified based on the IP address:
   > **GET** /images/catgirl?**session**=ip&**additionalTags**=foxgirl,wolfgirl,tail&**blacklistedTags**=doggirl

2. Session identified based on a unique user identifier (e.g., from Discord):
   > **GET** /images/catgirl?**session**=id&**id**=437808476106784770&**additionalTags**=foxgirl,wolfgirl,tail&**blacklistedTags**=doggirl

#### Important Notes {#session-important-notes}
1. **Uniqueness of IP-based sessions**:  
   IP-based sessions may not be fully unique, especially in shared networks.

2. **Uniqueness of session identifiers**:  
   Session identifiers (`id`) should be sufficiently long and unique to ensure session uniqueness. Using unique identifiers such as external system user IDs (e.g., Discord) ensures precise session tracking and avoids image duplication.

3. **Session storage time**:
   Sessions are stored for 7 days, after which they are automatically deleted.

4. **Resetting sessions**:  
   If the user views all available images from a given category, the system automatically resets the session for that user, allowing random images to be displayed again.

5. **Security and privacy**:  
   Session identifiers and IP addresses are stored with the highest standards of security and privacy. This data is used solely for tracking displayed images and is not shared with third parties.

#### Use Cases {#session-use-cases}
- `session=ip`: Can be used in cases where the user is not logged in, when the service does not offer a login feature, or when there is no way to identify a specific user.
- `session=id`: Recommended for example for Discord bots. With this solution, the user will never encounter duplicate images.


## GET /getImageById/:id {#get-by-image-id}
Retrieve details about a specific image.

### Example Request {#example-request-2}
> **GET** /getImageById/66bc6b7481a59a1cf2c79db5

### Via curl {#via-curl}
```bash
curl https://api.nekosia.cat/api/v1/getImageById/66bc6b7481a59a1cf2c79db5
```


## GET /image-of-the-day {#image-of-the-day}
Returns the Catgirl of the Day, the same image that is featured on the [Nekosia homepage](https://nekosia.cat) and [Booru](https://nekosia.cat/booru). A new safe image is picked every day at midnight UTC. The response has the same structure as other image endpoints, plus a `date` field (`YYYY-MM-DD`, UTC).

### Example Request {#example-request-image-of-the-day}
> **GET** /image-of-the-day

### Via curl {#via-curl-image-of-the-day}
```bash
curl https://api.nekosia.cat/api/v1/image-of-the-day
```


## GET /tags {#tags-endpoint}
Retrieve a full list of all tags, anime titles, and characters.
