---
name: html-email-designer
description: >
  Create production-grade HTML emails that render correctly across all email clients
  including Outlook, Gmail, Apple Mail, and Yahoo Mail. Handles table-based layouts,
  inline CSS, responsive fluid-hybrid design, dark mode adaptation, client-specific
  hacks, accessibility, CAN-SPAM compliance, preheader text, and image fallbacks.
  Supports template types: welcome, password reset, invoice/receipt, newsletter,
  product announcement, abandoned cart, event invitation, weekly digest, onboarding
  sequence. Integrates with Resend, SendGrid, Postmark, and AWS SES. Can also
  generate React Email or MJML source when requested.
---

# HTML Email Designer

## Core Principle

Email HTML is not web HTML. Email clients use inconsistent, outdated rendering engines. Outlook uses Microsoft Word's HTML renderer. Gmail strips `<style>` blocks in many contexts. Every decision below exists because of a specific client compatibility requirement.

## Architecture Decision: Layout Approach

Use **table-based layout** as the default. It is the only approach that works everywhere without a build step.

Use **React Email** or **MJML** only when the user explicitly requests it or the project already uses one of these tools. Both compile down to table-based HTML anyway -- they just provide a better authoring experience.

### Table-Based Layout (Default)

Build every email with this skeleton:

```html
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="x-apple-disable-message-reformatting">
  <meta name="format-detection" content="telephone=no,address=no,email=no,date=no,url=no">
  <title>{{EMAIL_TITLE}}</title>
  <!--[if mso]>
  <noscript>
    <xml>
      <o:OfficeDocumentSettings>
        <o:AllowPNG/>
        <o:PixelPerInch>96</o:PixelPerInch>
      </o:OfficeDocumentSettings>
    </xml>
  </noscript>
  <![endif]-->
  <style>
    /* Reset styles -- these survive in clients that support <style> blocks */
    body, table, td, a { -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; }
    table, td { mso-table-lspace: 0pt; mso-table-rspace: 0pt; }
    img { -ms-interpolation-mode: bicubic; border: 0; height: auto; line-height: 100%; outline: none; text-decoration: none; }
    body { margin: 0; padding: 0; width: 100% !important; height: 100% !important; }

    /* Dark mode overrides */
    @media (prefers-color-scheme: dark) {
      .dark-bg { background-color: #1a1a2e !important; }
      .dark-text { color: #e0e0e0 !important; }
      .dark-text-secondary { color: #b0b0b0 !important; }
    }
    [data-ogsc] .dark-bg { background-color: #1a1a2e !important; }
    [data-ogsc] .dark-text { color: #e0e0e0 !important; }

    /* Responsive */
    @media only screen and (max-width: 600px) {
      .stack-column { display: block !important; width: 100% !important; max-width: 100% !important; }
      .fluid-img { width: 100% !important; max-width: 100% !important; height: auto !important; }
      .mobile-padding { padding-left: 16px !important; padding-right: 16px !important; }
      .mobile-center { text-align: center !important; }
      .mobile-hide { display: none !important; }
    }
  </style>
</head>
<body style="margin:0; padding:0; background-color:#f4f4f7; width:100%;">
  <!-- Preheader text (hidden, shows in inbox preview) -->
  <div style="display:none; font-size:1px; color:#f4f4f7; line-height:1px; max-height:0; max-width:0; opacity:0; overflow:hidden;">
    {{PREHEADER_TEXT}}
    &#847; &#847; &#847; &#847; &#847; &#847; &#847; &#847; &#847;
  </div>

  <!-- Full-width wrapper -->
  <table role="presentation" cellspacing="0" cellpadding="0" border="0" width="100%" style="background-color:#f4f4f7;">
    <tr>
      <td align="center" valign="top">
        <!--[if mso]><table role="presentation" cellspacing="0" cellpadding="0" border="0" width="600" align="center"><tr><td><![endif]-->
        <table role="presentation" cellspacing="0" cellpadding="0" border="0" width="100%" style="max-width:600px; margin:0 auto;">
          <!-- EMAIL CONTENT ROWS GO HERE -->
        </table>
        <!--[if mso]></td></tr></table><![endif]-->
      </td>
    </tr>
  </table>
</body>
</html>
```

Why each piece matters:
- `xmlns:v` and `xmlns:o`: Required for VML (Vector Markup Language) rendering in Outlook.
- `x-apple-disable-message-reformatting`: Prevents Apple Mail from auto-resizing text.
- `format-detection` meta: Stops iOS from auto-linking dates, phone numbers, addresses.
- The `<!--[if mso]>` wrapper: Forces Outlook to respect a fixed 600px width since it ignores `max-width`.
- `role="presentation"` on every table: Screen readers ignore layout tables, reading only content.
- `&#847;` entities in preheader: Zero-width whitespace that pushes body content out of the inbox preview line.

### React Email (When Requested)

```tsx
import { Html, Head, Body, Container, Section, Row, Column, Text, Button, Img, Hr, Preview } from "@react-email/components";

export default function WelcomeEmail({ name, actionUrl }: { name: string; actionUrl: string }) {
  return (
    <Html lang="en">
      <Head />
      <Preview>Welcome to the platform, {name}</Preview>
      <Body style={{ backgroundColor: "#f4f4f7", fontFamily: "Arial, sans-serif" }}>
        <Container style={{ maxWidth: "600px", margin: "0 auto", backgroundColor: "#ffffff" }}>
          <Section style={{ padding: "32px 24px" }}>
            <Text style={{ fontSize: "24px", fontWeight: "bold", color: "#1a1a2e" }}>
              Welcome, {name}
            </Text>
            <Button href={actionUrl} style={{ backgroundColor: "#3b82f6", color: "#ffffff", padding: "12px 24px", borderRadius: "6px", textDecoration: "none", display: "inline-block" }}>
              Get Started
            </Button>
          </Section>
        </Container>
      </Body>
    </Html>
  );
}
```

### MJML (When Requested)

```xml
<mjml>
  <mj-head>
    <mj-preview>Welcome to the platform</mj-preview>
    <mj-attributes>
      <mj-all font-family="Arial, sans-serif" />
      <mj-text font-size="16px" color="#1a1a2e" line-height="1.5" />
    </mj-attributes>
  </mj-head>
  <mj-body background-color="#f4f4f7">
    <mj-section background-color="#ffffff" padding="32px 24px">
      <mj-column>
        <mj-text font-size="24px" font-weight="bold">Welcome, {{name}}</mj-text>
        <mj-button href="{{actionUrl}}" background-color="#3b82f6" border-radius="6px">Get Started</mj-button>
      </mj-column>
    </mj-section>
  </mj-body>
</mjml>
```

## Template Types

When the user requests an email, identify which type it is and apply these structural requirements. Full template examples are in `references/templates.html`.

### Welcome Email
- Logo header, warm greeting with user's name, single primary CTA ("Get Started" / "Verify Email"), optional quick-start steps (3 max), social links footer.
- Keep under 500 words. New users are impatient.

### Password Reset
- Minimal design. No marketing content. Logo, explanation that the link expires (state duration), prominent CTA button with the reset URL, plain-text fallback URL below the button, note that they can ignore if they didn't request it.
- Always include: "This link expires in {{EXPIRY}} minutes."

### Invoice / Receipt
- Company logo + "Receipt" or "Invoice #{{ID}}", line-item table with columns: Item, Qty, Unit Price, Total. Summary row with subtotal, tax, total. Payment method last-4 digits. "Download PDF" link. Support contact.
- Use `border-collapse: collapse` on the line-item table. Outlook needs explicit `border` on each `<td>`.

### Newsletter
- Header with logo + edition/date, table of contents (anchor links within the email), 3-5 content sections each with heading + 2-3 sentence summary + "Read More" link, footer with preference center link.
- Use `<a name="section-n">` anchors since `id` attributes are stripped by some clients.

### Product Announcement
- Hero image (max 600px wide), headline, 3 feature bullets with icons (use small inline images, not icon fonts), single CTA, optional "Learn More" secondary link.
- Feature icons: use 48x48px PNGs. Icon fonts (Font Awesome, etc.) do not work in email.

### Abandoned Cart
- Reminder tone (not pushy), product image + name + price for each item (max 3 items displayed), "Complete Your Purchase" CTA, optional discount code, "Need help?" support link.
- Show urgency without pressure: "Your cart is waiting" not "Buy now or lose it."

### Event Invitation
- Event name as headline, date/time with timezone (always include timezone), location or virtual meeting link, "Add to Calendar" links (generate .ics link or Google Calendar URL), speaker/host info if applicable, RSVP CTA.

### Weekly Digest
- Summary stats at top (e.g., "12 new items this week"), categorized content sections, each item: title + one-line summary + link, "View All" link per category.
- Cap at 10 items total. Link to full content on the web for the rest.

### Onboarding Sequence
- Design as a numbered series ("Step 2 of 5"), single focus per email, progress indicator (use a simple table-based bar or text like "Step 2 of 5"), one CTA per email, link to skip/unsubscribe from the sequence.

## Inline CSS Rules

Inline every style that affects rendering. The `<style>` block is a progressive enhancement only -- Gmail on Android, some older Yahoo, and many webmail clients strip it entirely.

Safe inline properties (work everywhere):
`background-color`, `border`, `color`, `font-family`, `font-size`, `font-weight`, `line-height`, `margin`, `padding`, `text-align`, `text-decoration`, `width`, `height`, `vertical-align`, `display`

Avoid in inline styles:
- `flex`, `grid`: No Outlook support.
- `border-radius`: Ignored by Outlook on `<td>`. Use VML for rounded buttons in Outlook.
- `max-width`: Ignored by Outlook. Use the conditional `<!--[if mso]>` fixed-width table wrapper.
- `margin` on block elements in Outlook: Use `padding` on the parent `<td>` instead.
- `background-image` on `<td>`: Use VML for Outlook background images.

Font stack: Always end with a web-safe fallback. `font-family: 'Inter', Arial, sans-serif;` is safe. Never rely on a web font alone.

## Client-Specific Hacks

### Outlook (Windows — Word Rendering Engine)

Outlook 2007-2021 and Outlook 365 desktop use Microsoft Word to render HTML. This breaks most modern CSS.

**Rounded buttons via VML** (the only way to get rounded corners in Outlook):
```html
<table role="presentation" cellspacing="0" cellpadding="0" border="0">
  <tr>
    <td style="border-radius:6px; background-color:#3b82f6;" align="center">
      <!--[if mso]>
      <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word" href="{{URL}}" style="height:44px; v-text-anchor:middle; width:200px;" arcsize="14%" strokecolor="#3b82f6" fillcolor="#3b82f6">
        <w:anchorlock/>
        <center style="color:#ffffff; font-family:Arial,sans-serif; font-size:16px; font-weight:bold;">CTA Text</center>
      </v:roundrect>
      <![endif]-->
      <!--[if !mso]><!-->
      <a href="{{URL}}" style="display:inline-block; background-color:#3b82f6; color:#ffffff; font-family:Arial,sans-serif; font-size:16px; font-weight:bold; text-align:center; text-decoration:none; padding:12px 24px; border-radius:6px;">CTA Text</a>
      <!--<![endif]-->
    </td>
  </tr>
</table>
```

**Background images via VML**:
```html
<!--[if mso]>
<v:rect xmlns:v="urn:schemas-microsoft-com:vml" fill="true" stroke="false" style="width:600px; height:300px;">
  <v:fill type="frame" src="https://example.com/bg.jpg" />
  <v:textbox style="mso-fit-shape-to-text:true" inset="0,0,0,0">
<![endif]-->
<div style="background-image:url('https://example.com/bg.jpg'); background-size:cover; max-width:600px;">
  <!-- Content here -->
</div>
<!--[if mso]></v:textbox></v:rect><![endif]-->
```

**Line-height fix**: Add `mso-line-height-rule:exactly;` to any element where you set `line-height`.

**DPI scaling fix**: The `<o:PixelPerInch>96</o:PixelPerInch>` in the head prevents Outlook from scaling images on high-DPI displays.

### Gmail

- Strips `<style>` blocks in IMAP/POP contexts (third-party apps) and some embedded views. Always inline critical styles.
- Does not support `@import` or `<link>` stylesheets.
- Class names must not start with a number or contain only numbers.
- `!important` is stripped from inline styles in Gmail.
- Gmail does support `<style>` in its native web client and mobile apps, so responsive `@media` queries work there.

### Apple Mail / iOS Mail

- Best rendering engine. Supports most CSS including `@media` queries, `border-radius`, `background-image`.
- Auto-links dates, addresses, phone numbers. Use `format-detection` meta to disable, or style the generated links: `a[x-apple-data-detectors] { color: inherit !important; text-decoration: none !important; }`.
- Supports dark mode via `@media (prefers-color-scheme: dark)`.

### Dark Mode Adaptation

Three levels of dark mode support:
1. **Full override** (Apple Mail, Outlook.com): Respects `prefers-color-scheme` media query.
2. **Partial override** (Gmail app): Inverts light backgrounds to dark, adjusts text color. Cannot be controlled directly.
3. **No override** (older Outlook desktop): Ignores dark mode entirely.

Strategy:
- Use the `dark-bg`, `dark-text` classes in the `<style>` block for clients that support `prefers-color-scheme`.
- Add `[data-ogsc]` selectors for Outlook.com dark mode.
- Never use pure black (#000000) text on pure white (#ffffff) background. Use #1a1a2e on #ffffff -- Gmail's auto-inversion produces better results with off-black/off-white.
- Always set explicit `background-color` on every `<td>` that contains text. Transparent backgrounds cause readability issues when clients invert colors.
- Test logos on both light and dark backgrounds. Provide a version with a transparent background and light-colored elements, or add a white padding area around logos.

## Responsive Design: Fluid-Hybrid Approach

The fluid-hybrid method works without `@media` queries (required because Gmail strips `<style>` in some contexts).

Core technique: use `max-width` + `width:100%` on a `<div>` inside the Outlook conditional table:

```html
<!--[if mso]>
<table role="presentation" width="600" cellspacing="0" cellpadding="0" border="0"><tr>
<td width="300" valign="top"><![endif]-->
<div style="display:inline-block; width:100%; max-width:300px; vertical-align:top;" class="stack-column">
  <table role="presentation" cellspacing="0" cellpadding="0" border="0" width="100%">
    <tr>
      <td style="padding:16px;">
        <!-- Column 1 content -->
      </td>
    </tr>
  </table>
</div>
<!--[if mso]></td>
<td width="300" valign="top"><![endif]-->
<div style="display:inline-block; width:100%; max-width:300px; vertical-align:top;" class="stack-column">
  <table role="presentation" cellspacing="0" cellpadding="0" border="0" width="100%">
    <tr>
      <td style="padding:16px;">
        <!-- Column 2 content -->
      </td>
    </tr>
  </table>
</div>
<!--[if mso]></td></tr></table><![endif]-->
```

Why this works: `<div>` elements with `display:inline-block` flow naturally. At wide widths they sit side-by-side (constrained by `max-width`). At narrow widths they stack. No `@media` query required. Outlook ignores the `<div>` and uses the conditional table with explicit widths.

Enhance with `@media` queries in the `<style>` block for clients that support them (Apple Mail, iOS, Gmail native): force `display:block; width:100%` on `.stack-column` below 600px.

## Accessibility

- Use `role="presentation"` on every layout `<table>`. This tells screen readers to ignore the table structure and read content linearly.
- Use semantic elements within table cells: `<h1>`-`<h6>`, `<p>`, `<ul>`, `<ol>` for actual content.
- Maintain heading hierarchy: one `<h1>` per email (the main topic), `<h2>` for sections.
- Every `<img>` must have an `alt` attribute. Decorative images: `alt=""`. Content images: descriptive alt text.
- Minimum contrast ratio: 4.5:1 for body text, 3:1 for large text (18px+ or 14px+ bold). Check at https://webaim.org/resources/contrastchecker/.
- CTA buttons must have descriptive text. "Get Started" not "Click Here." Screen readers read links out of context.
- Set `lang="en"` (or appropriate language) on the `<html>` element for screen reader pronunciation.
- Never use images of text. Use live text styled with inline CSS.
- Minimum touch target: 44x44px for CTA buttons on mobile.

## Preheader Text

The preheader is the preview text shown in the inbox next to or below the subject line. It is the second-most-important text after the subject line.

Rules:
- 40-130 characters. Under 40 wastes space; over 130 gets cut off on mobile.
- Must complement the subject line, not repeat it. Subject: "Your order is confirmed" / Preheader: "Order #1234 ships by Friday. Here's your tracking info."
- Pad with `&#847;` (zero-width non-joiner + space equivalent) entities to prevent email clients from pulling body content into the preview area.
- The preheader `<div>` must be the first element in `<body>`.

## CAN-SPAM Compliant Footer

Every commercial email must include:

```html
<table role="presentation" cellspacing="0" cellpadding="0" border="0" width="100%">
  <tr>
    <td style="padding:32px 24px; text-align:center; font-family:Arial,sans-serif; font-size:12px; line-height:18px; color:#6b7280;" class="dark-text-secondary">
      <p style="margin:0 0 8px 0;">
        {{COMPANY_NAME}} &bull; {{STREET_ADDRESS}}, {{CITY}}, {{STATE}} {{ZIP}}
      </p>
      <p style="margin:0 0 8px 0;">
        You received this email because {{REASON}}.
      </p>
      <p style="margin:0;">
        <a href="{{PREFERENCES_URL}}" style="color:#3b82f6; text-decoration:underline;">Email preferences</a> &bull;
        <a href="{{UNSUBSCRIBE_URL}}" style="color:#3b82f6; text-decoration:underline;">Unsubscribe</a>
      </p>
    </td>
  </tr>
</table>
```

Required by law (CAN-SPAM Act, GDPR, CASL):
- Physical mailing address of the sender.
- Clear unsubscribe mechanism (must work within 10 business days; use one-click `List-Unsubscribe` header too).
- Honest subject line and "From" name.
- Identification as an advertisement if applicable.

Add the `List-Unsubscribe` header at the sending layer (see Integration section), not in the HTML.

## Images

### Hosting
- Host images on a CDN with HTTPS. Most email clients block HTTP images.
- Recommended: Cloudinary, AWS S3+CloudFront, Imgix, or the ESP's built-in image hosting.
- Keep total email size under 102KB of HTML (Gmail clips emails larger than this -- user sees "View entire message" link).
- Compress images: use TinyPNG/Squoosh. Target <200KB per image.
- Use `width` and `height` attributes on every `<img>` to prevent layout shift.

### Image-Blocked Fallbacks
Many corporate email clients block images by default. Design for this:
- Never put essential information only in images.
- Write descriptive `alt` text and style it: `style="font-family:Arial,sans-serif; font-size:14px; color:#1a1a2e;"` on the `<img>` tag.
- Use background colors behind image areas so the layout doesn't collapse when images are off.
- CTA buttons must be HTML (styled `<a>` tag or VML), never image-only buttons.

### Retina Support
Serve images at 2x resolution but constrain with `width`/`height` attributes:
```html
<img src="hero@2x.jpg" width="600" height="300" alt="Product showcase" style="display:block; width:100%; max-width:600px; height:auto;" class="fluid-img">
```

## Testing Checklist

Before sending, verify:

1. **Rendering**: Test in Litmus or Email on Acid across: Outlook 2019/365 (Windows), Outlook (Mac), Gmail (web), Gmail (Android), Gmail (iOS), Apple Mail (macOS), Apple Mail (iOS), Yahoo Mail (web), Outlook.com (web).
2. **Dark mode**: Check Apple Mail dark mode, Gmail dark mode, Outlook.com dark mode. Verify logos, text, and backgrounds are legible.
3. **Images off**: Open email with images disabled. Verify alt text displays, layout holds, CTAs remain functional.
4. **Responsive**: Preview at 320px, 375px, 414px, and 600px+ widths.
5. **Links**: Every link must have the correct `href`. Test UTM parameters.
6. **Preheader**: Confirm preview text shows correctly in Gmail, Apple Mail, and Outlook inbox list.
7. **Spam score**: Run through mail-tester.com. Aim for 9+/10.
8. **HTML validation**: Validate with https://validator.w3.org/. Fix errors (warnings are usually acceptable).
9. **Load time**: Total email weight (HTML + images) under 500KB. HTML alone under 102KB.
10. **Accessibility**: Run through Accessible-email.org or manual screen reader test.
11. **Plain-text version**: Always send a multipart email with a plain-text alternative.

## Integration Patterns

Every ESP integration must include: `html` body, `text` plain-text fallback, `List-Unsubscribe` header, and `List-Unsubscribe-Post` header for one-click unsubscribe. Full examples with attachments, batch sending, and webhook handling are in `references/integration-patterns.md`.

### Minimal Pattern (Resend — all ESPs follow this shape)

```typescript
import { Resend } from "resend";
const resend = new Resend(process.env.RESEND_API_KEY);

await resend.emails.send({
  from: "Acme <notifications@acme.com>",
  to: [recipient],
  subject: "Welcome to Acme",
  html: compiledHtml,
  text: plainTextVersion,
  headers: {
    "List-Unsubscribe": `<mailto:unsub@acme.com?subject=unsubscribe>, <${unsubscribeUrl}>`,
    "List-Unsubscribe-Post": "List-Unsubscribe=One-Click",
  },
});
```

**ESP-specific notes:**
- **SendGrid**: Use `trackingSettings` to control open/click tracking. Use `asm.groupId` for unsubscribe groups.
- **Postmark**: Requires separate `MessageStream` values for transactional (`"outbound"`) vs marketing (`"broadcast"`).
- **AWS SES**: Use `SESv2Client` + `SendEmailCommand`. Set `ConfigurationSetName` for delivery tracking. Use raw MIME for attachments.
- **Python SMTP**: Use `MIMEMultipart("alternative")` with `text/plain` and `text/html` parts. Works with any SMTP provider.

## Quick Reference

| Client | Rendering Engine | `<style>` Support | `@media` Queries | Dark Mode | `border-radius` | `background-image` |
|--------|-----------------|-------------------|------------------|-----------|-----------------|-------------------|
| Outlook 2019+ (Win) | MS Word | Partial | No | No | No | VML only |
| Outlook (Mac) | WebKit | Yes | Yes | Yes | Yes | Yes |
| Outlook.com | Proprietary | Yes | Yes | Yes (partial) | Yes | Yes |
| Gmail (web) | Proprietary | Yes | Yes | Yes (auto) | Yes | Yes |
| Gmail (IMAP) | Stripped | No | No | Varies | Inline only | Inline only |
| Apple Mail | WebKit | Yes | Yes | Yes | Yes | Yes |
| iOS Mail | WebKit | Yes | Yes | Yes | Yes | Yes |
| Yahoo Mail | Proprietary | Yes | Yes | No | Yes | Yes |
| Samsung Mail | Chromium | Yes | Yes | Yes | Yes | Yes |

When in doubt, inline it and use a table. That is the only rendering path that works in 100% of email clients.
