# Sojourn — Privacy Policy

**Last updated: 2026-05-31**
**Effective: at the date of first App Store publication**

Sojourn is a quiet space for remembering a beloved companion. We built it
with the strong belief that grief is private. This policy explains, in plain
language, what data Sojourn touches and what it does not.

If anything here is unclear or you have a question, contact us at
**sojournapp.help@gmail.com**.

---

## 1. The short version

- We do **not** require an account, login, or registration to use Sojourn.
- Your journal entries, photos, and memorial details are stored **on your
  device only**. They are not uploaded to our servers.
- If you choose to use the optional **AI text polish** feature, the text you
  ask to polish is sent — over an encrypted connection — to a Cloudflare
  Worker we operate, which forwards it to Google's Gemini API for polishing.
  We do not store the text after the polished version is returned.
- If you use the optional **voice input** feature, audio is processed by your
  device's built-in speech recognition (Apple on iOS). We never receive the
  audio.
- We do not sell or share any data with advertisers, brokers, or analytics
  providers. Sojourn contains no advertising and no third-party trackers.

---

## 2. What we collect, where it lives, and why

| Data | Where it is stored | Why |
|------|-------------------|-----|
| Your name (or chosen handle), your companion's name, type, and photo | Locally, in your device's app storage (localStorage in the Capacitor WebView) | To personalize your journey and memorial |
| Your journal entries, photo collages, drawings, memory jar items | Locally only | These are yours alone |
| Your 49-day journey progress (which days you completed, which letters you read) | Locally only | So the app remembers where you left off |
| Notification preferences | Locally only | To schedule local reminders on your device |
| Text you submit to "AI polish" | Sent in transit to Google Gemini via our Cloudflare Worker; not retained by us | To return a gently polished version of your writing |

We do **not** collect:

- Email address, phone number, or any account credentials
- Location (Sojourn uses approximate sunrise/sunset times based on your
  device's reported timezone — never your precise location)
- Contact list, calendar, or device identifiers
- Analytics or usage telemetry

---

## 3. Third-party services we rely on

We chose each of these carefully and limit them to what's strictly necessary.

**Google Gemini (AI text polish — optional)**
When you press the "polish" button, the text you wrote is sent to Google's
Gemini API by way of our Cloudflare Worker. Google processes the text to
return a polished version. See Google's API terms for their handling:
https://ai.google.dev/gemini-api/terms

If you never use the polish button, no text ever leaves your device for this
purpose.

**Cloudflare (request proxy)**
Cloudflare hosts the lightweight server that forwards your polish requests to
Gemini, holding our API key safely. Cloudflare may temporarily process
request metadata (IP address, timestamp) as part of operating their network.
See https://www.cloudflare.com/privacypolicy/.

**Apple — Speech Recognition (voice input — optional)**
On iOS, when you use the microphone button, Apple's on-device or cloud
speech recognition transcribes your voice into text. Sojourn never receives
the audio, only the transcribed text, which is then handled like anything
you would type.

**Apple — Push / Local Notifications**
Sojourn schedules local notifications through iOS. These are entirely on your
device. We do not run a push server and do not collect device tokens.

---

## 4. Children's privacy

Sojourn is intended for adults processing the loss of a companion animal. It
is not directed at children under 13. We do not knowingly collect any data
from children. If you believe a child has used Sojourn and you would like
their device's data removed, simply uninstall the app — there is nothing on
our servers to delete.

---

## 5. Your control over your data

- **All of your content lives on your device.** To delete it, uninstall
  Sojourn or use the "Reset and start over" recovery option inside the app.
  Reinstalling Sojourn after uninstall starts from a blank slate.
- **Export your journal at any time.** Profile → "Export your journal" creates
  a beautifully formatted document you can save or print.
- **Stop AI polish entirely** by simply not pressing the polish button. No
  configuration required.
- **Revoke microphone or photo permission** at any time in iOS Settings →
  Sojourn.

Because we do not store your content, we cannot recover data lost to an
uninstall, device loss, or accidental reset. Please export periodically.

---

## 6. Data retention

- Local data lives on your device until you remove it.
- We do not log or retain the content of polish requests after the response
  is returned. Cloudflare may retain access logs (IP, request time) for a
  short operational period; these contain no journal content.

---

## 7. Security

We follow industry standards for the small surface area we have:

- All network requests use HTTPS / TLS.
- Our Gemini API key is held only as an encrypted secret in Cloudflare's
  secret store. It is never embedded in the app.
- Your local storage is protected by the operating system's app sandbox.

No system is 100% secure. If you suspect a vulnerability, please email
**sojournapp.help@gmail.com**.

---

## 8. International users

Sojourn is operated from the United States. By using the app, you understand
that your polish requests (if you choose to use that feature) may be processed
by Google and Cloudflare infrastructure outside your country.

---

## 9. Future changes

If we ever add user accounts, cloud sync, or a real community feature, we will
update this policy before those features launch, and we will surface the
update to you inside the app. We will never retroactively expand how existing
local data is used without your explicit consent.

The current version of this policy lives at:
**https://sojourn.app/privacy** *(replace with the real URL where you host
this document before launch)*.

---

## 10. Contact

For privacy questions, security disclosures, and general support, email us at:

**sojournapp.help@gmail.com**
