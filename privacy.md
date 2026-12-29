---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# E-HT Weight Loss — Privacy Policy

**Effective date:** May 27, 2026
**Last updated:** December 28, 2026

This document describes how the E-HT Weight Loss Android app
("the app") handles your data. It is written in plain English
because the data flows are simple and you deserve to understand
them without legal training.

---

## Summary in one paragraph

Nearly everything you log in the app stays on your phone. The main
data that leaves your device is the **text you type or speak when
describing meals or workouts**, and, if you use photo meal logging,
**the photo of the plate** (sent to an AI provider you have added a key
for, which identifies the food or activity and estimates calories). Progress
photos are a different feature. They stay on your phone and in the
backups you make, and leave it only if you email or share a backup. The app
also sends **crash and diagnostic reports** and
any **feedback you submit (with a reply-to email address, so the
developer can respond)** to an error-tracking service (Sentry) —
crash reporting is on by default but can be turned off in Settings.
If you set up **email backup**, your backup file is emailed to an
address you choose through a mail service (Resend); that is off unless
you set it up.
E-HT also checks whether a newer version is out: once a day with
GitHub for download-page installs (or each time you open E-HT, if you
get bleeding edge builds), through Google Play for Play
installs, or once a day with Apple's App Store on iPhone. That check sends nothing about you, and you can turn it off
in Settings.
If you turn on **leaderboards**, a daily summary (a display name you
choose, whether each day was a win, a loss or neither, and your streak)
and a set of figures (such as your weight progress as a percent,
activity calories, lifts and how long you slept) go to the E-HT leaderboard
server so the people in your groups can see them. That is off unless
you turn it on. Turning it on shares everything Section 6 lists: you
can't pick only some of it.
The app never sells your data, never shows ads, never tracks you
across apps or websites, and has no servers of its own, unless you
turn on leaderboards. Uninstalling the app deletes everything it
stored on your phone. Turning leaderboards off deletes your account on
the leaderboard server.

---

## What the app collects and stores on your device

Everything below lives in the app's private storage on your phone.
The app developer has no way to read any of it without physical
access to your unlocked phone.

| Category | Examples |
|---|---|
| Profile | Sex, date of birth, height, goal mode (loss / gain / maintain), body fat percentage |
| Weight history | Each weigh-in you log, with timestamp, and (if you connect Health Connect or Apple Health) the weigh-ins brought in from it |
| Body measurements | Waist, neck, chest, hip, biceps, thigh circumferences, and body fat readings from a smart scale brought in from Health Connect or Apple Health |
| Meals | Food name, portion size, kcal, protein, carbs, fat, timestamp, and (only if you turn it on) meals brought in from other apps through Health Connect |
| Workouts | Activity type, duration, estimated kcal, timestamp, and (if you turn it on) workouts brought in from other apps through Health Connect |
| Other health readings | Only if you turn on "Water, heart rate and other health data": water, resting heart rate, blood pressure, blood glucose, blood oxygen, breathing rate, body water, lean mass, active calories, resting metabolic rate and height, brought in from Health Connect |
| Daily summaries | Total consumed / expended kcal per day, your "win / lose / neutral" sentiment |
| Sleep history | Total sleep minutes per night, start and end times when available |
| Step counts | Daily step totals from your phone's step sensor or Health Connect |
| Progress photos | Photos you capture, stored in the app's private folder |
| Settings | Your preferences, toggles, calibration values, and (optionally) API keys you've entered yourself |

This data is stored in a local SQLite database and the app's
private file directory. It is **not synced to any cloud service
automatically**. The Android `allowBackup` flag is explicitly
disabled so the app's data does not get pulled into Google Drive
backups.

You can export this data as a JSON file at any time via
**Settings → Export all data**. You can also restore from a
previously-exported file via the same screen.

---

## What leaves your device

There are six categories of network requests the app makes.
Crash reporting (Section 3) and the update check (Section 5) can be
turned off in Settings. Email backup (Section 4) and leaderboards
(Section 6) only happen if you set them up.

### 1. Meal parsing — the AI provider you choose

When you log a meal or a workout by voice or by typing a description,
the **text** (never the audio) is sent to an AI provider you have added
a key for, to work out the food, portion and calories, or the activity
and how long it took. Without a key, nothing is sent.

Your phone's own speech recognizer turns your voice into text. Some
phones do this on the phone. Others use Google's or Apple's servers,
under their policies. The app never saves the audio.

When you log a meal **from a photo**, the photo of the plate is
sent as well. It goes first to a vision model, whose only job is to
name the foods it can see, and the resulting food names are then
priced for calories the same way typed text is. Before it is sent
the image is downscaled to at most 1024 pixels on its long edge and
re-encoded as JPEG. It is used for that request and the review
screen that follows it, and is not added to your photo gallery. If the
AI can't answer, you can choose **Save photo for later**. The photo is
then kept in the app's private folder until you log it or delete it.

- **Sent**: the meal or workout description text, plus the meal photo
  if you use photo logging.
- **Not sent**: your weight, profile, progress photos, or anything
  else. **Progress photos are a separate feature and are never sent
  to the AI provider.** (The only way they can leave your phone is
  inside an emailed backup, Section 4, which you control.)
- **Receiver**: the provider you selected in Settings. If it can't
  answer, the app tries any other provider you have added a key for.
  The choices are Google (Generative Language API), Groq, and
  Mistral. Google's use is subject to
  [Google's Generative AI Terms](https://policies.google.com/terms/generative-ai)
  and [Google Privacy Policy](https://policies.google.com/privacy);
  [Groq](https://groq.com/privacy-policy/) and
  [Mistral](https://mistral.ai/terms/) publish their own.
- **API key**: you supply your own, and it is the only one used. No
  build ships with a key in it. Earlier versions included a
  developer-provided key that gave you 24 hours before you had to add
  your own; that was withdrawn in September 2026, because a key inside
  an app can be read out of the file by anyone who has the file.
  You don't need a key to log common foods. To log from a photo or
  read harder meals, you add your own key, and the app shows you where
  to get a free one.

A consent screen explaining this appears the first time you tap
the microphone button; you must accept before any audio capture or
network call happens. You can re-show it any time via
**Settings → Voice meal logging → Reset**.

Photo logging has its own separate consent screen, shown the first
time you tap the camera button and before any photo is taken or
sent. It is deliberately not the same acceptance as the voice one,
because voice logging sends the AI only your words, while photo logging
sends it the picture itself. You can re-read it,
or make it appear again, under
**Settings → Photo meal logging**. On iPhone the system
camera and photo-library prompts carry the same explanation.

Photo logging only runs when you tap the camera button. If you never
tap it, no photo is ever taken or sent.

If you'd rather not have these descriptions or photos leave your
device, you can avoid voice, text and photo logging entirely.
Photo logging only runs when you tap the camera button, and you can
log meals manually through the "Saved meals" flow, which performs no
network calls.

One thing that is not meal logging, for completeness. If you have
saved a key, the app asks that provider **which models it currently
offers**, at most once a day. This is how it notices that a provider
has retired a model the app still lists — that has happened more than
once, and in one case photo logging stopped working on a provider for
a month before anyone spotted it. The request carries nothing but the
key itself, for authentication: no meal text, no photo, no profile
data, nothing from your local database. It runs only while crash
reporting is enabled (Section 3), because its only purpose is to tell
the developer that something needs fixing — so switching that off in
**Settings → Privacy & data** stops it, and removing your key stops it
too.

There is also a button you can press yourself: **Settings → AI
features → Test AI connection**. It asks each provider you have a key
for to estimate the calories in "one large egg" and shows you what
came back, so you can tell which provider is at fault when logging
stops working. It sends that fixed phrase and your key, and nothing
else — no meal text, no photo, no profile data, nothing from your
local database. It runs only when you tap the button.

### 2. Optional support links

The "Support development" buttons in Settings open the system
browser to either Ko-fi or GitHub Sponsors. No payment data
passes through the app — the browser handles everything.
Reviewing each service's privacy policy is the responsibility
of those services:

- [Ko-fi Privacy Policy](https://more.ko-fi.com/privacy)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

### 3. Crash reports and in-app feedback — Sentry (opt-out)

The app sends three kinds of data to [Sentry](https://sentry.io).
The two automatic kinds are governed by the crash-reporting toggle in
**Settings → Privacy & data**. The feedback forms are submissions you
initiate yourself, and are described separately below.

**Automatic crash reports.** If the app encounters an unhandled
error (a "crash"), it sends a report so I can see that something
broke and fix it.

- **Sent**: stack trace, error message, app version, Android
  version, device model, locale, and the route (screen) where
  the error occurred.
- **Not sent**: meal text, food names, weights, body
  measurements, sleep data, step counts, photos, profile info,
  API keys, or anything else from your local data. The SDK is
  configured with `sendDefaultPii: false` and user-input
  breadcrumbs are dropped before transmission.

**Automatic AI-model reports.** When an AI provider refuses a
model the app asked for — usually because the provider has retired
it — the app reports that, so it can be corrected rather than
falling back to a slower model forever. Governed by the same
toggle as crash reports.

- **Sent**: which provider (Google, Groq or Mistral), the name of
  the model, and the provider's own error message about that
  model, plus the same environment metadata as a crash report.
- **Not sent**: your API key, the request URL (Google's carries
  the key in it), your meal text or photo, or anything else from
  your local data.

**Voluntary feedback.** Settings → Feedback offers three ways
to reach me; two of them send data to Sentry.

- **"Report a bug" / "Suggest a feature"** open a short in-app
  form. When you type a message and tap send, the **message
  text and your reply-to email address** — plus the same
  environment metadata as a crash report (app version, Android
  version, device model, route) — are sent to Sentry. The email
  is required so I can reply to your report; it is used only for
  that. These two work whether or not crash reporting is enabled,
  because each is an explicit submission you initiate.
- **"Open in-app feedback form"** is Sentry's own feedback
  widget. It sends **the free-text message you write and your
  reply-to email address** (plus the same environment metadata).
  Its name field is turned off. This button is hidden when crash
  reporting is turned off.

**Your reply-to email is the only identifying detail any of these
collect**, it's used solely to respond to your feedback, and it's
remembered on your device (in secure storage, never in backups)
only so you don't have to retype it. **No name is collected, and
screenshots are never sent** — the widget's screen-capture option
is disabled because your screens can contain weights, body
measurements, and other private health data.

**Receiver for crash reports and both Sentry feedback paths
above**: Sentry. Subject to [Sentry's Privacy Policy](https://sentry.io/privacy/).

**How to disable**: Settings → About & Legal → toggle "Send
crash reports" off. This stops automatic crash reports and hides
the "Open in-app feedback form" widget, and takes effect
immediately (no app restart required). Note that "Report a bug"
and "Suggest a feature" still send your message to Sentry when
you choose to use them — turning the toggle off does not disable
those, since each is an explicit action you take.

A third feedback option, **"Contact developer"**, opens your
phone's mail app with a pre-filled email to the developer. It
never touches Sentry and is always available, even with crash
reporting off.

### 4. Email backup — Resend (only if you set it up)

E-HT can email your backup file to you, so a copy exists somewhere
other than your phone. This is **off unless you set it up** under
**Settings → Backup → Email backup**, which needs your own Resend API
key and the email address to send to.

Once set up, it sends when you tap the send button, and after each
scheduled backup.

- **Sent**: your full backup file (the same JSON as **Export all
  data**: profile, weights, measurements, meals, workouts, daily
  summaries, sleep and steps), attached to an email. The file
  includes smaller copies of your progress photos (unless they make it
  too big to email). API keys and other credentials are never included.
- **Receiver**: [Resend](https://resend.com), a mail-delivery service,
  which delivers it to the address you entered. The email passes
  through Resend's systems and is then held by your own email
  provider. Subject to [Resend's Privacy Policy](https://resend.com/legal/privacy-policy).
- **Not sent to the developer.** The developer never receives or sees
  your backups.
- **How to stop**: remove your Resend key or the email address in
  **Settings → Backup → Email backup**. Emails already sent stay in
  your inbox until you delete them.

---

### 5. Update check (on unless you turn it off)

E-HT can tell you when a new version is out.

- **If you installed E-HT from the download page**: about once a day,
  or each time you open E-HT if you get bleeding edge builds,
  E-HT asks GitHub, the site that hosts the download page, which version
  is the newest.
  - **Sent**: an ordinary web request for that public page, from your
    phone's internet (IP) address, the same as visiting any website.
    Nothing about you goes with it: no account, no ID, no settings, and
    nothing you have logged.
  - **Receiver**: [GitHub](https://github.com). Subject to
    [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
  - **Not sent to the developer.** The developer cannot see who checked.
  - If a newer version is out, tapping **Update** opens the download in
    your browser. Nothing installs until you open the file.
- **If you installed E-HT from Google Play**: Google Play does the
  checking, through the Play Store app already on your phone, the same
  way it handles any app update. E-HT sends nothing of its own.
- **On iPhone**: about once a day, E-HT asks Apple's public App Store
  lookup which version of E-HT is the newest.
  - **Sent**: an ordinary web request naming E-HT, from your phone's
    internet (IP) address. Nothing about you goes with it: no account,
    no ID, no settings, and nothing you have logged.
  - **Receiver**: [Apple](https://www.apple.com). Subject to
    [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).
  - **Not sent to the developer.** If a newer version is out, tapping
    **Update** opens E-HT's App Store page.
- **How to stop**: turn off **Settings → About & Legal → Check for
  updates**. E-HT then never checks.

### 6. Leaderboards (only if you turn them on)

Leaderboards let a small group of friends who invited each other see
how often each of you hits your own goal. They are **off unless you
turn them on** under **Settings → Leaderboards**. Until you do, E-HT
sends nothing to the leaderboard server, not even a check that it is
there. Everything else in E-HT works the same whether or not you use
them.

Turning leaderboards on shows a screen that lists everything below
first. Nothing is sent until you tap **I agree**. Agreeing shares all
of it: you can't pick only some of it, and there are no separate
switches for each part. To stop sharing, turn leaderboards off.

**Sent once you agree:**

- A **display name** you type. It does not have to be your real name.
- For each finished day in the last 35 days: its **date**, whether it
  was a **win, a loss or neither** (judged against your own goal), and
  whether you marked it **not tracked**.
- Your **current streak**, and the E-HT version number.
- **Weight progress**: how far you are from your starting weight to
  your goal, as a whole percent; the weight you have lost as a percent
  of your starting weight (each week counts for at most 1 percent); and
  a crown when E-HT's body-fat estimate from measurements in the last
  30 days is in a set range (6 to 14 percent for men, 14 to 21 percent
  for women). Never your weight, goal weight, body fat or
  measurements, although a crown does say your estimate is in that
  range.
- **Activity calories**: for each finished day in the last 35, the
  calories burned by your steps and workouts, as one number. Never
  your step count, what you ate, or the calories you burn at rest.
- **Workouts and skill level**: for each finished day in the last 35,
  how many workouts you logged that day, and your skill tree level.
  Never what the workouts were.
- **Deficit**: for each finished day you logged food, the gap between
  what you burned and what you ate, as a percent of what you burned
  (from minus 50 to 50). Your groups see the month's average. Never the
  calories themselves.
- **Audit counts**: counts from your Audit for the last 30 days (for
  example 24 of 30 days logged, days on target, protein days, weeks
  with 3 workouts, weeks weighed in) and your activity score as a
  percent. Never a grade, and never the calories or grams behind them.
- **Lifts**, if the lifts tracker is on: your latest estimated one-rep
  max for bench, squat and deadlift and their total, both as the weight
  and as a pound-for-pound score (DOTS) with E-HT's strength level.
  Overhead press and row are sent as the weight only. A lift not logged
  for 180 days is left out. Your bodyweight and sex are never sent,
  **but because your lifts go as both the weight and the
  pound-for-pound score, people in your groups can work out your
  bodyweight to within about a kilogram (about 2 pounds), and see when
  it changes.** The consent screen says this in bold before you agree.
  If the lifts tracker is off, no lifts are sent, and any sent earlier
  come off the boards.
- **Sleep**: for each night in the last 35 days that E-HT has sleep
  for, how long you slept, in minutes. Never the times you went to bed
  or woke up, your sleep stages, or where the sleep came from.
- The **names of groups** you create, and any **reports** you send
  about a name.

Only the members of your groups see these, as a board figure (a total,
an average or a latest value), never as a list of your days.

**Health Connect.** Some of this uses Health Connect, and the consent
screen names it. Whether a day is a win or a loss, your activity
calories, your deficit and the Audit's on-target and activity counts
are partly calculated from the calories you burned through your steps,
and your steps can come from Health Connect. Workouts and meals you
bring in from other apps through Health Connect count the same as ones
you type, so they also change those numbers and how many workouts you
logged each day. Your step count itself is never sent. **Your sleep can come from Health Connect**: if it does,
how long you slept each night is Health Connect data when E-HT sends
it. These are
the only Health Connect values that go to the leaderboard server as
they are, not calculated into something else.

**Each time you agree, everything is turned on.** That is when you
first turn leaderboards on, when you get your account back on a new
phone with your recovery code or a backup, and when you agree again after the
leaderboard terms change (E-HT shows the screen again and sends
nothing new until you agree). There is no way to keep leaderboards on
and stop sharing one part. The only way to stop sharing is to turn
leaderboards off, which deletes your account and everything it held
from the live server at once (copies can stay in the server's backups,
as below).

**Never sent:** your weight, body measurements, body-fat percentage,
the calories you ate, step counts, the times you went to bed or woke
up, sleep stages, meals, photos, goal type, goal weight,
date of birth, sex, height, your bodyweight (though your groups can
work it out from your lifts, as above), water, heart rate or any of the
other health readings, or any other Health Connect value.

- **Who runs it**: the leaderboard server is run for E-HT by **Josh
  Gee**, at `externalhypothalamus-lb.com`. Everything sent to it passes
  through **Cloudflare**, which provides the connection to the server.
  Like any website, the server and Cloudflare see your phone's internet
  (IP) address when E-HT connects. It is not saved in your leaderboard
  account.
- **Who can see it**: only the members of groups you are in. They see
  your display name, your streak, and how many win days and logged days
  you had over the last 7 and last 30 days, plus the board figures for
  everything else listed above. There is no public list.
- **Your account**: turning leaderboards on creates a leaderboard
  account with no email, password or real name. Its sign-in key and its
  **recovery code** stay in your phone's secure storage. The sign-in key
  is never put in backups or sent anywhere else. The recovery code is
  also written into your backups (Section 4). Restoring a backup made
  while leaderboards were on turns them back on, and E-HT says so before
  you confirm. If the leaderboard terms have changed since you agreed,
  E-HT shows them and sends nothing until you agree. You can
  see the code any time in **Settings → Leaderboards → Show my recovery
  code**. Save a copy
  somewhere else too: on a new phone it gets your account back (and the
  old phone is signed out), and it is what the delete page asks for.
  Without it, a new phone means a new account, and you join your groups
  again by invite. Turning leaderboards off, or being signed out,
  removes the code from the phone.
- **How long it is kept**: day results, and the other daily and
  weekly figures, are deleted after **90 days**. A latest
  value (goal progress, weight lost, crown, skill level, Audit, lifts)
  not refreshed for 90 days is cleared. An account that is not used for
  **180 days** is deleted, with everything in it. Reports are deleted
  after 90 days.
- **Backups**: the server is backed up. When your account is deleted it
  leaves the live server at once, but copies can stay in the server's
  backups for **up to about 12 months** before they are gone. They are
  not used for anything except restoring the server after a failure.
- **Security**: everything is **encrypted in transit and at rest**:
  on the way to the server (HTTPS), and where it is stored, on the
  server and in its backups. On the server, the sign-in key and the
  recovery code are stored only in a scrambled (hashed) form that cannot be turned back
  into the code. Nobody looks at the values: there is no admin view,
  and the server's logs carry counts only.
- **Never sold, never used for ads.** Leaderboard data is used only to
  show your groups' boards, not for analytics or anything else.
- **How to turn it off**: turn leaderboards off in **Settings →
  Leaderboards**. That deletes your leaderboard account and everything
  it held on the live server right away. Groups you created pass to
  their longest-standing member, or are removed if you were the only
  one.
- **If you no longer have E-HT or the phone**: go to
  `https://api.externalhypothalamus-lb.com/delete` and enter your
  recovery code. That deletes your account the same way.

---

## Health Connect

The app can optionally use Health Connect for steps, sleep, weight
and body fat, workouts, meals and other health readings. Each is
entirely optional — the app works without any of them:

- **Steps** — granted from **Settings → Permissions → Health
  Connect · Steps**. Used to display your daily step count, compute
  your expended calories, and detect drops in your activity over
  time. When granted, Health Connect (which aggregates steps from
  Samsung Health, wearables, and other fitness apps) becomes the
  step source in preference to your phone's built-in sensor.
- **Sleep (SleepSession)** — requested when you enable the optional
  **Sleep shield** feature. Used to display your nightly sleep
  duration and warn you when sleep is short during a calorie
  deficit.
- **Weight and body fat** — requested when you tap **Connect** in
  **Settings → Health Connect**, or **Fill in from Health Connect**
  when you first set up the app. E-HT **reads** your weight and body
  fat (for example from a smart scale that syncs to Samsung Health),
  so you don't have to type them, and can **write** the weigh-ins you
  type into E-HT back to Health Connect so your other apps see them.
  Each side has its own switch, and both can be turned off.
- **Workouts, meals, measurements and other health readings** —
  requested in the same Health Connect screen as weight, where you
  choose what to allow. Each has its own switch in **Settings →
  Permissions**, under Health Connect:
  - **Workouts from other apps**: workouts recorded by other apps (for
    example a run from a watch) are copied into E-HT's workout log, so
    E-HT counts their calories. You can edit or delete them in E-HT;
    a deleted one is not brought in again.
  - **Meals from other apps**: off unless you turn it on. Meals logged
    in other apps are copied into E-HT's food log. A meal you log in
    both places counts twice.
  - **Water, heart rate and other health data**: water, resting heart
    rate, blood pressure, blood glucose, blood oxygen, breathing
    rate, body water, lean mass, active calories, resting metabolic rate and height are copied
    into E-HT to show you. They never change E-HT's calorie numbers.
    Height is also used to fill in your profile when it is empty.
  - **My meals** and **My workouts** (sending): each meal and workout
    you log in E-HT (name, time, calories, protein, carbs and fat; the
    workout's type, start and end, and the calories E-HT credits it) is
    written to Health Connect, and changed or removed there when you
    edit or delete it in E-HT.
  - **My weight and measurements** (sending) also writes your height
    and the body fat E-HT works out from your tape measurements, and
    removes that body fat when you delete the tape entry in E-HT.

**On iPhone, Apple Health.** E-HT uses Apple Health (HealthKit) only
if you tap **Connect** in **Settings → Permissions**, **Turn on
Apple Health** in the steps card, **Connect sleep data**, or **Fill in
from Apple Health** when you first set up the app. Apple's Health
sheet then lets you choose, type by type, what E-HT may use:

- **Read:** weight and body fat; steps (from your iPhone and an Apple
  Watch or other apps, used as your step count in place of the phone's
  own counter); sleep (for the Sleep shield); workouts from other apps;
  meals from other apps (calories, protein, carbs and fat; off in E-HT
  unless you turn it on); and water, resting heart rate, heart rate
  variability, VO2 max, blood pressure, blood glucose, blood oxygen,
  breathing rate, lean body mass, active and resting calories and
  height, which are only shown to you.
- **Write:** the weigh-ins, meals, workouts (with the calories E-HT
  credits them, only if you let E-HT write active energy), height,
  tape-measure body fat and waist you enter in
  E-HT, changed or removed in Apple Health when you edit or delete
  them in E-HT.

Each part has its own switch in E-HT, and you can change what E-HT
may read or write at any time in the Health app or in your iPhone's
Settings → Health. Everything this section says about Health Connect
below applies to Apple Health in the same way: it is read and used on
your phone, never sent to the developer or any server (apart from
your own email backup, if you set one up), never sent to the
leaderboard server, and never used for advertising. What E-HT wrote
to Apple Health stays there until you delete it in the Health app or
in E-HT.

Health Connect data is read directly from Health Connect on your
phone and used on your phone. Writing a weigh-in to Health Connect
also happens on your phone. The app **never** sends a Health
Connect value (a step count, a sleep record, a weight, a body fat
reading, a workout, a meal or another health reading) to the developer or any server, with two exceptions you
choose yourself: your own backup, and how long you slept each night
if you turn on leaderboards. If you set up email backup (Section 4),
the backup file includes your step, sleep, weight and body fat
history, and the workouts, meals and health readings brought in, and is
emailed to the address you chose. Weight and body fat
are never sent to the leaderboard server.

If you turn on leaderboards (Section 6) and agree to its consent
screen, which names Health Connect, E-HT sends each day's win or loss,
your activity calories, your deficit and some Audit counts, and these
can depend on your Health Connect steps and on workouts and meals
brought in from Health Connect. It also sends how long you
slept each night, which can come from Health Connect. Step counts and
the times you went to bed or woke up are never sent. Leaderboards share all of this or
nothing, so the only way to stop it is to turn leaderboards off.
Section 6 explains exactly what is sent.

Health Connect data the app has copied into its local database
(your step, sleep, weight and body fat history, and the workouts,
meals and health readings brought in) is deleted when you uninstall
the app, the same as all other local data. Weigh-ins, meals, workouts,
height and body fat E-HT wrote to Health Connect stay there until you
delete them in Health Connect. You can revoke any Health Connect permission at any time
through the Health Connect section of your phone's settings; revoking
simply stops new reads (or writes) and the affected feature falls
back to its non-Health-Connect behavior (phone step sensor;
motion-inferred sleep; typing your weight).

---

## Sensitive permissions and what they're for

| Permission | Why the app needs it |
|---|---|
| **Microphone** (`RECORD_AUDIO`) | Voice logging. The phone's own speech recognizer turns your voice into text, on the phone or on Google's or Apple's servers (see Section 1). The app never saves the audio. |
| **Camera** | Two separate features. Progress photos are stored in the app's private folder and in the backups you make, and leave your phone only if you email or share a backup. Meal photos, if you use photo meal logging, are sent to your configured AI provider to identify the food (see Section 1), and are kept only if you choose Save photo for later. |
| **Notifications** (`POST_NOTIFICATIONS`) | Optional meal-logging reminders and weekly backup reminders. |
| **Activity recognition** (`ACTIVITY_RECOGNITION`) | Reading the phone's hardware step counter. |
| **Health Connect** (`health.READ_STEPS`, `health.READ_SLEEP`, `health.READ_WEIGHT`, `health.READ_BODY_FAT`, `health.WRITE_WEIGHT`, `health.WRITE_BODY_FAT`, `health.READ_HEIGHT`, `health.WRITE_HEIGHT`, `health.READ_EXERCISE`, `health.WRITE_EXERCISE`, `health.READ_ACTIVE_CALORIES_BURNED`, `health.WRITE_ACTIVE_CALORIES_BURNED`, `health.READ_NUTRITION`, `health.WRITE_NUTRITION`, `health.READ_HYDRATION`, `health.READ_RESTING_HEART_RATE`, `health.READ_BLOOD_PRESSURE`, `health.READ_BLOOD_GLUCOSE`, `health.READ_OXYGEN_SATURATION`, `health.READ_RESPIRATORY_RATE`, `health.READ_BODY_WATER_MASS`, `health.READ_LEAN_BODY_MASS`, `health.READ_BASAL_METABOLIC_RATE`) | Pulling step and sleep data when you enable the Sleep shield; reading weight and body fat, and writing the weigh-ins you type, when you connect Health Connect; bringing in and sending workouts and meals, sending height and tape body fat, and bringing in the other health readings, each behind its own switch. |
| **Apple Health** (iPhone: read weight, body fat, steps, sleep, workouts, meals, water, heart and the other readings listed above; write weight, meals, workouts, active calories, height, body fat and waist) | Reading and writing what the Health Connect section above lists for Apple Health, each behind its own switch, when you connect Apple Health. |
| **Exact alarms** (`SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`) | Scheduling the optional blocking meal alarm at a specific time. |

You can revoke any of these in Android Settings → Apps → E-HT
Weight Loss → Permissions at any time. Features that depend on
revoked permissions will stop working but the app itself will
continue to run.

---

## Storage and security

- **At rest** — Data is stored in the app's private SQLite database,
  encrypted automatically by Android's file-based encryption.
- **Credentials** — Any API keys you enter in Settings (Google,
  Groq, Mistral, Resend, backup email) are stored in
  `expo-secure-store`, which uses Android's Keystore. Other apps
  cannot read them.
- **In transit** — Every network request the app makes, to any AI
  provider, to Sentry, to Resend or to the leaderboard server, uses
  HTTPS.
- **Code obfuscation** — The shipped APK is minified and
  obfuscated with ProGuard / R8 so that on-device class names
  and string literals don't reveal internal app structure.

---

## Children

The app is designed for adults. It is not directed at children
under 13 and does not knowingly collect data from anyone under
13. If you believe a child under 13 has used the app and stored
data, uninstall the app from that device to remove all data.

---

## Deleting your data

This section is for **E-HT Weight Loss** (Android). E-HT has no
accounts, unless you turn on leaderboards, and keeps your data on your
phone, so most of it is yours to delete directly.

**To delete what E-HT stores on your phone:** uninstall E-HT. That
removes everything it stored: profile, weights, measurements, meals,
workouts, sleep and step history, progress photos, settings and saved
keys. To delete single entries instead, use each one's own screen.

**To delete crash reports and feedback you sent (Sentry):** email
**externalhypothalamus@gmail.com** with the subject "Delete my E-HT
data". Include the reply-to email address you used on any feedback, so
it can be found. It is deleted within 30 days and you get a reply when
it is done. If you do nothing, crash reports and feedback are deleted
automatically after 90 days.

**To delete your leaderboard account (only if you turned leaderboards
on):** turn leaderboards off in **Settings → Leaderboards**. If you no
longer have E-HT or the phone, go to
`https://api.externalhypothalamus-lb.com/delete` and enter your
recovery code. Either way the account leaves the live server at once;
copies can stay in the server's backups for up to about 12 months
(Section 6).

**What the developer cannot delete for you:**

- **Meal text, workout text and meal photos** you sent to your AI provider (Google,
  Groq or Mistral) are held under that provider's own policy, with your
  own key. The developer never receives them. Ask the provider.
- **Emailed backups** (Section 4) are in your own inbox. Delete them
  there. Resend keeps delivery records under its own policy.

Nothing else about you is kept anywhere.

---

## Your rights and choices

- **Access** — All of your data lives on your device. You can
  view, export, or delete it through the app's own UI. There is
  no separate database to request access to, unless you turn on
  leaderboards: the server then holds only what Section 6 lists.
- **Export** — Settings → "Export all data" produces a JSON file
  containing every row the app has stored.
- **Delete** — See "Deleting your data" above. Uninstalling removes every byte the app
  has stored on your phone. You can also delete individual
  entries (weights, meals, workouts, photos) through their
  respective screens.
- **Revoke consent** — Settings → Voice meal logging → Reset
  re-shows the consent screen the next time you tap the
  microphone. To stop sending anything to an AI provider, avoid
  voice, text and photo logging, or remove your AI key.
- **Opt out of optional features** — Voice meal logging, text
  meal logging, photo meal logging (used only when you tap the camera button),
  Health Connect (steps, sleep, weight and body fat, workouts, meals and other readings), Apple Health (steps, sleep, weight and body fat, workouts, meals and other readings), email backup, leaderboards,
  and notifications are all individually optional. The app remains functional with all
  of them disabled. Leaderboards themselves are all or nothing: turning
  them on shares everything Section 6 lists, and turning them off stops
  all of it.

---

## What this app does NOT do

- ❌ Send your weight, body measurements, sleep, steps, progress
  photos, or any health metric to any third party, except inside a
  backup you choose to email to yourself (Section 4). Leaderboards
  (Section 6) send only a win, loss or neither for each day, your
  streak, and the figures Section 6 lists (percentages, counts, totals,
  averages and lift estimates, never your weight or step counts). (Meal
  and workout descriptions, and meal photos if you use photo logging,
  do go to an AI provider you have added a key for. That is Section 1 above.)
- ❌ Show advertising
- ❌ Track you across apps or websites
- ❌ Use cookies or device-tracking identifiers
- ❌ Share or sell any data with anyone (crash reports and
  in-app feedback under Section 3 above are exceptions; crash
  reporting is opt-out in Settings. Leaderboards, if you turn them
  on, show your daily results to your groups, Section 6)
- ❌ Operate any server collecting user data, unless you turn on
  leaderboards (Section 6), which receive only what that section lists
- ❌ Require account signup (a leaderboard account is made only if you
  turn on leaderboards, and has no email, password or real name)
- ❌ Sync your data to the cloud (emailing a backup to yourself,
  Section 4, is a copy you choose to send, not a sync; leaderboards,
  Section 6, send only a daily summary and the figures Section 6
  lists, not your log)

---

## Changes to this policy

If this policy changes in any material way, the "Last updated"
date above will change and the app will display a notice on
next launch. Continued use after the notice constitutes
acceptance of the updated policy. The full revision history is
visible on GitHub in the commit log of this file.

---

## Contact

Questions, concerns, or data-deletion requests beyond uninstalling
the app: **externalhypothalamus@gmail.com**

This app is built by an individual developer, not a company.
There is no support team — emails go directly to the developer.
