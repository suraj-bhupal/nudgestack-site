# Verification codes (OTP)

NudgeStack generates the code, sends it on WhatsApp, expires it and checks it. Your backend never sees the code.

## Flow

1. `verifications.create({ phone_number, sender_id?, language?, code_length? })` → `Verification` (`ver_…`). One live code per phone: a new create cancels the previous pending one.
2. Check `delivery.status` (`accepted`, `sent`, `delivered`, `read`, `failed`, …). `failed` carries `delivery.error.code` + `detail`.
3. The customer types the code into your app; your backend calls `verifications.check(id, { code })` → `result: "approved" | "incorrect"`, and `verification.check_attempts_remaining`.
4. Resend: `verifications.resend(id)` from `next_resend_at` while `sends_remaining > 0`. Early → `verification_resend_too_soon` (`LimitError`).
5. Status: `pending → approved | expired | failed | canceled`. `approved` is single use.

## Options

- `language`: one of the Sender's ready languages (`senders.get(id).languages`), e.g. `hi`; default: the Sender's first.
- `code_length`: 4–8, default 6.
- `sender_id`: omit to use the Business's oldest ready Sender. No ready Sender → `no_ready_sender`.

## Lookups

- `verifications.get(id)`: latest status and delivery.
- `verifications.list({ phone_number, status, sender_id, created_after, created_before })`: newest first, cursor paging (`for await`).

## Android autofill

`otpAutofill.update({ android_apps, zero_tap_terms_accepted })` enables one-tap / zero-tap autofill with Meta's OTP Android SDK in your app. iPhones offer WhatsApp codes on the keyboard without setup.

## Do not

- Do not generate or store codes yourself, or send codes with `messages.send`.
- Do not retry `check` with the same code after `incorrect`: each call uses an attempt.
- Do not call NudgeStack from the mobile app: your backend calls it.
