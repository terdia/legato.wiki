The Legato framework provides support for email sending using SMTP (Gmail, Mailgun, etc,) and Mailgun API. The Legato Mail class is built on top of Swiftmailer library.

### SMTP Setup

To send mail using SMTP first update your `.env` file as follows: 

**Driver**

set `MAIL_DRIVER=smtp`

**Credentials**

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_smtp_username
SMTP_PASSWORD=your_smtp_password

```

### Mailgun Setup

To send mail using Mailgun API first update your `.env` file as follows: 

**Driver**

set `MAIL_DRIVER=mailgun`

**Credentials**

```
MAILGUN_DOMAIN=your_mailgun_domain
MAILGUN_SECRET=your_mailgun_api_key

```

### Sending Mail
