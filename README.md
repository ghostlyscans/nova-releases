<p align="center"><img src="icon.png" width="96" alt="Nova icon"></p>

<h1 align="center">Nova</h1>

<p align="center">One place on Windows to run AI models: local models that run entirely on your own computer (private, no internet needed) and cloud models like Google's Gemini, side by side.</p>

## Download

Get the newest **`Nova-Setup-<version>.exe`** from the [**Releases page**](../../releases/latest) and double-click it.

Windows may say **"Windows protected your PC"**, because Nova is a small independent app that is not code-signed. Click **More info**, then **Run anyway**.

Prefer not to install? Download the **portable `.zip`**, unzip it anywhere and run `Nova.exe`.

## First start

Nova asks for your name, then (optionally) a **Gemini API key**. Each person uses their own, and it's free from [Google AI Studio](https://aistudio.google.com/app/apikey). You can skip it and download a model that runs on your computer instead.

## Privacy

- Chats, memory and downloaded models stay on your computer.
- Messages you send to Gemini (with any pictures or saved memories) go to Google under your own key. Messages to another provider you connect (OpenAI, OpenRouter, Groq...) go to that provider.
- Models are downloaded from huggingface.co.
- The installed version checks this page for new versions and updates itself (you can turn that off in Settings). Nova contacts nothing else.

## Updates

From 1.0.0 on, the installed version updates itself: new versions download in the background and install when you click **Restart to update** (or next time you close Nova). If you have 0.5.x, download 1.0.0 once by hand.

Requires Windows 10 or 11 (64-bit). The installer is not code-signed. Nova is provided as is, without warranty; each model has its own licence (see its model page).
