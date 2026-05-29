# Setup Guide: Updating Your Portfolio

This guide explains how to replace the project's placeholder content with your own images and information.

## 1. Updating Images

All images are stored (or should be placed) in the `/assets` directory.

| Element | File Path | ID in `index.html` |
| :--- | :--- | :--- |
| **Main Portrait** | `assets/portrait.png` | `id="portrait-img"` |
| **Project 1 Thumbnail** | `assets/project1.png` | `id="p1-img"` |
| **Project 2 Thumbnail** | `assets/project2.png` | `id="p2-img"` |
| **Testimonial Portrait** | `assets/testimonial.png` | `id="testimonial-img"` |

### How to Replace:
1. Save your own image (e.g., `my-portrait.jpg`) into the `assets/` folder.
2. In `index.html`, find the corresponding `<img>` tag by its ID and update the `src` attribute:
   ```html
   <img id="portrait-img" src="assets/my-portrait.jpg" alt="My Portrait">
   ```

## 2. Updating Colors

The design's primary colors are controlled by CSS variables at the top of `style.css`:

```css
:root {
    --bg-charcoal: #1A1A1A; /* Main Background */
    --accent-yellow: #FFB400; /* Main Accent */
    --card-grey: #2A2A2A; /* Secondary Card Color */
}
```
Simply change these hex codes to adjust the theme.

## 3. Updating Symbols/Icons

We use **Lucide Icons**. To change an icon, find the `<i>` or `<div>` tag with `data-lucide` and change the value.
Example: Change a `code` icon to a `camera` icon:
```diff
-<div class="icon-item" data-lucide="code"></div>
+<div class="icon-item" data-lucide="camera"></div>
```
You can search for icon names on [lucide.dev](https://lucide.dev).
