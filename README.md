# Midi2Score models
Small neural networks used by https://midi2score.vercel.app, run in the browser.
- `nn_rhythm.bin`: written position of each attack of a played MIDI track
- `nn_hands.bin`: left / right hand of each note of a keyboard part

Trained on the OpenScore Lieder and OpenScore String Quartets corpora (CC0), https://github.com/OpenScore

`nn_rhythm.bin` (v2) also reads tuplets next to syncopations, playing ahead of the beat and large legato overlaps. `nn_hold.bin` tells a held note from a key released late. Both also use the CC0 orchestral scores of [Hauptstimme](https://github.com/MarkGotham/Hauptstimme).

`nn_rhythm2.bin` gives a second opinion on the rhythm (both are averaged). It was also trained on imitations of a composer's real keyboard takes, and on a few of those takes.
