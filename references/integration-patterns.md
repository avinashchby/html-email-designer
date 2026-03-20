# ESP Integration Patterns

Complete integration examples for each supported Email Service Provider.

## Resend

### Setup
```bash
npm install resend
```

### Send with Attachments and Tags
```typescript
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.emails.send({
  from: "Acme <notifications@acme.com>",
  to: ["user@example.com"],
  cc: ["manager@example.com"],
  bcc: ["analytics@acme.com"],
  replyTo: "support@acme.com",
  subject: "Your invoice #1234",
  html: compiledHtml,
  text: plainTextVersion,
  tags: [
    { name: "category", value: "invoice" },
    { name: "user_id", value: "usr_abc123" },
  ],
  headers: {
    "List-Unsubscribe": `<mailto:unsub@acme.com?subject=unsubscribe>, <https://acme.com/unsubscribe?token=xyz>`,
    "List-Unsubscribe-Post": "List-Unsubscribe=One-Click",
    "X-Entity-Ref-ID": `invoice-1234-${Date.now()}`,
  },
  attachments: [
    {
      filename: "invoice-1234.pdf",
      content: pdfBuffer, // Buffer or base64 string
    },
  ],
});

if (error) {
  console.error("Resend error:", error.message);
  throw new Error(`Email send failed: ${error.message}`);
}

console.log("Message ID:", data.id);
```

### Resend with React Email (compile at send time)
```typescript
import { Resend } from "resend";
import { render } from "@react-email/render";
import WelcomeEmail from "./emails/welcome";

const resend = new Resend(process.env.RESEND_API_KEY);

const html = await render(WelcomeEmail({ name: "Alice", actionUrl: "https://acme.com/start" }));
const text = await render(WelcomeEmail({ name: "Alice", actionUrl: "https://acme.com/start" }), { plainText: true });

await resend.emails.send({
  from: "Acme <hi@acme.com>",
  to: ["alice@example.com"],
  subject: "Welcome to Acme",
  html,
  text,
});
```

### Resend Batch Sending
```typescript
const { data, error } = await resend.batch.send([
  {
    from: "Acme <notifications@acme.com>",
    to: ["user1@example.com"],
    subject: "Welcome",
    html: welcomeHtml1,
  },
  {
    from: "Acme <notifications@acme.com>",
    to: ["user2@example.com"],
    subject: "Welcome",
    html: welcomeHtml2,
  },
]);
```

## SendGrid

### Setup
```bash
npm install @sendgrid/mail
```

### Send with Dynamic Template
```typescript
import sgMail from "@sendgrid/mail";
sgMail.setApiKey(process.env.SENDGRID_API_KEY);

// Option A: Raw HTML
await sgMail.send({
  to: "user@example.com",
  from: { email: "notifications@acme.com", name: "Acme" },
  replyTo: { email: "support@acme.com", name: "Acme Support" },
  subject: "Your weekly digest",
  html: compiledHtml,
  text: plainTextVersion,
  categories: ["digest", "weekly"],
  customArgs: { user_id: "usr_abc123" },
  trackingSettings: {
    clickTracking: { enable: true, enableText: false },
    openTracking: { enable: true },
    subscriptionTracking: { enable: false }, // Handle unsubscribe yourself
  },
  headers: {
    "List-Unsubscribe": `<https://acme.com/unsubscribe?token=xyz>`,
    "List-Unsubscribe-Post": "List-Unsubscribe=One-Click",
  },
  asm: {
    groupId: 12345, // Unsubscribe group ID
  },
});

// Option B: SendGrid Dynamic Template (managed in their UI)
await sgMail.send({
  to: "user@example.com",
  from: { email: "notifications@acme.com", name: "Acme" },
  templateId: "d-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  dynamicTemplateData: {
    first_name: "Alice",
    order_id: "1234",
    items: [
      { name: "Widget", qty: 2, price: "$9.99" },
    ],
  },
});
```

### SendGrid Bulk (Personalizations)
```typescript
await sgMail.send({
  personalizations: [
    {
      to: [{ email: "user1@example.com" }],
      dynamicTemplateData: { first_name: "Alice" },
    },
    {
      to: [{ email: "user2@example.com" }],
      dynamicTemplateData: { first_name: "Bob" },
    },
  ],
  from: { email: "notifications@acme.com", name: "Acme" },
  templateId: "d-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
});
```

## Postmark

### Setup
```bash
npm install postmark
```

### Send with Message Streams
```typescript
import { ServerClient } from "postmark";

const client = new ServerClient(process.env.POSTMARK_SERVER_TOKEN);

// Transactional email (default stream)
const result = await client.sendEmail({
  From: "Acme <notifications@acme.com>",
  To: "user@example.com",
  Cc: "manager@example.com",
  ReplyTo: "support@acme.com",
  Subject: "Password reset request",
  HtmlBody: compiledHtml,
  TextBody: plainTextVersion,
  Tag: "password-reset",
  MessageStream: "outbound", // transactional
  TrackOpens: true,
  TrackLinks: "HtmlAndText",
  Metadata: { user_id: "usr_abc123" },
  Headers: [
    { Name: "List-Unsubscribe", Value: "<https://acme.com/unsubscribe?token=xyz>" },
    { Name: "List-Unsubscribe-Post", Value: "List-Unsubscribe=One-Click" },
  ],
});

console.log("Message ID:", result.MessageID);

// Broadcast email (marketing stream — requires separate stream in Postmark)
await client.sendEmail({
  From: "Acme <newsletter@acme.com>",
  To: "user@example.com",
  Subject: "This week at Acme",
  HtmlBody: newsletterHtml,
  TextBody: newsletterText,
  MessageStream: "broadcast",
  Tag: "weekly-newsletter",
});
```

### Postmark with Templates (managed in their UI)
```typescript
await client.sendEmailWithTemplate({
  From: "Acme <notifications@acme.com>",
  To: "user@example.com",
  TemplateAlias: "welcome",
  TemplateModel: {
    product_url: "https://acme.com",
    product_name: "Acme",
    name: "Alice",
    action_url: "https://acme.com/start",
    support_url: "https://acme.com/support",
    company_name: "Acme Inc",
    company_address: "123 Main St, Springfield, IL 62701",
  },
  MessageStream: "outbound",
});
```

### Postmark Batch
```typescript
await client.sendEmailBatch([
  {
    From: "Acme <notifications@acme.com>",
    To: "user1@example.com",
    Subject: "Welcome",
    HtmlBody: html1,
    TextBody: text1,
    MessageStream: "outbound",
  },
  {
    From: "Acme <notifications@acme.com>",
    To: "user2@example.com",
    Subject: "Welcome",
    HtmlBody: html2,
    TextBody: text2,
    MessageStream: "outbound",
  },
]);
```

## AWS SES v2

### Setup
```bash
npm install @aws-sdk/client-sesv2
```

### Send Raw Email (full control)
```typescript
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2";

const ses = new SESv2Client({ region: process.env.AWS_SES_REGION || "us-east-1" });

// Simple send
await ses.send(new SendEmailCommand({
  FromEmailAddress: "Acme <notifications@acme.com>",
  Destination: {
    ToAddresses: ["user@example.com"],
    CcAddresses: [],
    BccAddresses: [],
  },
  ReplyToAddresses: ["support@acme.com"],
  Content: {
    Simple: {
      Subject: { Data: "Welcome to Acme", Charset: "UTF-8" },
      Body: {
        Html: { Data: compiledHtml, Charset: "UTF-8" },
        Text: { Data: plainTextVersion, Charset: "UTF-8" },
      },
      Headers: [
        { Name: "List-Unsubscribe", Value: "<https://acme.com/unsubscribe?token=xyz>" },
        { Name: "List-Unsubscribe-Post", Value: "List-Unsubscribe=One-Click" },
      ],
    },
  },
  EmailTags: [
    { Name: "email_type", Value: "welcome" },
    { Name: "user_id", Value: "usr_abc123" },
  ],
  ConfigurationSetName: "production-tracking",
}));
```

### SES with Raw MIME (for attachments)
```typescript
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2";
import { createMimeMessage } from "mimetext";

const msg = createMimeMessage();
msg.setSender({ name: "Acme", addr: "notifications@acme.com" });
msg.setRecipient("user@example.com");
msg.setSubject("Your invoice #1234");
msg.setHeader("List-Unsubscribe", "<https://acme.com/unsubscribe?token=xyz>");
msg.addMessage({ contentType: "text/plain", data: plainTextVersion });
msg.addMessage({ contentType: "text/html", data: compiledHtml });
msg.addAttachment({
  filename: "invoice.pdf",
  contentType: "application/pdf",
  data: pdfBase64,
});

await ses.send(new SendEmailCommand({
  Content: {
    Raw: { Data: new TextEncoder().encode(msg.asRaw()) },
  },
  ConfigurationSetName: "production-tracking",
}));
```

### SES Bulk Templated Send
```typescript
import { SESv2Client, SendBulkEmailCommand } from "@aws-sdk/client-sesv2";

await ses.send(new SendBulkEmailCommand({
  FromEmailAddress: "Acme <notifications@acme.com>",
  DefaultContent: {
    Template: {
      TemplateName: "welcome-template",
      TemplateData: JSON.stringify({ company: "Acme" }),
    },
  },
  BulkEmailEntries: [
    {
      Destination: { ToAddresses: ["user1@example.com"] },
      ReplacementEmailContent: {
        ReplacementTemplate: {
          ReplacementTemplateData: JSON.stringify({ first_name: "Alice" }),
        },
      },
    },
    {
      Destination: { ToAddresses: ["user2@example.com"] },
      ReplacementEmailContent: {
        ReplacementTemplate: {
          ReplacementTemplateData: JSON.stringify({ first_name: "Bob" }),
        },
      },
    },
  ],
  ConfigurationSetName: "production-tracking",
}));
```

## Python: Generic SMTP (works with any provider)

```python
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.application import MIMEApplication
from pathlib import Path


def send_email(
    smtp_host: str,
    smtp_port: int,
    username: str,
    password: str,
    from_addr: str,
    from_name: str,
    to_addr: str,
    subject: str,
    html_body: str,
    text_body: str,
    unsubscribe_url: str,
    attachment_path: str | None = None,
) -> None:
    """Send a multipart email with optional attachment."""
    msg = MIMEMultipart("mixed")
    msg["Subject"] = subject
    msg["From"] = f"{from_name} <{from_addr}>"
    msg["To"] = to_addr
    msg["List-Unsubscribe"] = f"<{unsubscribe_url}>"
    msg["List-Unsubscribe-Post"] = "List-Unsubscribe=One-Click"

    # Multipart/alternative for text + HTML
    alt = MIMEMultipart("alternative")
    alt.attach(MIMEText(text_body, "plain", "utf-8"))
    alt.attach(MIMEText(html_body, "html", "utf-8"))
    msg.attach(alt)

    # Optional attachment
    if attachment_path:
        path = Path(attachment_path)
        with open(path, "rb") as f:
            part = MIMEApplication(f.read(), Name=path.name)
            part["Content-Disposition"] = f'attachment; filename="{path.name}"'
            msg.attach(part)

    with smtplib.SMTP_SSL(smtp_host, smtp_port) as server:
        server.login(username, password)
        server.send_message(msg)
```

## Webhook Handling (Delivery Events)

All four ESPs support webhooks for bounce, complaint, delivery, open, and click events. Handle them to maintain list hygiene.

### Critical Events to Handle

| Event | Action |
|-------|--------|
| `bounce` (hard) | Remove address from list immediately. Continued sends damage sender reputation. |
| `complaint` (spam report) | Remove address and add to suppression list. Required by law. |
| `bounce` (soft) | Retry up to 3 times over 72 hours. After that, treat as hard bounce. |
| `unsubscribe` | Honor immediately. Log timestamp for compliance. |

### Webhook Endpoint Pattern
```typescript
// Express.js example
app.post("/webhooks/email", async (req, res) => {
  const events = req.body; // Array of events (format varies by ESP)

  for (const event of events) {
    switch (event.type) {
      case "bounce":
        if (event.bounceType === "Permanent") {
          await markEmailInvalid(event.recipient);
        }
        break;
      case "complaint":
        await suppressEmail(event.recipient);
        await logComplaint(event.recipient, event.timestamp);
        break;
      case "delivery":
        await updateDeliveryStatus(event.messageId, "delivered");
        break;
    }
  }

  res.status(200).send("OK");
});
```
