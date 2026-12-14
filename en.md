---
title: Privacy Policy - Kif-Kif
---

# Kif-Kif Privacy Policy

**Last updated: 14 December 2026**
**Applies to the Kif-Kif Android app (Google Play, id `com.youkar.equilibre`).**
**Publisher: Youkar.** Contact: YoukarC@hotmail.com

Languages: [Français](./) · [Nederlands](nl.html) · English

> This text accurately describes what the app does. It is not legal advice.

## In one sentence

Kif-Kif works without an account and without a publisher server: what you note
in it stays on your phone, and the publisher receives none of it. After the
first 7 days, the free version shows ads through Google AdMob, which may collect
some technical data (see below).

## What stays on your device

Everything you enter or create while using the app: the first names (or team
names) you type in, an emoji and a color for each person, the rituals and games
you create (their free-form names and settings), the history of your moments
(date, time, value and, if you write one, a note), games and their scores,
and your settings (vibration, reduced motion, play posture).

The app also creates a random device identifier, generated on your phone. It is
used only to put your moments in order and to merge a backup; it is never sent
to anyone.

All of it is stored in the app's private space, which other apps cannot access.
Uninstalling Kif-Kif erases this data.

## What leaves your device

The publisher runs no server and receives none of your data: the app sends
nothing to the publisher. However, two Google components built into the app
communicate with Google's servers: Google Play Billing (purchase) and, after 7
days without Kif-Kif+, the Google Mobile Ads / AdMob SDK (advertising). Live
sharing, for its part, stays on your local network. Each case is detailed below.

### Kif-Kif+ purchase (Google Play)

Kif-Kif+ is a one-time purchase, handled entirely by **Google Play** (Google
Play Billing library). The app sees neither your payment method nor your
identity; it only keeps an "offer unlocked" flag on the device. To show the
price, carry out the purchase and find a purchase you already made (including
when the app starts, without you buying anything), Google's billing library may
communicate with Google's servers, and it adds its own operational data. This is
why the Internet permission appears in the app. These exchanges are covered by
Google and its privacy policy:
https://policies.google.com/privacy

### Android backup (Google)

If you have turned on your phone's backup, Android may back up Kif-Kif's data
to your Google account and restore it on a new phone. Kif-Kif requires that
this happen **only if that backup is encrypted**. It is a Google service, which
you set (or turn off) in your phone's settings.

### Files you create yourself (backup, CSV export and local sharing)

In Settings → Your data, you can create a full backup (ZIP file, encrypted if
you choose a passphrase, **unencrypted otherwise**), or from any ritual use
"Share this ritual" to share only that ritual locally with someone else (Quick
Share, AirDrop, messaging…). With Kif-Kif+, you can also export history as CSV.
These files are handed to the system share sheet: **you** choose the
destination. Restoring a backup or shared ritual merges a file you chose.

### Deferred advertising (Google AdMob)

Full access to Kif-Kif is free and **completely ad-free for the first 7 days**
(the app does not start the ad SDK and requests no ads during this grace
period, nor ever if you own Kif-Kif+; at start-up Android only loads a component
of Google's library, which requests no ads).

After 7 days without Kif-Kif+, **Google AdMob** (Google Mobile Ads SDK) may
display at most **2 interstitial ads per local calendar day**, at least 5
minutes apart, never during a timer or a game. An information sheet is shown
before the very first ad. Where required by law (European Economic Area, United
Kingdom, Switzerland), a consent form (Google User Messaging Platform) is
shown; you can review your choice anytime in Settings → Ad choices.

While active, Google's SDK automatically collects and shares with Google, as per
Google's official page
(https://developers.google.com/admob/android/privacy/play-data-disclosure):

- your **IP address** (which may be used to estimate general location);
- **ad and app interactions** (app launch, taps, video views);
- **diagnostic information** (crash logs, app launch time, hang rate, energy
  usage);
- **device identifiers** (app set ID; never the Android advertising ID, see
  below).

**Ads suitable for all ages.** Kif-Kif is intended for people aged 13 and
over and never asks anyone's age. Every ad request is therefore tagged for
child treatment: no interest-based ads, no remarketing, no transmission of the
Android advertising ID, and only ads whose content suits everyone (rated G).
The app also removes the permissions that Google's library declares for the
advertising ID and the Privacy Sandbox APIs (topics, attribution).

This data is used for advertising, analytics and fraud prevention, and is
encrypted in transit (TLS). Kif-Kif's publisher receives none of it. Google's
privacy policy applies: https://policies.google.com/privacy. The one-time Kif-Kif+ purchase
(no subscription) removes ads for life: the app then never starts the ad SDK
and never requests an ad.

### Live sharing (local network)

This feature only starts if you tap "Share live" in a game or ritual. The phone
then opens a **temporary** server, reachable **only on the local network** (the
same Wi-Fi, or this phone's hotspot). Access is protected by a random 128-bit
token contained in the QR code. People who scan the QR code see the first names,
scores and counts of the ritual or game on their own device, and can edit them
only if you allow it.

Please note: on the local network the connection is **not encrypted** (HTTP).
Anyone on that network who obtained the link could therefore see this
information; share the QR code only with people who are present. Nothing is
sent to the publisher or over the internet. The server stops when you leave the
screen (and after 5 minutes in the background).

## Widget and notification

- **Home screen widget**: the app prepares what it displays (ritual title,
  whose turn it is, first names, values) in local storage of the app, which only
  your phone's launcher reads to display it.
- **Notification**: Kif-Kif shows only one, while a timer is running. It is
  local, and permission is requested at the first timer.

## Advertising

No ads during the first 7 days, and never with the one-time Kif-Kif+ purchase.
After 7 days on the free version: at most 2 ads per day via Google AdMob,
non-personalised and suitable for all ages, with the consent form where
required (see above).

## Permissions, and why

- **Google Play billing** — buying Kif-Kif+.
- **Internet and network state** — used by Google Play Billing (Kif-Kif+
  purchase) and, after 7 days without Kif-Kif+, by Google AdMob (consent and ad
  delivery) and, for live sharing, by the temporary local server. Your rituals
  and names are never sent to the publisher or to Google.
- **Advertising ID** — **not requested**: the app removes the `AD_ID`
  permission that Google AdMob declares, and those of the Privacy Sandbox
  APIs.
- **Notifications** — showing the running timer. Optional: the app works
  without it.
- **Wake and device startup** — permissions of the Android scheduler that the
  widget uses to stay up to date.

Kif-Kif asks for **no access** to your camera, microphone, location, contacts
or your phone's shared storage.

## What the app does not do

There is **no account** to create: no email address, no password.

There is **no publisher audience measurement**, no publisher analytics or crash
reporting tool, and no publisher telemetry. The only third-party components that
communicate are the Google ones described above (Play Billing and, after 7 days
without Kif-Kif+, AdMob).

Nothing you note is sold, rented or passed on by the publisher: it receives no
copy of it.

## Closed-test builds

Only in closed-test builds, a "Share my usage numbers" button produces an
anonymous summary: the template of each ritual, the number of people, the
chosen visual and the number of moments per week. It contains no first name,
no name you typed, no note and no time. The tester sends it **themselves**, if
they wish. This button does not exist in the published version.

## Children

Kif-Kif is intended for people aged 13 and over. It is not designed for
children under 13 and is not part of Google Play's Families programme. Since
some users may count as children under the law of their country, the app
creates no account, never asks anyone's age, and treats every ad request as
if it came from a child (see "Deferred advertising").

## Your rights

The GDPR gives you rights of access, rectification, erasure and portability.
The publisher holds none of your personal data: it is on your phone, and you
stay in control.

- **Access and rectification**: everything is displayed and editable in the
  app.
- **Portability**: the backup and the CSV export (Kif-Kif+) produce files you
  can take with you.
- **Erasure**: deleting an item in the app removes it from view (it stays in
  the app's database, on the phone, so it can be restored); uninstall the app
  to erase everything from the device. If you turned on Android backup, you manage that copy in
  your phone's and Google account's settings.
- **Advertising data**: the publisher holds none; for what Google processes, use
  Google's controls (Settings → Ad choices in the app).

Questions? YoukarC@hotmail.com

## Changes

If this policy changes, the date at the top is updated. Since the app cannot
reach you, this page is where to look.

## Contact

YoukarC@hotmail.com
