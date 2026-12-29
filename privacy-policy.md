---
layout: default
title: StandRight privacy policy – Android
description: How StandRight handles phone tilt history, usage sharing, backups and Google Play purchases. Includes information for older versions.
permalink: /privacy-policy/
updated: 2026-12-29
---

# StandRight privacy policy

{% include updated.html %}

StandRight is an Android app developed and published by Cip Blujdea, who is responsible for how the app handles your information. Contact [cipblujdea95@gmail.com](mailto:cipblujdea95@gmail.com) with privacy questions or requests.

This page describes **StandRight 2.0**. If your app still offers check-in questions or a subscription for new users, see [earlier versions](#earlier-versions). You can find your version in Settings.

StandRight uses your phone’s motion sensor to respond to its angle. It cannot see you, measure your body or read what’s on your screen. There is no StandRight account and there are no in-app ads. We don’t sell your data.

## Your choices

- **Usage sharing is on by default.** To switch it off, open StandRight’s **Settings**, find **Privacy** and turn off **Share usage data**. This does not affect the glow or your access. A previous opt-out carries over when you update.
- **Delete history** in the same section removes saved phone tilts, earlier check-in answers and cached history exports. It keeps settings, access, purchase status and free-period dates. It doesn’t recall copies you have already shared or erase earlier analytics or Google Play records.
- To stop the glow, switch it off in Settings. You can also revoke **Display over other apps** in Android.

## What stays on your device

The app processes motion readings on your phone. During everyday use, it listens while your screen is unlocked and the glow is active. The lesson also uses phone movement. History can include the time and duration of a tilt, its maximum angle and whether the phone returned upright. If you used an earlier version, History can still contain answers and dismissed or missed check-ins. Version 2.0 asks no new check-in questions.

StandRight stores your preferences, active hours, free-period dates, access and renewal status, pending purchase state and local records of which usage milestones have occurred. A separate local record helps prevent duplicate purchase confirmations. There is no StandRight server that syncs your History.

Android’s cloud backup or device transfer may include the main history database, settings, access information, sharing preference and local milestone flags. Your Android backup settings control this. Version 2.0 excludes the separate checkout record, diagnostics, cached exports, analytics service identifiers and queued analytics data from its backup rules. A backup may omit recent changes.

## Optional usage analytics

We use [PostHog’s EU service](https://posthog.com/privacy) to understand where people stop during setup, whether the light works, how people use it and whether purchase or restore steps fail. With sharing on, the app sends limited events over the internet.

- Steps reached in the lesson, permission results, the test glow, activation, pausing, disabling the glow and service errors.
- Whether the app drew the glow in another app and recorded an upright return. The app can report reaching one, three and seven separate dates of use, the end of the free period and a later return. It does not send a list of the dates in History.
- Whether this is a new installation, an upgrade or an existing subscriber, whether an offer or a purchasable price appeared, and checkout, access and restore outcomes.
- The install channel reported through Google Play. For recognised links, the app can send the source, medium and campaign. Version 2.0 does not forward the raw referral URL or ad click IDs.

Events carry timestamps, a pseudonymous installation ID and standard app and device information, such as the app and Android versions, device model and test-device indicators. The ID lets us relate events from one installation. We don’t link it to a name, email or Google account. The app asks PostHog to disable location lookup from IP addresses. We discard IP addresses in the StandRight PostHog project. Session recording is off.

StandRight does not send PostHog your History, raw sensor readings, measured angles, earlier answers, screen contents, the identity of the app you’re using, contacts, typed text, payment details, order numbers or purchase tokens. PostHog processes events on our behalf. We don’t use PostHog data for advertising.

Switching sharing off stops new usage events. The app still marks milestones locally so it won’t send events from that period if you turn sharing on later. We retain PostHog events for up to one year. Because the installation ID is separate from your contact details, we may be unable to find particular events from your email address alone. Please contact us about access or deletion requests.

## Google Play purchases

New users of version 2.0 can try the glow for seven consecutive days from the moment they confirm the test. This free period runs locally. No payment details are required and no charge is made automatically. You may then choose a one-time purchase for lifetime access where available.

[Google Play](https://policies.google.com/privacy) processes payments and handles orders, refunds, and subscriptions from earlier versions. StandRight uses Play Billing to check access, complete purchases and restore them. Google provides the developer with order records such as an order ID, product, price and country for sales reporting and support. StandRight does not receive your card or bank details. These processes are separate from optional analytics.

Existing subscriptions and trials keep their Google Play terms. Updating or uninstalling the app doesn’t cancel a subscription. [Manage or cancel it in Google Play](https://play.google.com/store/account/subscriptions?sku=standright_premium&package=dev.cip.standright).

## Exports and diagnostics

You can export History as a CSV from the History screen. The app also keeps a limited diagnostic log on your device to help investigate problems. It records timing and glow status, such as when a cue appeared, the screen locked or the service paused. If you use the optional missed-tap Quick Settings tile, the log records when you marked the problem. It doesn’t capture the contents of other apps. Older entries are removed automatically as the log fills.

Choose **Share diagnostic log** under **Settings → Help** to share a copy. Both CSV and diagnostic exports open the Android share sheet. You choose the recipient. The app does not send these files automatically. If you send the developer a diagnostic log, we use it only to investigate and fix the problem.

## Android access

- **Display over other apps** lets StandRight draw two strips of light at the sides of the screen. Some apps block these overlays.
- **Motion sensors** provide the gravity or accelerometer readings used to estimate phone angle on the device.
- **Foreground service, notifications and startup** let the user-enabled glow work outside StandRight and resume after a restart. Android may show a running status with a pause control. There are no scheduled posture reminders or daily recaps in 2.0.
- **Internet and network state** support optional analytics. **Google Play Billing** handles purchase and access checks.

## Earlier versions

The previous policy took effect on 9 December 2026 for version 1.6.5. The following information remains relevant to people using 1.x.

Older versions can show timed reminders, check-in questions and recaps with notification permission. They keep answers, reminder outcomes, tilt history, settings and a limited diagnostic log on the device, subject to Android backup. Exported files and diagnostics go to the recipient you choose. To share the log in those versions, see **Settings → About → Send diagnostics**.

From 1.6.0, PostHog usage sharing can include screens and buttons used, permissions, time spent on a step, changed settings such as the tilt threshold or check-in interval, plan choices, purchase results, installation source and whether a check-in was answered. From 1.6.1, the app can also send counts for the previous day, such as check-ins seen, answered or dismissed, tilt events, glows and returns to upright. These reports do not include the answers themselves, individual tilt angles or the contents of History.

From 1.6.5, older Play builds also used [Google Analytics for Firebase](https://firebase.google.com/support/privacy) for Google Ads measurement. This included first and later opens, time spent, setup, subscription steps, purchases and whether a check-in was answered. Google’s SDK could include an app-instance ID, Advertising ID, device and app information, product and price, and an approximate region derived from IP. Google Analytics retains event-level data for two months. See [Google’s privacy policy](https://policies.google.com/privacy) and the [Google Ads Data Processing Terms](https://business.safety.google/adsprocessorterms/). You can reset or delete your Advertising ID in Android’s settings.

Use **Settings → About → Share usage data** in those versions to turn off both analytics services. Sharing was on by default. In some versions, the switch also appeared during setup in the EU and EEA. **Version 2.0 no longer uses Firebase Analytics or requests the Android Advertising ID permission.**

## Age and purpose

StandRight is intended for adults aged 18 and over. It is a habit tool. It is not a medical device and does not diagnose, treat, cure or prevent any condition. For medical advice, speak to a qualified healthcare professional.

## Changes and contact

If a future version changes how the app handles data, we will update this policy before that version ships and include the new effective date. For questions or requests about your data, email [cipblujdea95@gmail.com](mailto:cipblujdea95@gmail.com).
