# Scientific pronunciation

Spoken scientific names for the species list of
[Anki Naturalist](https://github.com/Vycton/anki-naturalist): every word of its
names (53,887 genera, higher taxa and species epithets), 7,020 more names of the
ranks in between (subfamilies, tribes, infraorders, subgenera ...), and every species
name said whole (61,743, without a pause between genus and epithet), in two
pronunciations.

| Folder | Pronunciation | Voice |
| --- | --- | --- |
| `audio/nl-NL-Colette/` | Dutch school: Latin read with Dutch sounds | Colette (nl-NL) |
| `audio/en-GB-Sonia/` | English school: Latin read with English sounds | Sonia (en-GB) |

- `index-<voice>.json`: `{word: {"ipa", "file"}}` (the word in lower case),
  and `{"genus epithet": {"ipa", "file"}}` for the species names said whole.
- Files: mp3, 32 kbps mono, `naturalist-say-<word>-<hash>.mp3` (the hash is of
  the voice and the IPA, so a better pronunciation gets a new file).
- `lexicons/`: the IPA as PLS lexicons, which Azure read while saying them
  (`binomials-<voice>/` for the whole species names, `between-<voice>/` for the
  ranks in between).

Made by `build_pronounce_audio.py` in Anki Naturalist from its pronunciation
rules (`knowledge/pronounce.py`): the Latin stress (from Wiktionary and Lewis &
Short where known, else the endings), then Dutch or English sounds. About a
quarter of the words have a guessed stress.

Synthetic voices: Microsoft Azure AI Speech (Colette, Sonia), made on the paid
tier, December 2026.

## Made with AI

The voices are synthetic (see above). The pronunciation rules, the software and this
text were written with Claude (Anthropic). The rules are ordinary code, not a language
model. No expert in Latin has checked the pronunciations.
