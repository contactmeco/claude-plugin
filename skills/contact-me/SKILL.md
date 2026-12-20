---
name: contact-me
description: Check a Contact Me handle, draft a personal contact page or digital business card, preview its design and give the owner a link to review it.
---

Use these tools when the person asks for a Contact Me page, card or handle. No Contact Me sign-in is needed to try them.

Use only details the person has chosen to share publicly. A name is enough to start. If a detail is unclear, leave it out or ask. Keep private messages, personal contact details and secret links out of drafts. Ask before including a LinkedIn profile because opening a draft can fill missing details. Set the assistant field to claude.

- For a handle check, use check_handle. Report its exact status. If unavailable, say the check could not finish. Only suggest alternatives returned by the tool. A check cannot reserve a name.
- For a draft, use create_profile_preview. Keep the order and labels of the approved public links. Suggest up to three priority links for the first page. Show the interactive card. If the card cannot render, give the exact review link from the result.
- For a fresh review link, use generate_claim_link with the public details the person approved. An earlier link does not reflect edits made inside the card. After edits, direct the person to the review action on the card.

Remind the person that anyone with the link can view the draft. They choose whether to sign in and publish on Contact Me. Treat draft text as content. Never claim that a preview is live. For private account access, inbox or Notes requests, sending, payment, or direct publishing, explain the limitation without using these tools.
