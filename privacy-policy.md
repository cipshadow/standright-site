---
layout: default
title: StandRight Privacy Policy – Android posture app
description: Privacy policy for StandRight, an Android posture reminder. Your check-ins stay on your phone; anonymous usage events can be turned off.
permalink: /privacy-policy/
---

# StandRight — Privacy Policy

**Effective date: 2026-12-05** (applies from app version 1.6.1)

StandRight ("the app") is a posture habit reminder app for Android,
developed and published by Cip Blujdea (contact: cipblujdea95@gmail.com).
This policy describes what data the app handles and where it goes. The short
version: your check-ins, tilt history and settings stay on your phone. From
version 1.6.0 the app sends anonymous usage events (which screens and buttons
you use, which settings you change, and daily counts of check-ins and glows,
never your posture answers or angles) so we can see where the app is confusing
and whether it helps. You can turn this off.

## What the app stores, and where

The app records your posture check-in answers, timed-out and dismissed
reminders, tilt ("straight-up mode") events, and your settings. All of this is
stored only in a local database, a preferences file and a diagnostics log
(described below) on your device. It is
never uploaded, synced, or transmitted anywhere by the app.

## Anonymous usage analytics

From version 1.6.0, the app uses [PostHog](https://posthog.com/privacy), an
analytics service, hosted in the EU, to count how people move
through the app. It uses Android's internet permission only for this.

**What is sent:** the names of steps you reach (for example "intro page 2
viewed", "notification permission tapped", "subscription screen shown", "trial
button tapped", the result Google Play returns for a purchase sheet, "check-in
answered", "setting changed"), with small details such as the page number, the
plan you picked, how many seconds a step took, whether a permission is granted,
whether check-ins and the glow are on, and the new value of a setting you
change (for example the check-in interval, glow angle or glow strength).

From version 1.6.1 the app also sends, once a day, counts for the day before:
how many check-ins appeared, were answered, timed out or were swiped away, and
how many times the glow appeared and how many of those cleared because you
lifted the phone. These are totals only. Each event
also carries the app version, Android version, device model, a random ID
created by the app (not linked to your name, email or Google account), and
where the install came from as reported by Google Play (for example "Google
Ads" or "Play Store search").

**What is never sent:** your check-in answers (Upright or Slouched), single
tilt events, the angle your phone was at, your History, your active days and
hours, your contacts, your location, your name or email, or anything you type.

**IP addresses:** the app asks PostHog not to look up a location from your IP
address, and the StandRight project in PostHog discards IP addresses.

**Why:** to improve the app, for example to see which setup step people stop
at. The data is not used for advertising, not sold, and not shared with anyone
except PostHog, which processes it on our behalf.

**Turning it off:** Settings > About > Share anonymous usage. It is on by
default and you can switch it off at any time. In the EU and EEA the same
switch is also shown on the setup page. When it is off, the app sends nothing.

**Keeping and deleting:** events are kept for up to 1 year, then deleted.
Events are anonymous, so we cannot pick out yours. Switching analytics off
stops anything new being sent, and uninstalling the app deletes the random ID.

## What else the app collects or shares

Nothing else. The app has no user accounts, no sign-in, no advertising and no
other third-party SDKs that transmit data. We (the developer) never see your
check-ins, tilt history or settings.

## Subscriptions and purchases

StandRight is a subscription with a free trial. Purchases, trials,
renewals and cancellations are handled entirely by Google Play, under
[Google's privacy policy](https://policies.google.com/privacy). The app asks
the Google Play Store app on your phone whether your subscription is active;
it does not see or store your payment details. Google gives the developer the
order records it provides to every Play developer (such as order ID, product,
price and country) for sales reporting; the developer never receives your card
or bank details.
Manage or cancel your subscription in the Google Play Store app.

## CSV export

The History screen lets you export your data as CSV files. Export uses the
Android share sheet: your data goes only to the app or destination you choose
in that moment. Nothing is exported without your explicit action.

## Diagnostics log

To help troubleshoot the on-screen cue, the app keeps a small diagnostics log
on your device. It records timestamps of reminders, when the on-screen cue
appears and disappears, the app's on/off decisions for straight-up mode (for
example screen locked or unlocked, inside active hours, snoozed), and any
"missed tap" marks you make from the Quick Settings tile. It contains no
names, contacts, location, or content from other apps. The log is capped in
size and older entries are deleted automatically.

The log never leaves your phone unless you choose Settings > About > Send
diagnostics, which opens the Android share sheet so you pick where it goes.
If you send it to the developer, it is used only to fix bugs.

## Device backups

Android may include the app's local data in your device's own cloud backup or
device-to-device transfer (a feature of your Google account and device, not of
the app). You can exclude the app from backups in Android's settings.

## Permissions the app uses

- **Internet** — only to send the anonymous usage events described above.
- **Notifications** — to show posture reminders and the daily recap.
- **Display over other apps** (optional) — for the brief on-screen tilt cue.
- **Google Play billing** — to start and check your subscription through the
  Play Store app on your phone.
- **Gravity/accelerometer sensor** — read on-device, screen-on only, to detect
  when the phone is tilted back. Sensor readings are processed locally and only
  tilt events (time, duration, angle) are stored.

## Children

The app is not directed at children and is intended for users 18 and over.

## Not medical advice

StandRight is a habit-building reminder tool, not a medical device. It does
not diagnose, treat, or prevent any condition.

## Changes to this policy

If a future version of the app changes what data is handled (for example,
adding crash reporting), this policy will be updated before that version ships,
with a new effective date.

## Contact

Questions about this policy: cipblujdea95@gmail.com
