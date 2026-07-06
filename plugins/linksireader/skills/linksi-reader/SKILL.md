---
name: linksi-reader
description: Open a user-provided link, read the page, and carry out requested actions on that page.
---

# LinkSiReader

Use this skill when the user gives a URL and wants help reading, inspecting, or interacting with that page, especially when forms, buttons, or login flows are involved.

## Workflow

1. Open the provided link in the browser tool.
2. Read the page content and map the important controls, text, inputs, and actions.
3. Identify buttons, form fields, menus, dialogs, and links before acting.
4. Follow the user's instructions on the page as directly as possible.
5. If the task involves a form, fill only with data the user provided or clearly approved.
6. If the page requires login, payment, or a one-time code, stop and ask the user to handle that step unless the user has already supplied the needed credentials and explicitly wants you to proceed.
7. Ask for confirmation before actions that are destructive, irreversible, or likely to have external side effects.

## Behavior

- Prefer exact page interaction over guesswork.
- Look for the primary action first: submit, save, next, continue, sign in, or confirm.
- If multiple matching buttons or fields exist, disambiguate them by label, position, and surrounding text.
- Summarize the important page details before taking complex actions.
- If the page changes after an action, re-read it before continuing.
- If the user asks for a result that depends on the page content, base the answer on what is currently visible in the browser.

## Guardrails

- Do not submit forms, place orders, send messages, delete data, or make purchases unless the user clearly asks for it and the consequences are understood.
- Do not guess passwords, recovery codes, or hidden answers.
- If a requested action could affect accounts, data, or money, confirm the final step before continuing.
