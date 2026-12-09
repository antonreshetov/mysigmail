<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-white.png">
    <source media="(prefers-color-scheme: light)" srcset=".github/logo-black.png">
    <img src=".github/logo-black.png" width="100" alt="MySigMail Logo" />
  </picture>
</p>

<p align="center">
  <img src=".github/hero.png" width="500" alt="MySigMail - Email Signature Generator" />
</p>

<h1 align="center">MySigMail</h1>
<p align="center">
  <strong>An open-source email signature generator for Gmail, Outlook, Apple Mail, etc.</strong>
  <br>
  Build a sleek, professional-looking signature that enhances your brand.
</p>

<p align="center">
  <img alt="GitHub package.json version" src="https://img.shields.io/github/package-json/v/antonreshetov/mysigmail">
  <img alt="GitHub" src="https://img.shields.io/github/license/antonreshetov/mysigmail">
</p>

<p align="center" >
  <a href="https://www.producthunt.com/posts/mysigmail-2" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/top-post-badge.svg?post_id=142330&theme=dark&period=daily" alt="MySigMail - UI email signature generator on GitHub | Product Hunt Embed" style="width: 200px;" /></a>
</p>

## About
Creating an email signature is not a trivial task, especially for non-technical people.
Most existing solutions are either paid or closed-source.

**MySigMail** makes it easy, free, and open-source.
Let’s make creating professional signatures accessible for everyone!

## Features
- **Customization** – fonts, colors, avatar shapes, social icons, custom fields
- **Templates** – ready-to-use layouts for quick start
- **Add-ons** – disclaimer, call-to-action, and more

## Development

### Prerequisites

The project uses Bun for building and running. Please make sure you have [Bun](https://bun.sh/) installed.

### Quick Start

```bash
git clone https://github.com/antonreshetov/mysigmail
cd mysigmail
bun install
bun run dev
```

### Set env variables
If you want to test image upload functionality, you need to set AWS S3 credentials.

Create a `.env` file in the root directory and add the following variables:

```bash
VITE_AWS_S3_URL=
VITE_AWS_S3_BASKET=
VITE_AWS_S3_ID=
VITE_AWS_S3_KEY=
VITE_AWS_S3_REGION=
```

## SaaS Version
Don’t want to deal with setup and running locally?

Use the **[MySigMail](https://mysigmail.com)** – a production-ready version of app, hosted and packed with extra features.

### Key Features
- **Manage multiple signatures** – create, save, and switch between multiple signatures effortlessly, all stored safely on our servers
- **Shared signatures** – share ready-to-use signatures that your teammates can copy and install
- **Analytics** – track clicks and engagement from your email signature
- **Presets library** – professionally designed signature styles you can apply in one click
- **Image hosting** – reliable CDN hosting for logos, banners, and photos

### Tools
Extend your signatures with powerful marketing and branding tools:

- **Sign Off** – create a handwritten signature and add it as a personal sign-off to your email signature
- **URL Builder** – generate UTM-tagged URLs and seamlessly track your campaigns in Google Analytics
- **Banner Maker** – design and add eye-catching banners to promote events, offers, or announcements directly in your email signature

Check out **[MySigMail](https://mysigmail.com)** and start creating professional email signatures in seconds.

## Contribution Policy

MySigMail is an open-source project but only accepting contributions for bug fixes. To get started, please read [CONTRIBUTING.md](https://github.com/antonreshetov/mysigmail/blob/master/CONTRIBUTING.md) for more details.

## Follow
 - News and updates on [X](https://x.com/mysigmail).
 - [Discussions](https://github.com/antonreshetov/mysigmail/discussions).

## License

This project is dual-licensed:

- **Open Source:** [GNU AGPL-3.0](https://github.com/antonreshetov/mysigmail/blob/master/LICENSE)
- **Commercial:** [MySigMail Commercial Internal License (one-time)](https://mysigmail.com/solutions/self-hosted-email-signature-generator)

## Commercial License

If your organization wants to self-host, customize, or white-label MySigMail internally without the copyleft, network source disclosure (§13), or UI copyright notice obligations of the GNU AGPL-3.0, you can purchase a **[Commercial Internal License (one-time)](https://mysigmail.com/solutions/self-hosted-email-signature-generator)**.

What’s included:

- **Private forks & modifications** — keep forks and connected internal backend / Workspace push services in private repositories without publishing source code
- **Full white-labeling** — remove or replace MySigMail branding, logos, links, donation dialogs, and UI copyright notices (including `Footer.vue` and `Branding.vue`)
- **Single organization, unlimited internal seats** — perpetual license for the open-source codebase as of the purchase date, with unlimited internal users and exported HTML signatures (provided as-is without SLA)
- **Instant B2B checkout via Paddle** — includes an official VAT/tax invoice and downloadable Commercial License Agreement & Certificate PDF

> **Internal use only:** The Commercial Internal License covers internal deployment by one (1) organization and does not include the hosted SaaS platform at `mysigmail.com` or rights to resell, sublicense, or offer the software as a public/paid SaaS product or embeddable SDK.

For multi-entity licensing or custom inquiries, contact **reshetov.art@gmail.com**.

By using this software, you agree to the terms of the applicable license.

Copyright (c) 2019-present, [Anton Reshetov](https://github.com/antonreshetov).
