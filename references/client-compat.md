# Email Client Compatibility Reference

Detailed CSS property support per client. Use this when deciding whether a specific CSS technique is safe.

## CSS Property Support Matrix

### Layout Properties

| Property | Outlook (Win) | Gmail (Web) | Gmail (IMAP) | Apple Mail | iOS Mail | Yahoo | Outlook.com |
|----------|--------------|-------------|--------------|------------|----------|-------|-------------|
| `display: block` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `display: inline-block` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `display: flex` | No | Yes | No | Yes | Yes | Partial | Yes |
| `display: grid` | No | Yes | No | Yes | Yes | No | Yes |
| `float` | No | Yes | No | Yes | Yes | Yes | Yes |
| `position` | No | No | No | Yes | Yes | No | No |
| `max-width` | No | Yes | Yes | Yes | Yes | Yes | Yes |
| `min-width` | No | Yes | No | Yes | Yes | Yes | Yes |
| `overflow` | Partial | Yes | No | Yes | Yes | Yes | Yes |

### Box Model

| Property | Outlook (Win) | Gmail (Web) | Gmail (IMAP) | Apple Mail | iOS Mail | Yahoo | Outlook.com |
|----------|--------------|-------------|--------------|------------|----------|-------|-------------|
| `margin` (on `<td>`) | No | Yes | Yes | Yes | Yes | Yes | Yes |
| `margin` (on block) | Partial | Yes | Yes | Yes | Yes | Yes | Yes |
| `padding` (on `<td>`) | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `border` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `border-radius` | No | Yes | Inline only | Yes | Yes | Yes | Yes |
| `box-shadow` | No | No | No | Yes | Yes | No | Partial |
| `box-sizing` | No | Yes | No | Yes | Yes | Yes | Yes |

### Typography

| Property | Outlook (Win) | Gmail (Web) | Gmail (IMAP) | Apple Mail | iOS Mail | Yahoo | Outlook.com |
|----------|--------------|-------------|--------------|------------|----------|-------|-------------|
| `font-family` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `font-size` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `font-weight` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `line-height` | Partial* | Yes | Yes | Yes | Yes | Yes | Yes |
| `letter-spacing` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `text-align` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `text-decoration` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `text-transform` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `@font-face` | No | No | No | Yes | Yes | No | No |
| `word-break` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

*Outlook: add `mso-line-height-rule:exactly;` for reliable line-height.

### Background

| Property | Outlook (Win) | Gmail (Web) | Gmail (IMAP) | Apple Mail | iOS Mail | Yahoo | Outlook.com |
|----------|--------------|-------------|--------------|------------|----------|-------|-------------|
| `background-color` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| `background-image` | VML only | Yes | No | Yes | Yes | Yes | Yes |
| `background-size` | No | Yes | No | Yes | Yes | Yes | Yes |
| `background-position` | No | Yes | No | Yes | Yes | Yes | Yes |
| `gradient` | No | Yes | No | Yes | Yes | Partial | Yes |

### Media Queries & Selectors

| Feature | Outlook (Win) | Gmail (Web) | Gmail (IMAP) | Apple Mail | iOS Mail | Yahoo | Outlook.com |
|---------|--------------|-------------|--------------|------------|----------|-------|-------------|
| `@media` width | No | Yes | No | Yes | Yes | Yes | Yes |
| `@media prefers-color-scheme` | No | No | No | Yes | Yes | No | Partial* |
| `:hover` | No | Yes | No | Yes | Yes | Yes | Yes |
| `[attribute]` selectors | No | Yes | No | Yes | Yes | Yes | Yes |
| `<style>` block | Partial | Yes | No | Yes | Yes | Yes | Yes |
| `!important` in inline | N/A | Stripped | Stripped | Yes | Yes | Yes | Yes |

*Outlook.com uses `[data-ogsc]` prefix for its own dark mode implementation.

## Outlook-Specific MSO Properties

These properties only apply to Microsoft Office (Outlook desktop for Windows):

```css
/* Force exact line-height instead of Outlook's default spacing */
mso-line-height-rule: exactly;

/* Remove default table cell spacing Outlook adds */
mso-table-lspace: 0pt;
mso-table-rspace: 0pt;

/* Control paragraph spacing */
mso-margin-top-alt: 0;
mso-margin-bottom-alt: 0;

/* Prevent Outlook from adding extra spacing to lists */
mso-list: l0 level1 lfo1;

/* Font fallback for Outlook */
mso-font-alt: "Arial";

/* Force text wrapping */
mso-line-break-override: none;
word-break: break-all;
```

## Gmail Class Name Rules

Gmail rewrites class names by prepending a unique prefix. Follow these rules:
- Class names must not start with a number.
- Class names must not be purely numeric.
- Avoid class names that match common CSS framework names (Gmail may strip them).
- Class names are case-sensitive in Gmail.
- `!important` in `<style>` blocks works in Gmail web. `!important` in inline styles is stripped.

## Image Handling Per Client

| Behavior | Outlook (Win) | Gmail | Apple Mail | Yahoo |
|----------|--------------|-------|------------|-------|
| Blocks images by default | Depends on IT policy | No | No | No |
| Shows alt text when blocked | Yes (plain) | Yes (styled) | Yes (styled) | Yes (styled) |
| Supports SVG | No | No | Yes | No |
| Supports WebP | No | Yes | Yes | No |
| Supports animated GIF | First frame only | Yes | Yes | Yes |
| Retina/HiDPI auto-scaling | Buggy* | Yes | Yes | Yes |

*Fix Outlook DPI scaling with `<o:PixelPerInch>96</o:PixelPerInch>` in the document settings.

Use PNG or JPG for maximum compatibility. Serve retina images at 2x dimensions with explicit width/height attributes constraining to 1x display size.

## Dark Mode Behavior Per Client

| Client | Type | How It Works | Can Override? |
|--------|------|-------------|---------------|
| Apple Mail (macOS) | Full | Respects `prefers-color-scheme` | Yes, via media query |
| iOS Mail | Full | Respects `prefers-color-scheme` | Yes, via media query |
| Outlook (macOS) | Full | Respects `prefers-color-scheme` | Yes, via media query |
| Outlook.com | Partial | Applies own transforms, uses `[data-ogsc]` | Partial, via `[data-ogsc]` selectors |
| Gmail (Android) | Partial | Auto-inverts light backgrounds, adjusts text | No direct control |
| Gmail (iOS) | Partial | Similar to Android | No direct control |
| Gmail (Web) | None | No dark mode transformation | N/A |
| Outlook (Windows) | None | No dark mode in email rendering | N/A |
| Yahoo Mail | None | No dark mode transformation | N/A |

### Defensive Dark Mode Strategies

1. Use off-black (#1a1a2e) and off-white (#f4f4f7) instead of pure #000/#fff. Auto-inversion algorithms produce better results.
2. Set explicit `background-color` on every text-containing `<td>`. Transparent backgrounds cause unreadable text when inverted.
3. Provide logo variants: one for light bg, one for dark bg. Use `prefers-color-scheme` to swap in clients that support it.
4. Test contrast ratios for BOTH light and dark mode versions.
