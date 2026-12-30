# AudioScope

[Open AudioScope](https://wolfeusmishra.github.io/AudioScope/)

Select a language and start listening. Allow microphone access, speak, then press Stop. Edit the transcript, copy it or save a UTF-8 text file. A new session appends to the current text. The animated bars show listening status.

AudioScope uses the browser's Web Speech recognition service. Availability, language support and session duration depend on your browser. The browser may send speech to its provider. This application has no backend or transcript storage.

For local testing, run `python3 -m http.server 8000 --bind 127.0.0.1` in the repository and open http://127.0.0.1:8000 in a supported browser.

AudioScope retries unexpected session endings, silence and connection failures up to three times without a finalized phrase. Stop cancels retries. A permission denial ends the session immediately.

## Integration

Each finalized phrase emits a bubbling `audioscope:transcript` event from the transcript field. Its detail contains `phrase` and the requested `language`. The event is available inside the page. The complete, editable transcript is in the textarea.
