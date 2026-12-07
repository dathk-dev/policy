# Privacy Policy — Simple English Lookup

_Last updated: December 7, 2026_

Simple English Lookup is a browser extension for Chrome and Firefox that explains English words in simple language. This policy explains what data the extension handles, where it goes, and how you control it.

## The short version

- The developer **does not collect any data**. The extension has no analytics, no tracking, no ads, and no server of its own.
- When you look up a word, the word (and for some features, the sentence around it) is sent to the **dictionary services**, and if you set one up, to the **AI provider you choose**. Nothing is sent until you start a lookup.
- Your settings, API keys, history and saved words are stored **only in your browser**.
- We do not sell, share or transfer your data, and we do not use it for any purpose other than the lookups you ask for.

## What is sent, and to whom

Data leaves your browser only when you start a lookup: from the right-click menu, the keyboard shortcut, a double-click (if you turned it on), or the search box in the toolbar popup.

| When | What is sent | Sent to |
|---|---|---|
| Every lookup | The selected word or phrase | [Free Dictionary API](https://dictionaryapi.dev/) (`api.dictionaryapi.dev`) |
| Every lookup, only if you added a Merriam-Webster key | The selected word or phrase, and your Merriam-Webster key | [Merriam-Webster](https://www.merriam-webster.com/privacy-policy) (`dictionaryapi.com`) |
| Clicking the 🔊 button | A request for the pronunciation audio of the word | The dictionary that provided it (`api.dictionaryapi.dev` or `media.merriam-webster.com`). If there is no audio, your browser's built-in voice is used instead. |
| AI features, only if you set up an AI provider | The selected word or phrase, the sentence around it on the page, dictionary definitions of the word, the language you chose for translation, and your API key | The AI provider you chose in Settings |

The AI features are **In this sentence**, **Simplify more**, **Translate**, and explanations of phrases that the dictionaries don't have.

- **In this sentence** runs automatically after a lookup when an AI provider is set up. You can turn it off in Settings.
- **Simplify more** and **Translate** run only when you click them.

The extension never sends the rest of the page, the page address, your browsing history, or anything from pages where you don't start a lookup.

### AI providers

You choose the AI provider, or none. Options include Google Gemini, OpenAI, Anthropic, Groq, OpenRouter, DeepSeek, any OpenAI-compatible server you enter, and servers that run on your own computer (Ollama, LM Studio).

What you send is handled under **that provider's** privacy policy and terms, for example [Google](https://policies.google.com/privacy), [OpenAI](https://openai.com/policies/privacy-policy) and [Anthropic](https://www.anthropic.com/legal/privacy). Some free tiers, such as the Gemini API free tier, allow the provider to use what you send to improve its products. Check your provider's terms if this matters to you.

If you use a server that runs on your own computer, AI requests don't leave your device.

### API keys

API keys you enter are stored in your browser. Each key is sent **only** to the service it belongs to, to authenticate your own requests: the Merriam-Webster key to Merriam-Webster, and the AI key to your AI provider. The developer never receives them.

## What is stored in your browser

| Data | Purpose | How to remove it |
|---|---|---|
| Settings and API keys | Remember your choices | Change them in Settings, or uninstall the extension |
| Lookup history (up to 300 words) | The History list in the toolbar popup | **Clear** in the toolbar popup, or turn history off in Settings |
| Saved words | The Saved words list | Remove each word with ✕, or uninstall |
| Lookup cache (up to 500 entries, kept 30 days) | Faster repeat lookups, and fewer requests to the services | **Clear lookup cache** in Settings, or uninstall |

This data is kept in the extension's local storage. It is **not synced** to other devices or to any account, and it is deleted when you uninstall the extension.

## Permissions

- **Access to websites:** lets the lookup popup appear next to the text you select on the page you're reading, and lets the extension contact the dictionary services and the AI server you configure. The extension reads only the text you select and the sentence around it, and only when you start a lookup.
- **Context menus:** adds **Look up** to the right-click menu.
- **Storage:** saves the settings, history, saved words and cache described above.
- **Scripting:** shows the popup on tabs that were already open when the extension was installed or updated.

## Children

The extension is a general-purpose dictionary tool. It does not knowingly collect personal information from anyone, including children.

## Chrome Web Store Limited Use

The use of information received from Google APIs and the browser will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## Changes

If this policy changes, the new version will be published at this address with a new "Last updated" date. Significant changes will also be noted in the release notes.

## Contact

Questions or concerns: open an issue at <https://github.com/dathk-dev/simple-english-lookup/issues>.
