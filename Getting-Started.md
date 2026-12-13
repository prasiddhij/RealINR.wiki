
## Requirements

To run REALINR locally, the following are recommended:

- Git
- Python 3
- A modern web browser
- Internet connectivity for exchange-rate retrieval

## Access the Application

The deployed application is available at:

https://prasiddhij.github.io/RealINR/

## Clone the Repository

Open a terminal and execute:

\`\`\`bash
git clone https://github.com/prasiddhij/RealINR.git
cd RealINR
\`\`\`

## Run the GitHub Pages Application Locally

Start a local Python HTTP server:

\`\`\`bash
python -m http.server 8000 --directory docs
\`\`\`

Open:

http://localhost:8000/

## Run the Python Tests

From the repository root:

\`\`\`bash
python -m unittest discover -s tests -v
\`\`\`

## Run the Cloudflare Application

The Cloudflare Worker is maintained separately.

Requirements:

- Python 3.12+
- Node.js 22
- uv

Execute:

\`\`\`bash
uv sync
uv run pywrangler dev
\`\`\`

## Troubleshooting

**Exchange rates are unavailable**

Check internet connectivity and the availability of the Frankfurter API. The application may use labelled fallback estimates.

**Historical charts are unavailable**

Historical observations require a successful API request. The application should display an availability message when data cannot be retrieved.

**Invoice records are missing**

Saved records use browser local storage. They are not automatically synchronised between browsers or devices.