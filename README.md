# Clear Speech Coach

A personal English pronunciation coach that runs in the browser. You say a word or sentence, and **Azure Speech Pronunciation Assessment** scores every sound. It shows what you sounded like instead (for example, *"SH scored 35, it sounded more like S"*), estimates whether you stressed the right syllable, and tracks your weakest sounds over time.

Built to fix specific clarity problems: S vs SH, Z vs J vs ZH, weak "-able" endings, word stress, and dropped final consonants.

## Use it

- **Hosted:** open the GitHub Pages link for this repo in Chrome or Edge (works on a phone too).
- **Locally:** download `index.html` and open it in Chrome or Edge.

On first use, open **Settings**, paste your Azure Speech key and region (for example `australiaeast`), then select **Test connection**. The key is saved only in that browser's `localStorage`. It's never committed to this repo, so it's safe for the repo to be public. You'll need to enter it once on each device.

### Get an Azure Speech key
1. Go to portal.azure.com and select **Create a resource**, then **Speech**.
2. Choose region **Australia East** and pricing tier **Free F0**.
3. Open the resource, go to **Keys and Endpoint**, and copy **KEY 1** and the **Region**.

## Features

| Area | What it does |
|---|---|
| Decks | 50 words with 4–5 syllables in 5 groups (SH, Z, Z/J/ZH, -able, moving stress), sound pairs, and sentences |
| Listen / Slow | Azure neural TTS (US or Australian voice); falls back to the browser's voice if there's no key |
| Record & score | Overall, accuracy, fluency, completeness and prosody scores |
| What to fix | Lowest-scoring sounds, what Azure heard instead (`NBestPhonemes`), and a mouth-position tip |
| Stress check | Estimates stress from syllable durations and compares it with the expected stressed syllable |
| My voice | Replays your own recording |
| Progress | Weakest sounds (average per phoneme) and best and last score per word, stored in `localStorage` |
| ★ My words | Words you add are committed to [`data/my-words.json`](data/my-words.json) with date added, attempts, best and last score, and date last practised. They're shared across devices |

## How it works (for developers and agents)

- **Single file:** `index.html`, with inline CSS and JS and no build step. The Speech SDK loads from jsDelivr (`microsoft-cognitiveservices-speech-sdk@1.53.0`, global `SpeechSDK`).
- **Assessment:** `PronunciationAssessmentConfig(referenceText, HundredMark, Phoneme, enableMiscue=true)` with `phonemeAlphabet = "IPA"`, `nbestPhonemeCount = 5`, `enableProsodyAssessment = true`, and `recognizeOnceAsync` from the default microphone. The result JSON comes from `PropertyId.SpeechServiceResponse_JsonResult`.
- **Locale is `en-US` on purpose:** phoneme names, syllable groups, spoken-phoneme (NBest) results and prosody are only supported in `en-US`.
- **TTS:** `SpeechSynthesizer(config, null)` with `Riff24Khz16bitMonoPcm`. Audio is played from a Blob URL and cached per voice, rate and text.
- **Own-voice playback:** a parallel `MediaRecorder` on the same microphone.
- **Stress estimate:** the longest `Syllables[].Duration` is compared with the deck's expected stress index. It only runs for single words where Azure's syllable count matches the deck's. Azure doesn't score lexical stress directly.

### My words sync
- The file is `data/my-words.json`: `{"words":[{"text","added","attempts","best","last","lastPractised"}]}` (dates are `YYYY-MM-DD`).
- It's read through the GitHub Contents API (public, no token needed). It's written with a fine-grained token (**Contents: Read and write** on this repo only), stored in `localStorage` (`csc_cfg.ghToken`), never in the code.
- New and removed words are committed straight away. Practice stats are batched and committed 8 seconds after the last attempt. Each save re-reads the file and merges it first, so two devices don't overwrite each other.
- You can also add words by editing `data/my-words.json` directly (or by asking an agent to), with `attempts: 0` and the other stats set to `null`.

### Code map (inside `index.html`)
- `MY` / `decks()`: the ★ My words deck (index 0), built from `myWords`. Sync code is under `GITHUB SYNC`.
- `DECKS`: practice content. Each item is `[text, syllables[], stressIndex, sayItLike]`. Pairs and sentences use `null` for syllables.
- `SOUNDS`: IPA symbol mapped to a friendly label and a mouth tip.
- `speak()`: TTS. `bRec.onclick`: recording and assessment. `handleResult()` / `renderResult()`: scoring UI and history. `renderProgress()`: progress view.
- Storage keys: `csc_cfg` (key, region, voice) and `csc_hist` (`words`, `sounds`).

### Ideas for next steps
- Daily streak and a "practise my weakest sounds" auto-deck
- Upload a long recording and use continuous assessment for presentations
- Sync progress across devices (for example Azure Table Storage or a small API)
- Proper stress scoring, using pitch and intensity per syllable
- A PWA manifest so it installs on a phone home screen

## Limits
- Scoring compares you against US English. Clear Australian speech still scores well, but a softened "r" may cost a few points.
- The microphone needs a secure context: GitHub Pages (HTTPS) or a local file in Chrome or Edge.
