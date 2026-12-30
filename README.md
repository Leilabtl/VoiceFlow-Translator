# VoiceFlow Translator

**Speak, type or upload a picture of text, and read the translation.**

**[Try it in your browser](https://leilabtl.github.io/VoiceFlow-Translator/)** (Chrome or Edge)

It translates between English, Finnish, French and Farsi.

<img src="docs/screenshot.png" width="520" alt="Two English sentences translated into Finnish">

## What it does

- Listens to speech and shows the translation as subtitles on the camera picture
- Translates typed messages in a chat
- Reads text from a picture or a `.txt` file and translates it
- Saves the translations as a text file

## How it works

| Task | Tool |
|---|---|
| Speech to text | Web Speech API, built into the browser |
| Translation | MyMemory translation service |
| Text from pictures | Tesseract.js, runs in the browser |

There is no server and no installation. The camera and the microphone start only when you press the microphone button.

## Limits

- Text is sent to MyMemory for translation, and Chrome and Edge may send speech to their own services. Do not use it for private information.
- MyMemory's free service has a length limit for each text and a daily limit, so long documents will not translate in one go.
- Speech recognition does not work in every browser, and its quality differs between languages.

## Run it on your computer

```bash
git clone https://github.com/Leilabtl/VoiceFlow-Translator.git
cd VoiceFlow-Translator
python -m http.server 8080
```

Open http://localhost:8080.

## Built with

HTML, CSS, JavaScript
