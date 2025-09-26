---
description: How to check intergration of analytics
---

# How can I check the integration status of the SDK?

## 1. Using a bot

After completing the integration process using the steps described [here](../sdk/installation-via-less-than-script-greater-than-tag.md), the bot will display the time of the last recorded event in our database. If it shows something like "one minute ago," this means that everything is working correctly.

<figure><img src="../.gitbook/assets/изображение (2).png" alt=""><figcaption></figcaption></figure>

## 2. Using DevTools

### Desktop version

Go to Telegram settings, then to Advanced Settings, and then to Experimental Settings. Toggle on the "**Enable webview inspectin**g" function.

<figure><img src="../.gitbook/assets/изображение (3).png" alt=""><figcaption></figcaption></figure>

Next, open your application and right-click to open the developer console. In the Network section, you should see the SDK script (index.js) loading and sending events. If this is not observed, try refreshing the application without closing TMA.

<figure><img src="../.gitbook/assets/изображение (4).png" alt=""><figcaption></figcaption></figure>

### Web version

Go to [Telegram's web version](https://web.telegram.org/), open the developer tools, go to the network section, open your TMA and filter queries by 'tganalytics.xyz'. You'll see the SDK being loaded (index.js) and events being sent afterward.

<figure><img src="../.gitbook/assets/изображение (1).png" alt=""><figcaption></figcaption></figure>

