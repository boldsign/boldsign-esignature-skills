# Preview template

Show this before every send. Build it from `get_template_properties` and the details the user confirmed. Leave out rows that do not apply, but never leave out the signers or the "not sent yet" line.

```
Ready to send: nothing has been sent yet.

Document:   Mutual NDA - Acme Corp
Template:   "Mutual NDA"
Added file: https://example.com/annex-a.pdf   (only if the user gave a public link)

Signers
  1. Priya Raman   priya@acme.com   Role: Disclosing Party   Verification: Email OTP
  2. Arun Kumar    arun@acme.com    Role: Receiving Party    Verification: none

Signing order:  Yes, in the order above, as set in the template (or: No, everyone can sign at once)
Reassign:       Signers can reassign (from the template)
CC:             legal@acme.com
Message:        "Please review and sign by Friday."
Expires in:     30 days (or: template default)
Reminders:      Every 3 days, up to 3 times (or: account default)
Prefilled:      Company name = "Acme Corp"

Send this to Priya Raman (priya@acme.com) and Arun Kumar (arun@acme.com) now?
```

## Rules for the question

- Name every signer and their email in the question itself.
- Ask one question only. Do not bundle optional upsells into it.
- If the user replies with a change, apply it and show the full preview again before asking.
- What you send must match this preview exactly. Anything not shown here is not sent.
- Signing order and reassign come from the template. Show them, and pass them on the send, even when the user did not mention them.
- If a role has a saved default signer the user did not name, ask before using it. Do not list it as a signer until the user confirms.
