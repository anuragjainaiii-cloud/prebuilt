# PDF Voice 3.0.3 — tested prebuilt Vercel deployment

This package contains the actual tested Next.js static export, including the PDF.js worker. No build, dependency installation, API key or environment file is needed.

## Deploy

1. Extract this ZIP.
2. Create a fresh GitHub repository (or clean branch) for the prebuilt site. Upload the complete public folder and vercel.json to its root. Include every nested file in public/_next; do not upload the ZIP itself or mix in the Next.js source.
3. Import that repository into Vercel, or connect the clean branch to the existing Vercel project. Use Framework Preset: Other; Root Directory: ./; Build Command: empty; Install Command: empty; Output Directory: public. The vercel.json provides these settings. If editing the dashboard settings manually, enable the overrides.
4. Deploy.
5. Visit your deployed URL followed by /version.json. It should report version 3.0.3. Then open the homepage and upload a text-containing PDF.

This package is the built site, not editable source. Use the separate source ZIP for development. The actual deployment to your Vercel account is still to be performed.

Text-based PDFs are supported; scanned/image-only PDFs need OCR, which is not included. Password-protected PDFs need to be unlocked first. Speech voices and audio behavior depend on the browser and operating system.
