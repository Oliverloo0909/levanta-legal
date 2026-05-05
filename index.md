# Privacy Policy for Levanta

**Effective date:** 5 May 2026
**Last updated:** 5 May 2026

Levanta ("we", "us", "the app") is an AI-powered personal training
app for iOS. This policy explains what data we collect, how we use
it, and the choices you have. We've kept it as plain as we can —
if anything's unclear, email us at the address at the bottom.

## 1. Information we collect

### 1.1 Information you give us during sign-up

We support three sign-in methods. The information we receive depends
on which you pick:

- **Sign in with Apple** — we receive an opaque Apple ID
  identifier. You can choose to share your real name and email
  address, or hide both. If you hide them, Apple gives us a
  relay email and an empty name.
- **Sign in with Google** — Google sends our authentication
  provider (Supabase) your name and email address. We do not
  receive any other Google profile data.
- **Email and password** — you provide an email address and pick
  a password. The password is hashed by Supabase and never visible
  to us.

In all cases we also store a **display name** (optional, used
inside the app, editable from your profile).

### 1.2 Information you provide during onboarding and use

To personalise your training programs we collect:

- **Body metrics:** height, weight, sex at birth (or "prefer not to
  say"), birth year (optional).
- **Training profile:** fitness goal (strength, hypertrophy, fat
  loss, general fitness), target timeframe in months, experience
  level, available equipment, days per week, preferred training
  style, any injuries or areas to avoid.
- **Workout activity:** programs you create or accept, scheduled
  sessions, completed sessions, sets logged (weight, reps, RPE),
  exercise notes, deload weeks.
- **Chat content:** the messages you send to the AI coach inside the
  app, including any context the app attaches (e.g. the program you
  are currently editing) so the AI can give relevant answers.

### 1.3 Information collected automatically

We do **not** use third-party analytics, advertising SDKs, or
behavioural trackers. We do not collect device identifiers (IDFA),
location, contacts, photos, or microphone data. The only automatic
information we receive is the standard request metadata your device
sends when calling our backend (IP address, request timestamp), used
solely to operate the service and not retained beyond a short
debugging window.

## 2. How your information is used

We use your information to:

- Run and personalise your training program.
- Power the AI coach so it can give answers that fit your profile,
  goals, and current program.
- Sync your data across your devices (only if you're signed in).
- Maintain and secure the service.

We do not sell your data. We do not share it for advertising. We do
not use it to train AI models.

## 3. Where your data is stored

### 3.1 On your device

Most of your data — programs, sessions, logged sets, custom
exercises, chat history — is stored locally on your iPhone in an
encrypted SQLite database. The app is "local-first": you can
view, log, and edit data offline, and changes are written to your
device first.

### 3.2 In the cloud (only if signed in)

If you are signed in, the app syncs your user-scoped data to our
secure backend hosted by **Supabase** (operated by Supabase Inc.).
Supabase handles user authentication and the cloud copy of your
training data. Their privacy practices are described at
<https://supabase.com/privacy>.

### 3.3 AI processing

When you chat with the AI coach, your message and limited context
about your current program are sent to **Google Gemini API**
(operated by Google LLC) via our backend proxy. We do not pay
Google to train models on your data, and per Google's API terms,
prompts sent through their paid API are not used for model
training. Google's API privacy terms are at
<https://ai.google.dev/gemini-api/terms>.

We do not send your authentication credentials, email address,
phone number, or any other identifying information to Google.

## 4. Third-party services we use

| Service          | Purpose                              | Provider's policy |
|------------------|--------------------------------------|-------------------|
| Supabase         | Authentication and cloud sync        | <https://supabase.com/privacy> |
| Google Gemini    | AI coach responses                   | <https://policies.google.com/privacy> |
| Google Sign-In   | Optional sign-in method (OAuth)      | <https://policies.google.com/privacy> |
| Apple App Store  | Distribution and Sign in with Apple  | <https://www.apple.com/legal/privacy/> |

We do not embed any other SDKs, analytics tools, ad networks, or
crash-reporting services in this build.

## 5. Your rights and choices

### 5.1 Access and export

You can view all of the data we hold about you directly inside the
app — there is no separate export portal because nothing is hidden
from you. If you'd like a machine-readable copy, email the address
below and we'll send one within 30 days.

### 5.2 Deleting your account

You can delete your account and all associated data at any time
from inside the app:

> Profile tab → scroll to bottom → "Delete account"

This action:

1. Permanently deletes your authentication record on Supabase.
2. Wipes the local database on your device.
3. Signs you out and returns you to the sign-in screen.

The action is irreversible and takes effect immediately. There is
no separate "soft delete" or grace period.

### 5.3 Sign in with Apple

If you signed in with Apple, you can also revoke the app's access
from iOS Settings → Apple ID → Sign in with Apple → Levanta. After
revoking, your local data remains until you sign back in or
delete the account.

### 5.4 Sign in with Google

If you signed in with Google, you can revoke the app's access at
<https://myaccount.google.com/permissions>. As with Apple, your
local data remains until you sign back in or delete the account.

## 6. Data retention

- **Active accounts:** we keep your data for as long as your
  account is open.
- **Deleted accounts:** all server-side data is removed immediately.
  Local copies on devices you have already signed out of will not
  contain your synced data.
- **Backend logs:** request logs (IP, timestamp, no message
  content) are retained for up to 14 days for debugging, then
  automatically purged.

## 7. Security

- Data in transit is encrypted using TLS.
- Data at rest on our backend is encrypted by Supabase.
- The local database on your device is stored in iOS app sandbox
  storage and is encrypted at rest by iOS Data Protection.

No system is perfectly secure. If you suspect a security issue
please contact us using the email below.

## 8. Children

Levanta is not directed to children under 13, and we do not
knowingly collect data from children under 13. If you believe a
child under 13 has provided us with information, please contact
us and we will delete it promptly.

## 9. International users

We operate from Singapore and our backend is hosted in regions
managed by Supabase. By using the app, you consent to processing
of your information in the regions where we and our service
providers operate.

## 10. Changes to this policy

If we make material changes we'll update this page and bump the
"Last updated" date at the top. Significant changes (e.g. a new
third-party service or the introduction of paid subscriptions)
will be announced in-app before they take effect.

## 11. Contact us

For privacy questions, data requests, or anything else covered
here, email **<oliverloo09@gmail.com>**.

— Oliver Loo, Levanta
