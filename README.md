# WhichNumber Call Tracking for Google Tag Manager

Adds the WhichNumber script to your site through Google Tag Manager. WhichNumber shows each visitor a tracking phone number and links calls and form leads to the ad, keyword and page that brought them.

You need a WhichNumber account: https://whichnumber.app

## Setup

1. In WhichNumber, open Numbers, Website number swap, and click Copy Snippet. Your company ID is the part of the snippet that starts with `co_`.
2. In Google Tag Manager, open Tags, New, Tag Configuration, and pick **WhichNumber Call Tracking** from the Community Template Gallery.
3. Paste your company ID. Keep the address at app.whichnumber.app.
4. Trigger: **All Pages** (Initialization or Page View).
5. Preview, check that your phone number swaps on the page, then Submit and Publish.

If you added the WhichNumber script to your site before by hand, remove that copy so visits count once.

## Consent

The script records page views, the referrer, UTM tags and ad click IDs, and swaps phone numbers. If your site uses a consent banner, set this tag's Consent Settings in Tag Manager to require the consent your banner collects. Data handling: https://whichnumber.app/privacy

## What the tag loads

One script: `https://app.whichnumber.app/dni.js?company=<your company ID>`. The template can load scripts only from WhichNumber's own addresses.

## Support

support@whichnumber.app
