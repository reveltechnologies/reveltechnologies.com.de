# reveltechnologies.com.de

Static website structure with a blank home page (`index.html`).

## Directory Structure

```text
.
├── assets/
│   ├── css/
│   │   ├── reset.css       # Modern CSS reset
│   │   ├── tokens.css      # Design tokens (colors, typography, spacing)
│   │   └── main.css        # Base & layout styles
│   ├── fonts/              # Self-hosted web fonts
│   ├── icons/
│   │   └── favicon.svg     # Site icon
│   ├── images/             # Raster/vector media assets
│   │   └── projects/       # Project icons
│   └── js/
│       └── main.js         # ES module entry point
├── pages/                  # Additional static subpages
├── .editorconfig
├── .gitignore
├── 404.html
├── index.html              # Blank home page
├── robots.txt
├── site.webmanifest
└── sitemap.xml
```

## Local Preview

Serve the root directory with any static HTTP server, for example:

```bash
python -m http.server 8080
```
