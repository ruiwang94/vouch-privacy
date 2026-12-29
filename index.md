---
layout: default
title: Privacy Policy
---

# Vouch - Privacy Policy

Last updated: 30 December 2026

Vouch is an Android app that turns the payment alerts your phone already receives into a record of your own spending.
This policy explains what Vouch does with your information, in plain words.

The short version: **Vouch has no server, no account, and no internet access.**
What it reads and stores stays on your phone unless you send it out or turn on the nightly export.

Vouch is made by Wang Rui, an individual developer in Singapore.
For any question about privacy, or to ask about anything in this policy, write to vouch.app.sg@gmail.com.

## What Vouch reads

Vouch uses Android's **notification access** permission.
You grant it yourself, in Android's settings, and you can take it away at any time.

Notification access is all or nothing.
Android has no way for an app to ask only for your bank's notifications.
So for as long as the permission is granted, Vouch is handed **every notification your phone shows, from every app** - your bank, but also your messages, your email, your deliveries.

Vouch turns alerts into transactions only for a fixed list of banking and wallet apps.
That list is shown inside the app and in the Google Play listing, and every other notification is ignored for that purpose.

Vouch also reads four things you hand it deliberately:

- **Statement files you share into it** - PDF or CSV statements you have downloaded from your bank yourself.
- **Text you share into it** from another app, when you choose to.
- **A backup file you restore.**
- **The start of a file you pick for the nightly export**, to check that it does not replace something else.

Vouch has no access to your contacts, your photos, your location or your call history, and it can open a file only if you pick it or share it.
It cannot open your messaging apps or read your conversations - it is handed the notifications those apps post, in the same way it is handed every other notification, and nothing more.

## What Vouch stores, and where

Everything Vouch stores lives inside Vouch's own private storage on your phone.
Android keeps that storage isolated from other apps, and it sits behind your device's screen lock and encryption.
Vouch adds no encryption of its own, and the only copies outside your phone are files you save or share, and the nightly export if you turn it on.

Vouch stores:

- **A copy of each notification it is handed** - the app it came from, its title and its text. This includes notifications from apps that have nothing to do with money, because Vouch keeps the copy first and works out what it was afterwards.
- **The transactions it works out** - amount, date, merchant, category, and which of your accounts each belongs to.
- **The accounts, categories and merchant corrections you set up.**
- **The nightly export's setting**, if you turn it on - which file it updates and when it last did.

**Vouch deletes none of this on its own.** There is no expiry and no automatic clean-up. What Vouch has stored stays until you delete it or uninstall the app.

Vouch's data is excluded from Android's automatic cloud backup, so Android sends no copy of it to your Google Drive.

## How your transaction text is understood

The work of reading an alert and pulling out the amount, the merchant and the date is done by a language model that runs **on your phone**, inside Vouch.
Your transaction text is never sent anywhere to be processed.

The model itself is downloaded once, on first launch, and Google Play delivers it in the same way it delivers the app.

## When information leaves your phone

Vouch sends nothing on its own unless you turn on the nightly export.
It is off until you do.

**Nightly spending export.** If you turn it on, Vouch updates one file in your own Google Drive about once a day, in the background.
The file lists the last 13 months of payments and this month's: date, amount (also in the original currency), category, type, and whether you have confirmed each one.
Payments you have not confirmed yet are included, and rejected ones are not.
It names shops only.
A shop's name can be its owner's name.
Categories appear as you named them.
When Vouch cannot tell that a name is a shop, the file says "Not named".
It never holds alert text, account or card numbers, or balances.
If you pick a place Vouch cannot use, it removes the empty file that was just made there.

The Google Drive app does the uploading.
Vouch still has no internet access.
Google stores the file under its own privacy policy, and anyone you share it with can read it.
You can turn the export off at any time.
The file stays in your Google Drive until you delete it there.

There are three other ways to get information out, and you start each one yourself:

- **Backup.** You save a file holding everything Vouch has, to a location you choose. The file is plain readable text and is not encrypted, so look after it as you would a bank statement.
- **Share your transactions.** A file of your confirmed transactions, sent wherever you point it.
- **Diagnostic messages**, described below.

Payment alerts sometimes name other people - someone who paid you, for instance.
The nightly export never holds that text.
The other three can hold names, so it is worth reading anything through before you pass it on.

## Helping fix a problem

When something comes out wrong the only way I can look into it is if you show me.

You can send a diagnostic message from inside the app.
It opens your own messaging app with the text already written, so you see exactly what you are about to send and can edit or delete any part of it first.
Card and account numbers, balances, email addresses, phone numbers and postcodes are masked before you ever see it.
Names cannot be masked reliably by any automatic rule, so the message is yours to read before it goes.

No diagnostic message is sent automatically: you send each one yourself.
What you send me, I keep only for as long as it takes to look into the problem, and then delete.

## Crash reports

If Vouch crashes, Google Play may pass me a crash report: the technical details of what failed, along with your device model and Android version.
These come from Google, only from devices whose owners have turned on sharing usage and diagnostics data with Google, and they do not contain your transactions or your notification text.
Google's own privacy policy governs how Google handles them.

## What Vouch never does

- No account, no sign-in, no password.
- No connection to your bank. Nothing is linked, and there are no credentials to hand over.
- No advertising, no analytics, no tracking, and no third-party component that collects anything.
- Your information is never sold or rented, and I never receive it unless you send it to me.

## Your choices

- **Turn notification access off** at any time, in Android's settings. Vouch is handed nothing from that moment on. What it has already stored stays until you delete it. The nightly export, if it is on, keeps updating its file until you turn that off too.
- **Turn the nightly export off.**
- **Edit or reject any transaction** Vouch has produced.
- **Delete** accounts, categories and learned merchant corrections.
- **Delete the stored alerts, or everything**, from Settings. Deleting everything also turns the nightly export off. Its file stays in your Google Drive until you delete it there.
- **Uninstall Vouch.** That removes the app and everything it stored, permanently and completely. Files you saved elsewhere, including the nightly export, stay until you delete them.

Because I hold none of your spending record, there is nothing for me to look up, correct or delete on your behalf.
Every one of these is yours to do directly, in the app, in Android's settings, or in Google Drive.

## Children

Vouch is not directed at children, and is not intended for anyone under 18.

## Singapore

Singapore's Personal Data Protection Act gives you rights over personal data an organisation holds about you.
I hold no copy of yours, so for the spending record itself the answer to "what do you hold about me" is nothing.
If you turn on the nightly export, a copy is in your own Google Drive, which I cannot see.
There is nothing for me to look up, correct, hand over or lose.
That record is yours, and the app is where you read, correct and delete it.
A file you saved elsewhere, including the nightly export, you delete there.

There are two exceptions, both small, and you control both:

- **If you are one of the testers, I have your email address**, because that is how Google Play gives someone access to a test. It is used for that and nothing else.
- **If you send me a diagnostic message, I have what you chose to send**, until the problem has been looked into. Then I delete it.

Questions about either of those, about anything else in this policy, or about data protection generally, go to vouch.app.sg@gmail.com.
That address is also Vouch's data protection contact under the PDPA.

## Changes to this policy

The date at the top of this page says when it last changed.
The current version always lives at https://ruiwang94.github.io/vouch-privacy/.
The copy inside the app is the version that shipped with the build you have installed.

## Contact

Wang Rui, Singapore

vouch.app.sg@gmail.com
