# Scientific pronunciation

Spoken scientific names for the species list of
[Anki Naturalist](https://github.com/Vycton/anki-naturalist): every word of its
names (53,887 genera, higher taxa and species epithets), in two pronunciations.
A species is its genus and its epithet played one after the other.

| Folder | Pronunciation | Voice |
| --- | --- | --- |
| `audio/nl-NL-Colette/` | Dutch school: Latin read with Dutch sounds | Colette (nl-NL) |
| `audio/en-GB-Sonia/` | English school: Latin read with English sounds | Sonia (en-GB) |

- `index-<voice>.json`: `{word: {"ipa", "file"}}` (the word in lower case).
- Files: mp3, 32 kbps mono, `naturalist-say-<word>-<hash>.mp3` (the hash is of
  the voice and the IPA, so a better pronunciation gets a new file).
- `lexicons/`: the IPA as PLS lexicons, which Azure read while saying them.

Made by `build_pronounce_audio.py` in Anki Naturalist from its pronunciation
rules (`knowledge/pronounce.py`): the Latin stress (from Wiktionary and Lewis &
Short where known, else the endings), then Dutch or English sounds. About a
quarter of the words have a guessed stress.

Synthetic voices: Microsoft Azure AI Speech (Colette, Sonia), made on the paid
tier, December 2026.
