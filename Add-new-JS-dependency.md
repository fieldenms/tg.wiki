1. Add js dependency to `package.json`. For that please check npm site for version and package name.
2. Create `*-lib.js` file in `src/main/resources/lib` directory that exports assets from external js library. See example below

```javascript
export { getDocument } from "pdfjs-dist/legacy/build/pdf.mjs";
```