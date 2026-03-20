# html-email-designer

Create production-grade HTML emails that render correctly across all email clients — Outlook, Gmail, Apple Mail, Yahoo Mail, and more.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

Email HTML is not web HTML. Outlook uses Microsoft Word's rendering engine. Gmail strips `<style>` blocks in many contexts. Yahoo ignores flexbox. This skill encodes the full set of client-specific hacks, CSS compatibility rules, and structural patterns required to produce emails that render correctly everywhere — without you having to rediscover each quirk manually.

The skill generates table-based HTML by default (the only layout approach that works across 100% of clients), and switches to React Email or MJML output only when explicitly requested. It covers 9 template types, 3-tier dark mode adaptation, fluid-hybrid responsive design, CAN-SPAM-compliant footers, accessible markup, and ready-to-use integration code for Resend, SendGrid, Postmark, and AWS SES.

## When to Use This

- You need to build a welcome email, password reset, invoice/receipt, newsletter, product announcement, abandoned cart, event invitation, weekly digest, or onboarding sequence.
- You're integrating with Resend, SendGrid, Postmark, or AWS SES and need working send code with `List-Unsubscribe` headers.
- You want emails that render correctly in Outlook 2019/365 (which uses the Word rendering engine and ignores `max-width`, `border-radius`, and `background-image`).
- You need dark mode support across Apple Mail, Outlook.com, and Gmail's auto-inversion behavior.
- You need responsive email layout without relying on `@media` queries (required because Gmail strips `<style>` in IMAP contexts).
- You want accessibility-compliant email: `role="presentation"` on layout tables, semantic heading hierarchy, descriptive alt text, and 44×44px minimum touch targets.

## Key Features

- **Table-based layout skeleton** — complete boilerplate with Outlook VML namespaces, DPI fix, Apple Mail reformatting prevention, and iOS auto-link suppression
- **9 named template types** — welcome, password reset, invoice/receipt, newsletter, product announcement, abandoned cart, event invitation, weekly digest, onboarding sequence
- **Outlook VML patterns** — rounded buttons and background images via VML (the only way to achieve these in Outlook 2007–2021 desktop)
- **Fluid-hybrid responsive design** — two-column layouts that stack on mobile without `@media` queries, enhanced with `@media` for clients that support it
- **3-tier dark mode** — `prefers-color-scheme` media query for Apple Mail/iOS, `[data-ogsc]` selectors for Outlook.com, and defensive off-black/off-white color choices for Gmail's auto-inversion
- **CAN-SPAM / GDPR compliant footer** — physical address, unsubscribe link, and `List-Unsubscribe-Post` one-click header at the sending layer
- **ESP integration patterns** — Resend, SendGrid, Postmark, AWS SES v2, and Python SMTP with attachments, batch send, and webhook handling
- **11-point pre-send checklist** — rendering, dark mode, images-off, responsive, links, preheader, spam score, HTML validation, load size, accessibility, plain-text version

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/html-email-designer ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/html-email-designer ~/.claude/skills/html-email-designer
```

### For other agents
```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/html-email-designer .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/html-email-designer .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/html-email-designer .gemini/skills/
```

## Usage Examples

```
Build a welcome email for a SaaS app. The user's first name is available as {{FIRST_NAME}}
and the dashboard URL as {{DASHBOARD_URL}}. Use our brand color #6366f1 for the CTA button.
```

```
Generate a password reset email. The reset link expires in 30 minutes. Include a plain-text
fallback URL below the button and a note that the user can ignore it if they didn't request it.
```

```
Create an invoice/receipt email for Order #{{ORDER_ID}} with a line-item table (item, qty,
unit price, total), tax row, and a "Download PDF" link. Must render correctly in Outlook.
```

```
Write the Resend integration code to send the compiled HTML with proper List-Unsubscribe
headers and a plain-text fallback. Include webhook handling for bounces and complaints.
```

```
Build a two-column product announcement email with a hero image, three feature bullets using
48×48px PNG icons (no icon fonts), and a single CTA. Make it responsive so columns stack on mobile.
```

## Skill Structure

```
html-email-designer/
├── SKILL.md                     (451 lines — core instructions: layout skeleton, template types,
│                                 inline CSS rules, Outlook/Gmail/Apple Mail hacks, dark mode,
│                                 fluid-hybrid responsive, accessibility, preheader, CAN-SPAM footer,
│                                 image handling, 11-point testing checklist, ESP integration overview)
└── references/
    ├── client-compat.md         (143 lines — CSS property support matrix across 7 clients,
    │                             MSO-specific properties, Gmail class name rules, image handling
    │                             per client, dark mode behavior and defensive strategies)
    ├── integration-patterns.md  (439 lines — complete ESP send code for Resend, SendGrid, Postmark,
    │                             AWS SES v2, and Python SMTP; batch sending, attachments, dynamic
    │                             templates, bulk send, webhook event handling)
    └── templates.html           (373 lines — full production-ready HTML blocks for welcome,
                                  password reset, invoice/receipt, abandoned cart, and event
                                  invitation templates; Outlook VML button patterns included)
```

Total: 1,406 lines across 4 files.

## Part of Forge Skills

This skill is part of the [Forge Skills](../README.md) collection — 23 production-grade agent skills for modern development.

## License

MIT
