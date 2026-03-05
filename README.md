# Custom Metadata Link Template

A minimal HTML template for creating custom landing pages that redirect to a destination URL while displaying custom metadata (image, title, description) when shared on social media.

## Purpose

When you share a link on social platforms (Instagram, Facebook, WhatsApp, Twitter, LinkedIn), the preview shows the destination site's image and text. This template lets you:

- **Control the preview**: Use your own thumbnail image and copy when the link is shared
- **Redirect visitors**: Send users to your target URL (event page, store, etc.) when they open the link
- **Reuse the template**: Clone and update a few values to create new custom links for different campaigns or events

## How to Create a New Custom Link

### 1. Replace the thumbnail image

- Add your image file to the project root (e.g. `image.jpeg`, `image.png`)
- Recommended size: 1200×630 px for best results on social platforms

### 2. Update the redirect URL

In `index.html`, find the meta refresh tag and change the `url=` value:

```html
<meta
  http-equiv="refresh"
  content="0;url=YOUR_DESTINATION_URL_HERE"
/>
```

### 3. Update the metadata

Edit these tags in the `<head>` of `index.html`:

| Tag | Purpose |
|-----|---------|
| `<title>` | Browser tab title |
| `meta name="description"` | General page description |
| `meta property="og:image"` | Image path for social preview (e.g. `image.jpeg`) |
| `meta property="og:image:type"` | Image MIME type (`image/jpeg` or `image/png`) |
| `meta property="og:title"` | Title shown in social preview |
| `meta property="og:description"` | Description shown in social preview |
| `meta name="twitter:image"` | Image for Twitter/X preview |

### 4. Deploy

Host the `index.html` and image file on any static hosting (GitHub Pages, Netlify, Vercel, etc.). The page will redirect visitors immediately while keeping your custom preview when shared.

## File Structure

```
.
├── index.html    # Landing page with metadata and redirect
├── image.jpeg    # Thumbnail for social sharing (replace with your image)
└── README.md     # This file
```
