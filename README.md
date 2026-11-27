# Siddhesh Malik – Portfolio

A static portfolio site. It has no build step and no server, and the only dependency is Google Fonts.

## Run locally
Open `index.html` in any browser.

## Structure
```
index.html                         page, styles (in <style>) and script (in <script>)
assets/photo.jpg                   profile photo
assets/Siddhesh_malik_resume.pdf   résumé linked from the Download buttons
```

## Common edits
- **Email address:** change `const EMAIL = ...` in the `<script>` and the `mailto:` link in the Contact section.
- **Colours:** edit the CSS variables in `:root` (light) and `[data-theme="dark"]` at the top of `<style>`.
- **Typed titles:** edit the `roles` array in the `<script>`.
- **Skills:** edit the `skills` array in the `<script>`.
- **Counters:** edit the `data-count` attributes in the `.stats` block.

## Contact form
On submit it checks the fields, then opens the visitor's email app with a pre-filled
message (`mailto:`). No backend is needed.

## Hosting (optional)
Upload the folder as it is to GitHub Pages, Netlify or Vercel.
