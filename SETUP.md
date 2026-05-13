# Twilio Setup Guide

This guide walks through everything needed to get SMS and WhatsApp alerts working in DriveSafe.

---

## Step 1: Create a Twilio Account

1. Go to [twilio.com](https://www.twilio.com) and sign up for a free account
2. Verify your email address and phone number
3. Complete the onboarding questions (select "SMS" and "Personal" if prompted)

---

## Step 2: Get Your Credentials

From the [Twilio Console](https://console.twilio.com):

- **Account SID** — shown on the dashboard, starts with `AC`
- **Auth Token** — shown below the SID, click the eye icon to reveal it

Enter both of these into the DriveSafe credentials panel.

---

## Step 3: Get a Twilio Phone Number

1. In the console, go to **Phone Numbers > Manage > Buy a number**
2. Select a number with SMS capability
3. Free trial accounts include one number and a small credit balance

This number goes in the **From** field in DriveSafe (format: `+14155550000`).

The **To** field should be your own phone number or the fleet manager's number that will receive alerts.

---

## Step 4: SMS (No Extra Configuration)

SMS works immediately with any Twilio number. Just enter:

- Account SID
- Auth Token
- From: your Twilio number (`+1XXXXXXXXXX`)
- To: recipient number (`+91XXXXXXXXXX`)

Select **SMS** in the alert channel selector and start monitoring.

---

## Step 5: WhatsApp (Sandbox for Testing)

Twilio provides a shared WhatsApp Sandbox for development and testing.

### One-time setup per recipient phone:

1. Open WhatsApp on the recipient's phone
2. Send the message: `join <your-sandbox-keyword>` to `+14155238886`
   - Your sandbox keyword is shown at [console.twilio.com/develop/sms/try-it-out/whatsapp-learn](https://console.twilio.com/develop/sms/try-it-out/whatsapp-learn)
3. You will receive a confirmation reply

### In DriveSafe:

- From: `whatsapp:+14155238886`
- To: `whatsapp:+<recipient number with country code>`

Select **WhatsApp** in the alert channel selector.

Note: The sandbox session expires after 72 hours of inactivity. The recipient must re-join if this happens.

---

## Step 6: WhatsApp (Production)

For deployment in a fleet or commercial context:

1. Apply for a [Twilio WhatsApp Business number](https://www.twilio.com/whatsapp)
2. Complete Meta's WhatsApp Business verification process
3. Once approved, use your dedicated WhatsApp Business number as the From address
4. No sandbox join step is needed for recipients

---

## Step 7: Both Channels Simultaneously

Select **Both** in the alert channel selector. DriveSafe will send one SMS and one WhatsApp message for each fatigue alert. Ensure both From and To fields are set correctly for WhatsApp (with the `whatsapp:` prefix if using the sandbox).

---

## Troubleshooting

**"SMS failed" in the session log**
- Verify Account SID and Auth Token are correct (no extra spaces)
- Confirm your Twilio trial credit has not been exhausted
- Check that the To number is verified in your Twilio trial account (trial accounts can only send to verified numbers)

**WhatsApp message not received**
- Confirm the recipient completed the sandbox join step within the last 72 hours
- Verify the From address is exactly `whatsapp:+14155238886`
- Verify the To address is formatted as `whatsapp:+<full international number>`

**CORS error in browser console**
- This can occur if running the file via `file://` instead of a local HTTP server
- Use `python3 -m http.server 8080` or `npx serve .` and access via `localhost`

**No camera feed**
- Ensure the browser has camera permission granted
- Check that no other application is using the camera
- On macOS, check System Settings > Privacy > Camera
