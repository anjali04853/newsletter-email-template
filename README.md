# Newsletter Email Template

A responsive HTML email newsletter template built with inline CSS and a table-based layout, designed to render consistently across common email clients.

## Contents

| Path | Description |
| --- | --- |
| `html/newsletter.html` | The email template (header, hero, CTA button, two-column articles, event highlight, footer) |
| `css/styles.css` | Reference stylesheet: design tokens and the responsive rules mirrored in the HTML |
| `responsive_test_audit.xlsx` | Responsive test audit sheet (screen widths, mail clients, code-quality checks) |

## Features

- **Inline CSS** on all core elements for maximum email-client compatibility
- **Table-based layout** with `role="presentation"`, 600px max width, fluid on small screens
- **Responsive**: columns stack and gutters tighten below 620px via media queries
- **Outlook support**: MSO conditional comments, ghost tables and a VML bulletproof button
- **Semantic and accessible**: logical heading order (`h1`/`h2`/`h3`), `lang` attribute, alt text on every image
- **Preheader text** for inbox preview

## Usage

1. Open `html/newsletter.html` and replace the placeholder text, images, colors and links with your content.
2. Send a test to your own inboxes (Gmail, Outlook, Apple Mail, Yahoo) or use a testing tool such as Litmus or Email on Acid.
3. Record the results in `responsive_test_audit.xlsx`.

## Status

- This is a **generic template**. It has not yet been matched to the original design drafts.
- The audit sheet is **code-review based**. Live testing in real mail clients is still pending and marked as such in the sheet.

## Customization

Design tokens (colors, widths, gutters) are listed in `css/styles.css`. Because email clients need inline styles, apply any change to the style attributes in the HTML, and keep the media queries in the `<style>` block in sync.
