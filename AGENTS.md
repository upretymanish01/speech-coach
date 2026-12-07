# Agent notes

Read `README.md` first. It has the architecture and code map.

- Keep it a **single static `index.html`**: no build step and no framework. It must keep working when opened from GitHub Pages and from a local file.
- **Never commit an Azure key**, and don't add code that sends the key anywhere except Azure Speech. It lives only in `localStorage` (`csc_cfg`).
- **Never commit a GitHub token** either. It lives only in `localStorage` (`csc_cfg.ghToken`) and is sent only to `api.github.com`.
- `data/my-words.json` is the user's practice list. Keep its format, and add new fields instead of renaming existing ones.
- Keep the recognition locale at `en-US`: phoneme names, syllables, NBest phonemes and prosody only work there.
- Don't break the storage format of `csc_hist` (`{words:{text:{n,best,last,lastAt}}, sounds:{ipa:{sum,n,low[]}}}`). Migrate it if you change it.
- The user is a non-native speaker. Keep UI copy short, plain and encouraging.
- To test rendering without a microphone, call `handleResult(current(), sampleJson)` with an Azure pronunciation assessment JSON sample (see the Microsoft Learn "Use pronunciation assessment" page).
