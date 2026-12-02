---
permalink: /pulse/privacy/
title: "Pulse Privacy Policy"
---

Effective 2 December 2026.

This policy covers my private copy of [Pulse](/pulse/) ("the app"). I, Zheyu Shen, run it for myself and my family. It
explains what the app stores, how it uses your Google Health data, and how you stay in control of it. Short version:
your data is used only to show you your own scores. It is never sold, never used for ads and never shared.

## What the app stores

- **Your account:** name, username and email address. Your password is stored only as a salted hash; I cannot see it.
- **Sessions:** a record for each device you sign in on, with its IP address and browser, so you stay signed in.
- **Your profile:** birth date, sex, height, time zone and, if you enter it, your maximum heart rate. Scores need these.
- **What you enter:** journal answers, settings, and the entries you log.

## Data from Google

You connect your own Google account through Google's consent screen and choose what to allow.

- **Sign-in basics:** your Google account's email address, name and photo, so Settings shows which account is connected.
- **Health data the app reads:** activity and fitness (steps, workouts, active minutes, calories); health metrics and
  measurements (heart rate, heart rate variability, resting heart rate, blood oxygen, breathing rate, skin temperature,
  weight and body measurements); sleep sessions and stages; ECG results (the classification and average heart rate,
  never the waveform); irregular rhythm notifications; nutrition logs; the age on your Google Health profile; and the
  devices paired with your account.
- **Data the app writes to Google Health:** only the entries you log in Pulse (water and food; weight and body fat;
  mood; symptoms; menstrual periods and ovulation tests), and their deletion if you delete them in Pulse. It never
  writes anything you did not log and never changes data it did not create.

The app keeps a Google refresh token on its server so it can sync in the background. It is never sent to your browser.

## How the app uses your data

Only to provide the features you see: computing your recovery, strain, sleep and stress scores, baselines, trends and
reports; showing your data back to you; saving what you log to Google Health; answering your questions in the AI coach
if you turn it on; and keeping the app secure and running.

The app does not sell your data or transfer it to data brokers; use it for advertising; use it to train AI or machine
learning models; or use it to decide on credit, lending, insurance or employment. I do not read your health data unless
you ask me to (for example, to fix a problem), it is needed for security, or the law requires it.

## Google API Services User Data Policy

Pulse's use and transfer of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including
the Limited Use requirements. Data from Google is used only to provide the user-facing features described here. It is
not transferred to anyone else except as needed to provide those features or to comply with the law, it is not used for
ads, and it is not read by people except as described above.

## Sharing

The app does not share your data with anyone, with one exception you control: the **AI coach** is optional and off
unless you turn it on with an API key for an AI provider you choose. When you ask it a question, the app sends that
provider your question, the earlier messages in the chat, and the parts of your data needed to answer it. The provider
handles it under your own account and its terms. Nothing is sent until you ask, or after you turn the coach off.

Traffic between your devices and the app travels over Tailscale, an encrypted private network. Tailscale carries the
encrypted traffic but cannot read it and has no access to the database.

## Storage and security

Your data is stored in the app's own PostgreSQL database on a computer I run at home. It is not copied to any cloud
service. The app is reachable only from devices on my private network, every connection uses HTTPS, each person can see
only their own data, and sign-in attempts are rate-limited. No system is perfectly secure; if a breach affects your
data, I will tell you without delay.

## Retention and deletion

- While you use the app, your data is kept so your scores, baselines and history work.
- Raw responses from Google are kept for up to 30 days to help fix sync problems, then deleted automatically.
- Disconnecting Google (Settings › Data source) revokes the app's access; data already synced stays until you delete it.
- Deleting your account (Settings › Account) permanently deletes your account and everything linked to it: profile,
  sessions, tokens, synced Google data, scores, journal and logged entries.
- Entries you saved to Google Health stay in your Google account until you delete them there.

## Your choices

You can export your data from the app, correct your profile in Settings, disconnect Google in Settings or at
[myaccount.google.com/permissions](https://myaccount.google.com/permissions), and delete your account at any time. You
can also email me to ask for a copy of your data, a correction or deletion.

## Children

The app is not for children under 13.

## Not medical advice

Pulse is a wellness tool, not a medical device. Its scores are estimates, not a diagnosis or medical advice. Talk to a
doctor about any health concern.

## Changes

If this policy changes, I will update the date above and tell users of the app before any new use of Google data.

## Contact

{{ site.author.email }}. See also the [Terms of Service](/pulse/terms/).
