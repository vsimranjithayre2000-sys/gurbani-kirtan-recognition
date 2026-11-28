# Gurbani Kirtan Recognition

An open-source tool that listens to Gurbani kirtan as it is being sung and shows the matching lines on screen in real time: Gurmukhi, transliteration and English translation.

## Why

Most Gurbani search tools work from typed text or spoken words. Sung kirtan is much harder: raags, stretched syllables, repeated lines and background instruments all confuse ordinary speech recognition. No reliable open-source tool does this today.

A working tool would help:

- **Gurdwaras** show the shabad on screens automatically, with no sevadar typing it in
- **Livestreams and TV broadcasters** add live Gurbani captions to kirtan programmes
- **The sangat**, especially younger Sikhs, follow along and understand what is being sung

## How it will work

1. **Audio capture:** from a microphone, a mixing desk feed or a recording
2. **Transcription:** speech recognition tuned for sung Punjabi/Gurmukhi
3. **Matching:** fuzzy search of the transcribed text against a Gurbani database (Sri Guru Granth Sahib Ji and other banis), so a single line still identifies the shabad
4. **Tracking:** once the shabad is found, follow the kirtani line by line, including repeats of the rahao
5. **Display:** a web view and a transparent overlay for OBS/vMix live streams

## Roadmap

- [ ] Gurbani text database and fast line search
- [ ] Match recorded kirtan clips to the correct shabad
- [ ] Real-time mode with live audio input
- [ ] Web demo
- [ ] OBS/vMix overlay for live broadcasts
- [ ] Test set of real kirtan recordings, with permission

## Status

Early stage. Contributors, testers and anyone with kirtan recordings they can share are welcome. Open an issue to get involved.

## License

MIT
