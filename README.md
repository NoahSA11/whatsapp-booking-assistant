# WhatsApp booking assistant (demo build)

An n8n workflow that books appointments over WhatsApp for a sample business, Maple Paws Pet Grooming.

**Flow:** WhatsApp message → AI agent → check free slots → confirm with the customer → create booking → reply.

## Use it
1. Import `calls-and-bookings.json` into n8n.
2. Connect your own WhatsApp and Groq credentials.
3. Replace `YOUR_PHONE_NUMBER_ID` and `YOUR_OWNER_NUMBER`.
4. Build two tool workflows and select them in **Check availability** and **Create booking**.

## Not included
- The two tool workflows (availability lookup and booking storage), so this does not run as is.
- This cleaned copy has not been test-imported. It is shared to show how the assistant is built.
- Business details are written into the agent's prompt; changing `CONFIG` alone does not change them.

Built by Noah Adler, [Handled AI](https://handledai.ca).
