# Cambridge National IT J836 Website

This is a simple static website for the OCR Cambridge National in IT J836 course.

It is designed for GitHub Pages and uses only HTML and CSS. There is no JavaScript dependency, so the pages should work reliably when uploaded to GitHub.

## File structure

```text
j836-site/
├── index.html
├── r050.html
├── r060.html
├── r070.html
├── r060-sam-westwood.html
├── r070-sam.html
├── schemes.html
└── assets/
    ├── styles.css
    └── j836-course-hero.png
```

## How to edit text on a page

Open the relevant `.html` file and edit the text inside the `<main class="main-content">` section.

For example:

```html
<section class="content-panel">
  <h1>R050: IT in the Digital World</h1>
  <p>This is the examined theory unit.</p>
</section>
```

Change the heading or paragraph text, then commit the file back to GitHub.

## How to add a new page

1. Copy an existing page, such as `r070.html`.
2. Rename the copy, for example `resources.html`.
3. Change the `<title>` in the `<head>`.
4. Change the page content inside `<main class="main-content">`.
5. Add the page to the left navigation on every HTML file:

```html
<a class="nav-button" href="resources.html">Resources</a>
```

Place it inside:

```html
<aside class="side-nav" aria-label="Main navigation">
```

## How to add a new image

1. Put the image file inside the `assets` folder.
2. Use a simple filename with no spaces, for example:

```text
assets/r060-spreadsheet-example.png
```

3. Add it to a page with:

```html
<img class="hero-image" src="assets/r060-spreadsheet-example.png" alt="Spreadsheet example">
```

For accessibility, always update the `alt` text so screen readers know what the image shows.

## How to replace the homepage image

1. Add the new image to the `assets` folder.
2. Open `index.html`.
3. Find this line:

```html
<img class="hero-image" src="assets/j836-course-hero.png" alt="Students learning IT in a classroom">
```

4. Replace the filename:

```html
<img class="hero-image" src="assets/new-homepage-image.png" alt="Students learning IT in a classroom">
```

## How to add a link card

Copy this pattern:

```html
<a class="content-link" href="https://example.com">
  Link title
  <small>Short description goes here.</small>
</a>
```

Place it inside a `<div class="link-list">`.

## How to add a task card

Copy this pattern:

```html
<div class="task-card">
  <strong>Task title</strong>
  Task explanation goes here.
</div>
```

Place it inside a `<div class="task-list">`.

## How to add video links

Create a folder called `videos`, add your video file, then link to it:

```html
<a class="action-link" href="videos/r060-task-1.mp4">Watch Task 1 video</a>
```

You can also link to a Stream, YouTube or OneDrive video:

```html
<a class="action-link" href="https://example.com/video-link">Watch Task 1 video</a>
```

## How to change colours

Open `assets/styles.css` and edit the colour variables at the top:

```css
:root{
  --green:#006b4f;
  --cream:#f5f1cf;
  --panel:#fffdf0;
}
```

Changing these values updates the whole site.

## GitHub Pages quick setup

1. Upload all files to a GitHub repository.
2. Go to **Settings**.
3. Go to **Pages**.
4. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Save.
6. GitHub will provide a live website URL after it builds.

## Common fixes

### Image not showing

Check:
- The image is inside the `assets` folder.
- The filename in the HTML matches exactly.
- Capital letters and file extensions match, for example `.png` is not the same as `.PNG`.

### CSS not loading

Check every page has this line in the `<head>`:

```html
<link rel="stylesheet" href="assets/styles.css">
```

### New page not linked

Add the new page link to the `<aside class="side-nav">` section in every HTML file.
