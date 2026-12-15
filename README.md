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
  <strong>An open-source HTML email signature generator for Gmail, Outlook, Apple Mail, and other clients.</strong>
  <br>
  Build table-based email signatures without writing HTML by hand.
</p>

<p align="center">
  <img alt="GitHub package.json version" src="https://img.shields.io/github/package-json/v/antonreshetov/mysigmail">
  <img alt="GitHub" src="https://img.shields.io/github/license/antonreshetov/mysigmail">
</p>

<p align="center">
  <a href="https://www.producthunt.com/posts/mysigmail-2" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/top-post-badge.svg?post_id=142330&theme=dark&period=daily" alt="MySigMail - UI email signature generator on GitHub | Product Hunt Embed" style="width: 200px;" /></a>
</p>

## About

Email signatures still rely on nested HTML tables and inline CSS to render properly across Gmail, Outlook, and Apple Mail. Writing and testing that markup by hand is tedious, and most generators are closed-source or lock basic templates behind subscriptions.

MySigMail gives you an open-source client-side editor you can self-host, alongside a hosted version at [mysigmail.com](https://mysigmail.com/?utm_source=github&utm_medium=readme&utm_campaign=oss_repo).

## Features

- Visual customization: fonts, colors, avatar shapes, social icons, custom fields
- Ready-to-use layouts and templates
- Add-ons: disclaimers, call-to-action buttons, banners, and badges

## Open Source vs Hosted SaaS

If you don't want to deploy, set up S3 storage, or maintain updates yourself, use the hosted version at [mysigmail.com](https://mysigmail.com/?utm_source=github&utm_medium=readme&utm_campaign=oss_repo).

| Feature | Open Source (Self-Hosted) | Hosted SaaS (`mysigmail.com`) |
|---|---|---|
| Visual signature editor & HTML export | Included | Included |
| Templates & presets | Core layouts | [100+ presets](https://mysigmail.com/email-signature-templates?utm_source=github&utm_medium=readme&utm_campaign=oss_repo) |
| Image hosting | Bring your own S3 | Managed CDN |
| Multiple saved signatures | Self-managed | Cloud workspace |
| Shareable & personalization links | No | Yes |
| Digital business cards (QR & vCard) | No | Yes |
| Click analytics | No | Yes |
| Pricing | Free (AGPL-3.0) or one-time Commercial License | Free tier + flat-rate plans |

Useful pages on the hosted site:

- [Email Signature Templates](https://mysigmail.com/email-signature-templates?utm_source=github&utm_medium=readme&utm_campaign=oss_repo): browse 100+ presets
- [For Agencies & Teams](https://mysigmail.com/solutions/agencies?utm_source=github&utm_medium=readme&utm_campaign=oss_repo): master templates with personalization links and flat-rate pricing (no per-seat fees)
- [For Academics & Researchers](https://mysigmail.com/solutions/the-academic-email-signature-solution-boost-credibility-and-citations?utm_source=github&utm_medium=readme&utm_campaign=oss_repo): layouts for ORCID, Google Scholar, publications, and university affiliations
- [Self-Hosted Commercial License](https://mysigmail.com/solutions/self-hosted-email-signature-generator?utm_source=github&utm_medium=readme&utm_campaign=oss_repo): internal deployment details and checkout
- Built-in SaaS tools: Sign Off (handwritten sign-offs), URL Builder (UTM links), and Banner Maker

## Development

### Prerequisites

The project uses Bun for building and running. Make sure you have [Bun](https://bun.sh/) installed.

### Quick Start

```bash
git clone https://github.com/antonreshetov/mysigmail
cd mysigmail
bun install
bun run dev
```

### Set env variables

If you want to test image upload functionality, set AWS S3 credentials in a `.env` file in the root directory:

```bash
VITE_AWS_S3_URL=
VITE_AWS_S3_BASKET=
VITE_AWS_S3_ID=
VITE_AWS_S3_KEY=
VITE_AWS_S3_REGION=
```

## Contribution Policy

MySigMail is open source, but only accepts pull requests for bug fixes. See [CONTRIBUTING.md](https://github.com/antonreshetov/mysigmail/blob/master/CONTRIBUTING.md) before opening a PR.

## Related

- [Colspan](https://github.com/colspan-dev/colspan): open-source, self-hosted drag-and-drop HTML email builder ([colspan.dev](https://colspan.dev)).
- [Vue Email Components](https://github.com/colspan-dev/vue-email): unstyled Vue 3.5 components for building and rendering HTML emails.

## Follow

- Updates on [X](https://x.com/mysigmail)
- [GitHub Discussions](https://github.com/antonreshetov/mysigmail/discussions)

## Commercial Usage

- **Exported signatures:** HTML email signatures exported from MySigMail belong to you and can be used for personal or commercial email under either license.
- **Open source (`AGPL-3.0`):** Free for personal, internal, and commercial self-hosted use. If users interact with a modified version over a network, §13 requires you to prominently offer them the corresponding source of that version at no charge. Preserve the copyright, license, and attribution specified in [NOTICE](NOTICE) under §7(b). Exact obligations depend on how the editor is modified, delivered, and integrated.
- **Commercial license:** Available as a one-time [Commercial Internal License](https://mysigmail.com/solutions/self-hosted-email-signature-generator?utm_source=github&utm_medium=readme&utm_campaign=oss_repo) for internal company deployment without AGPL-3.0 obligations, including private forks and full white-labeling. For multi-entity or custom licensing, [contact me](mailto:reshetov.art@gmail.com?subject=MySigMail%20commercial%20license).

## License

Licensed under [AGPL-3.0](LICENSE) with the additional attribution notice in [NOTICE](NOTICE).

Copyright (c) 2019-present, [Anton Reshetov](https://github.com/antonreshetov).
