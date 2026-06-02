[Airbnb Host Properties List Scraper](https://apify.com/creation/airbnb-host-properties-list-scraper?fpr=data)

# Airbnb Host Listings Scraper

This Apify Actor extracts all property listing URLs associated with a specific Airbnb Host profile. It handles pagination, dynamic API requests, and provides a clean list of room URLs.

## Features

- **Host Profile Support:** Works with both `/users/show/` and `/users/profile/` URL formats.
- **Automatic Pagination:** Automatically detects if a host has multiple pages of listings and fetches them all.
- **Robust Error Handling:** Implements exponential backoff and retries for network issues or rate limiting.
- **ID Extraction:** Intelligently decodes Airbnb's internal Base64 IDs to generate standard room URLs.

## How to Use

1. **Input:** Provide the full URL of the Airbnb host profile you want to scrape.
2. **Process:** The actor will:

- Extract the Host ID from the URL.
- Query Airbnb's internal GraphQL API.
- Iterate through all pages of the host's "Stay Supply."
3. **Output:** You will receive a JSON object containing the host details and an array of property URLs.

## Input Example

```
{
  "url": "https://www.airbnb.co.in/users/show/506220867"
}
```

or

```
{
  "url": "https://www.airbnb.co.in/users/profile/1470275510041339444"
}
```

## Output Example

```
[
  {
    "host_url": "https://www.airbnb.co.in/users/show/506220867",
    "total_count": 3,
    "urls": [
      "https://www.airbnb.com/rooms/1615002379141483609",
      "https://www.airbnb.com/rooms/854065432551935839",
      "https://www.airbnb.com/rooms/851221457069159416"
    ],
    "scraped_at": "2026-02-07 06:47:04"
  }
]
```

## Technical Details

- **Language:** Python 3.11
- **Libraries:** `requests`, `apify-client`, `fake-useragent`