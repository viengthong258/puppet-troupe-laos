
National Puppet Troupe - Static Website (bilingual) - bundle
---------------------------------------------------------

What's included:
- index.html
- css/style.css
- js/app.js
- images/
  - puppet1.svg, puppet2.svg, puppet3.svg
  - images.json  (controls which images appear in the gallery)

How to edit the gallery:
1. Open images/images.json and add or remove entries. Each entry is an object:
   { "src": "filename.ext", "caption": "Your caption here" }

2. Place the corresponding image files inside the images/ folder.
   - Prefer web-friendly formats (jpg, png, svg). Filenames are case-sensitive on some servers.

3. Captions can be edited directly in the browser:
   - Open the site, go to Gallery and click "Edit Mode".
   - Edit the caption text inline. Then click "Download images.json" to save a new JSON file with the updated captions.
   - Replace the images/images.json in the site folder with the downloaded file to persist changes on the server.

Multi-language:
- The site supports English (default) and Lao. Click the top-right language button to toggle.
- To update translations, edit js/app.js 'translations' object.

To deploy:
- Unzip puppet-troupe-laos.zip and upload the folder contents to your web host or static site host (GitHub Pages, Netlify, Vercel).
- Ensure paths stay intact: index.html references css/, js/, images/.
