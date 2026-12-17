# Engineering notes

I build and deliver full-stack websites through [SK IT SOLUTIONS](https://elite.skitsolutionsbd.com/). This page describes my usual implementation choices and how to review the work without needing access to client repositories.

## How the pieces fit together

```text
GitHub  →  Cloudflare Pages  →  React / Tailwind UI
                     └──────→  Pages Functions
                                     ├── Turso (structured data)
                                     └── Cloudflare R2 (media)
```

This is a reference layout, not a claim that every featured site uses every component. I prototype in Google AI Studio and use GitHub for version control. Pages hosts the web app; when a project needs server-side logic, Pages Functions keeps that work out of the browser. I use Turso for structured data and R2 for images so data and media can be managed separately.

### Decisions that matter in production

- **Public pages and admin tools have different needs.** Give key public routes readable HTML and useful metadata. Keep admin data and writes behind server-side access checks. A hidden button or an unlinked route does not protect a write.
- **Separate content, data, and media.** A browser can display product images without needing the database credentials that manage product records. Environment-specific values should stay out of version control.
- **Integration scope depends on the project.** Checkout, notifications, and analytics solve different problems. A public storefront shows the customer journey, but does not tell you which private integrations it uses.

## What you can review

| Example | What to look at |
| --- | --- |
| [Dhaka Fares](https://dhakafares.com/) | Follow the public paths from flight search to tour and visa information. |
| [Thai Exchange Guide](https://thaiexchangeguide.com/) | Compare the shop results, reference rates, and chart views. This is a review of the interface, not a validation of exchange-rate accuracy. |
| [Sanavee](https://sanavee.com/) | Browse products and see how delivery and order-tracking options are presented. No purchase is needed. |
| [PaySync](https://github.com/alphalegionff007-lgtm/paysync) | Review the Android source, [APK build instructions](https://github.com/alphalegionff007-lgtm/paysync#build-an-apk), and [successful APK build](https://github.com/alphalegionff007-lgtm/paysync/actions/runs/50098692651), which produced the `PaySync-Release-APK` artifact. The run is build evidence, not a device test. |
| [Gym Website Project](https://github.com/alphalegionff007-lgtm/BADOL-SK007) | Follow the README for the local setup and see how the source and static assets are organized. |

## Release checklist

1. Check the primary public journey on a small screen and a desktop viewport.
2. Load a key route directly and confirm its title, metadata, and readable content.
3. In a test environment, confirm admin writes require the right access and checkout or form failures are handled clearly.
4. Verify environment settings before deploying, then smoke-test the deployed public routes.

The checklist above is a review guide, not a published test report. Client code, production credentials, and private dashboards are not part of this portfolio.
