# Insusty Privacy Coach privacy policy

**Effective date:** 14 December 2026. This policy covers version 0.1.0 of the Insusty Privacy Coach Chrome extension ("Privacy Coach", "the extension"). [Version française](fr/).

Hey, I'm Poka! My job is to catch secrets and personal data before they reach an AI chat. I do that work inside your browser: Insusty has no server for me to send your prompts to, and we don't want them. This page says what I read, what I keep on your device, and the few cases where something leaves it.

## In short

- Privacy Coach checks what you send, paste, or attach on ChatGPT, Claude, and Gemini, in your browser.
- What it keeps (an archive of your prompts, in redacted form by default, and your settings) stays on your device, and you can delete it at any time.
- Insusty receives none of your data: there is no Insusty server, no account, no analytics, and no ads, and nothing is sold.
- Data leaves your device only to the chat site you are using, to an AI model you choose to connect yourself, and as plain download requests for the optional AI model and the image text reader's language data.

## What the extension reads

- **On chatgpt.com, claude.ai, and gemini.google.com only:** the prompt you send, text you paste into the message box, and files you attach (up to the first 2 MB of each; images only when **Read text in images (OCR)** is on). It checks them for secrets and personal data with built-in rules and, if you turn on AI redaction, with an AI model. It does not collect the chat's replies or your conversation history, and it does not run on other sites.
- **On any page, only when you ask:** if you select text, right-click, and choose "Add as example for" one of your custom labels, the selected text (at most 200 characters) is saved as an example for that label.

## What is kept on your device

| What | Details | How to delete it |
| --- | --- | --- |
| Archive | Each prompt you send, in its redacted form, with the site, the time, and how many items of each kind were hidden. The original prompt is kept only if you turn on **Keep original prompts** (off by default). For checked files and pastes it keeps the kind, the format, and the outcome, never the file name or content. Up to 50 MB. | Delete an entry, or **Delete all**, in the popup. Pausing capture stops new entries. |
| Settings | Your choices, plus your custom labels: their names, descriptions, and examples, and the short passages (at most 200 characters each) they learned from reviews you sent or from the right-click menu. If you connect a model, its address and model name. | Edit or remove them in Settings; a label's learned examples can be cleared on its card. |
| Connected model API key | Kept apart from your settings and never put in an exported settings file. | **Disconnect** in Settings removes it. |
| AI model and language data | The on-device AI model (a few hundred MB) and the image text reader's language data, kept in the extension's browser cache. | Turning off **Read text in images (OCR)** deletes its language data. Uninstalling the extension deletes the model. |
| Rating reminder | The date the extension was installed, how many prompts it protected (a number only), and whether you answered the one-time request to rate it. | Removed when you uninstall the extension. |
| Short-lived memory | The name and status badge of a file you attached (until the browser closes, or a day at most), the prompt behind "Review what was hidden" (in the page's memory, two minutes at most), and unsaved form drafts. | Cleared automatically. |
| Remembered numbers (off by default) | Only while **Numbered placeholders** is on: which value each numbered placeholder (`[EMAIL_1]`, …) stands for in a conversation, so a page reload keeps the numbers. An open chat page keeps its numbers in memory until it is closed, reloaded or cleared. The copy kept across reloads is encrypted, kept with its key in the browser's memory and never on disk, and forgotten after 30 minutes without use and when the browser closes. Only a count per conversation and placeholder type (for example, that three `EMAIL` numbers were handed out, never what they stood for) is kept in the browser's memory until the browser closes, even after that or after Clear, so a number is never given to a different value. These counts and the type names they are filed under are not encrypted. The values are never synced or sent, and never written into the chat site's page: hovering a placeholder shows its value only in a bubble of the extension that the site cannot read, and **Copy restored version** under an answer puts the answer with its values on your clipboard, from a frame of the extension, only when you click it (your clipboard is then yours to guard, as for any copied text). | **Clear remembered numbers** in Settings. |

This data is stored in Chrome's extension storage on your computer. The remembered numbers are kept in memory only, their values encrypted and their counts not. Privacy Coach does not encrypt the other data, so anyone with access to your Chrome profile can read it, as with other browser data. Uninstalling the extension deletes everything it stored.

**Export settings** saves a settings file where you choose. It holds your settings and custom labels with their learned examples, and never the archive or an API key. Treat it like any file holding your labels.

## What leaves your device

1. **The chat site.** The prompt, paste, or file you decide to send goes to ChatGPT, Claude, or Gemini, redacted or as you chose. Their own privacy policies apply to it. Privacy Coach never sends anything to a chat site on its own.
2. **An AI model you connect yourself (optional, off by default).** You can run AI redaction on an OpenAI-compatible service or Amazon Bedrock instead of on your device. Nothing is sent until you tick the consent "Prompts will leave this browser". From then on, for each custom label, the extension sends that service the text being checked (a prompt without its fenced code blocks, a paste, or an attached file's text) with the label's name, description, and examples, including learned ones. Your API key is sent only to that service's address, and Chrome asks you to allow that one address. That provider's own policy applies. Choosing **On this device** again stops this, and **Disconnect** also removes the key and the permission.
3. **Downloads.** If you turn on AI redaction, its model is downloaded once, as soon as it has a custom label to look for (a new install has the Name label): the GLiNER2 models from the model files Insusty publishes on Hugging Face (huggingface.co/Insusty), the Small (360M) model from Hugging Face (huggingface.co). If you turn on Read text in images (OCR), its language data is downloaded once per language from jsDelivr (cdn.jsdelivr.net). These are ordinary file downloads: like any web request they show those services your IP address and browser version, but they carry none of your prompts, files, or settings and no identifier from Insusty. Each file comes from a fixed version, and the GLiNER2 models and the language data are kept only if their fingerprints match.

## What never happens

- Your prompts, files, archive, and settings are never sent to Insusty. This version has no Insusty server, no account, no sign-in, and no cloud sync.
- No analytics, telemetry, crash reports, or tracking.
- No selling or renting of data, no advertising, and no use of your data to decide creditworthiness or lending.
- No one at Insusty reads your data; we never receive it.
- No code is downloaded and run from the internet; all the extension's code ships in the package.

## Chrome Web Store Limited Use

The use of information received by Insusty Privacy Coach complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements:

- the extension uses the data it reads only to check and redact what you send to AI chats, its single purpose;
- data is transferred only as described above (to the chat site, to a model you connect, and as download requests), to provide that purpose;
- data is never used or transferred for advertising, never sold, and never used to determine creditworthiness or for lending;
- no human reads your data.

## Changes

When the way the extension handles data changes, this policy is updated and its effective date changes.

## Contact

Questions about this policy or your data: contact@insusty.com.
