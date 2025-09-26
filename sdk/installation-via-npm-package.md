---
description: How to install and use via <script> tag
---

# Installation via NPM package

## How to install it?

**1. Install the NPM package in  your project**

```shell
npm install @telegram-apps/analytics
```

```shell
yarn add @telegram-apps/analytics
```

```sh
pnpm add @telegram-apps/analytics
```

**2. Add Telegram Mini Apps Analytics in code**

Once you have your unique access token (if not, see [Preparations](preparations.md) page) and install NPM package, you can initialize the Telegram Analytics SDK in your code. To ensure that all events are collected correctly, you must initialize the SDK before the application starts rendering. For example, in react applications, before calling the `render()` function

```jsx
import TelegramAnalytics from '@telegram-apps/analytics'

TelegramAnalytics.init({
    token: 'YOUR_TOKEN',
    appName: 'ANALYTICS_IDENTIFIER',
});
```

### Supported Events

After initializing the **Telegram Analytics**, you are all set to transfer the data, gain insights, and improve user engagement. (99% of them will be tracked **automatically** without manual control)

[Read more about supported events](../supported-events.md)

***

### Navigation:

* [Overview](../)
* SDK installation:
  * [preparations](preparations.md)
  * [via \<script> tag](installation-via-less-than-script-greater-than-tag.md)
  * [via NPM package](installation-via-npm-package.md)
* [API docs](broken-reference)
* [Supported events](../supported-events.md)
* [Bot](../managing-integration.md)
* [Demo app](https://github.com/Dimitreee/demo-dapp-with-analytics)
