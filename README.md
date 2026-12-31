# FreeMetadata — AI Stock Metadata Workspace

This is a static, browser-based rebuild of the supplied FreeMetadata page. It is designed for GitHub Pages and does not require a PHP server.

## Features

- Upload multiple image, video, SVG, PDF, EPS and AI files.
- Generate stock metadata (title, description, keywords and category) from an image/video preview where the browser can read it.
- Generate an image-generation prompt from an image or sampled video frame.
- Edit generated metadata before export.
- Export General CSV, Adobe Stock CSV and Shutterstock CSV, or bundle all three CSVs into one ZIP.
- Connect your own API keys for Gemini, OpenRouter, Mistral, Groq, OpenAI, Claude and Grok.
- Each key is tested against the provider's models endpoint first. Only a successful test is saved.
- Keys are stored in that visitor's browser `localStorage`; they are not embedded in this repository and are not sent to a FreeMetadata server.

## GitHub Pages setup

1. Extract the ZIP.
2. Upload the contents of this folder to the root of a GitHub repository (so `index.html` is at the repository root).
3. In GitHub, open **Settings → Pages** and publish from the branch and root folder containing `index.html`.
4. Open the published HTTPS site, choose **API Providers**, select a provider, paste your own API key, and press **Test & Save**.
5. After a successful test, choose the model, upload files and generate metadata.

## API key and privacy notes

- API keys are stored locally in the current browser profile only after a successful test.
- The key is sent directly from the visitor's browser to the selected AI provider when testing or generating. It is not sent to this project's owner.
- `localStorage` is not encrypted. Do not save a key on a shared/public device. Remove the key from API Providers when finished on a shared device.
- Browser requests depend on each provider allowing cross-origin (CORS) requests. If a provider blocks browser requests, the browser will show a network/CORS error. GitHub Pages cannot bypass that restriction; a separate secure HTTPS backend would be needed for that provider.
- Do not place API keys in source code, HTML, JavaScript, GitHub commits, screenshots or public messages.

## File preview limitations

- Common raster images (JPG, PNG, WEBP and browser-supported formats) can be visually analysed.
- SVG is rasterized in the browser for visual analysis.
- Video analysis samples one frame from the video; it does not analyse every frame or the full soundtrack.
- PDF, EPS and AI files are accepted into the queue, but this browser-only build does not parse their vector/page contents. For visual analysis, upload a JPG/PNG preview alongside them. Without a preview, the AI can only use the filename and user instructions.

## CSV formats

- Adobe Stock export uses `Filename, Title, Keywords, Category, Releases`. The category is exported as an Adobe Stock category number (the category labels follow Adobe’s published list). Adobe's current CSV requirements specify exact filenames, a maximum of 70 characters for titles, up to 50 keywords, and numeric category values. Always compare the generated file with the current official contributor template before uploading. Official references: https://helpx.adobe.com/stock/contributor/manage-your-portfolio/csv-requirements-content.html and https://submit.shutterstock.com/help/en/articles/10617486-how-do-i-include-existing-metadata-with-my-content-submission.
- Shutterstock export uses `Filename, Description, Keywords, Categories, Illustration, Mature Content, Editorial`. Categories are mapped to a Shutterstock category name; optional flags default to `No`. Review each category and flag manually before upload.
- General CSV is a convenience format and is not intended as an upload template for a specific marketplace.

## Important

AI output is a draft, not a guarantee of marketplace acceptance or downloads. Check titles, keywords, categories, filenames, editorial status, releases and all visible content yourself before submitting to any stock marketplace.

## Project contacts

- Email: smdimtiazalom@gmail.com
- Phone: +8801884630886
