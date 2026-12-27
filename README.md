![A wave of cyan lights against a starry sky](./assets/banner.png)

<p>
<picture>
  <source media="(max-width: 599px) and (prefers-color-scheme: dark)" srcset="./assets/phone-dark.svg">
  <source media="(max-width: 599px)" srcset="./assets/phone.svg">
  <source media="(max-width: 1119px) and (prefers-color-scheme: dark)" srcset="./assets/medium-dark.svg">
  <source media="(max-width: 1119px)" srcset="./assets/medium.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wide-dark.svg">
  <img src="./assets/wide.svg" alt="Marketing · GTM Strategy, Product Marketing, Growth, Brand Strategy, Narrative Design, Crisis Communications. Tech · TypeScript, React, Python. Infrastructure · Docker, PostgreSQL. AI · Claude, Codex. Automation · n8n. Design · Adobe (Photoshop and Premiere Pro).">
</picture>
</p>

I help brands reach new audiences, shape the story behind a launch and decide what to say in a crisis.

## Tools I’m building for communications teams

### Who should get this pitch?

In a media CRM built on [Twenty](https://github.com/twentyhq/twenty), I’m building search in Hebrew and English. Type **כתבי נדל״ן בכלכליסט** (real estate reporters at Calcalist) and the search picks out the role, beat and publication.

What if two publications sound the same in Hebrew? [Read my note on ambiguous names](./search.md).

### Does this story need an alert?

The same story can arrive through a newsletter and a social post with different tracking links. My Python monitor strips tracking tags to catch repeats. Claude scores new mentions for importance, and the monitor sends an email when the score reaches a set threshold.
