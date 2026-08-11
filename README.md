# Tilda Certificate Assets

Static assets for generating personalized certificates on Tilda Members pages.

## Files

- `certificate.svg` - the 3300 × 2550 certificate template dated 2 October 2026.
- `js/jspdf.umd.min.js` - jsPDF browser bundle.
- `js/svg2pdf.umd.min.js` - SVG-to-PDF browser bundle.

## GitHub Pages URLs

After enabling GitHub Pages for the `main` branch and repository root:

```text
https://diasmazhenov.github.io/tilda-certificate-assets/certificate.svg
https://diasmazhenov.github.io/tilda-certificate-assets/js/jspdf.umd.min.js
https://diasmazhenov.github.io/tilda-certificate-assets/js/svg2pdf.umd.min.js
```

Load the libraries in this order:

```html
<script src="https://diasmazhenov.github.io/tilda-certificate-assets/js/jspdf.umd.min.js"></script>
<script src="https://diasmazhenov.github.io/tilda-certificate-assets/js/svg2pdf.umd.min.js"></script>
```

PDF generation happens in the visitor's browser. No backend or database is required.

## Licenses

See `LICENSES.md` for the upstream project links and license notices.
