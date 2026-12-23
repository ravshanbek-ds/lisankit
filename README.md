# LisanKit | لسان كِت

[العربية](README.ar.md) · [Contributing](CONTRIBUTING.md) · [MIT License](LICENSE)

A small, dependency-free Python toolkit for modern Arabic text preprocessing, designed for educators, researchers and developers. **Experimental prototype**, not a morphological analyzer or a validated Quranic text processor.

## Quick start

Requires Python 3.10+. From a terminal:

```sh
git clone https://github.com/rayyanhafiz/lisankit.git
cd lisankit
python -m pip install .
```

```python
from lisankit import strip_diacritics, normalize, tokenize, vocabulary

strip_diacritics("كِتَابٌ")  # كتاب
normalize("إِنْسَان")  # انسان
normalize("أَحْمَد", fold_alef=False)  # أحمد
tokenize("كتاب١٢قلم")  # ['كتاب', 'قلم']
vocabulary("كتاب كتاب قلم")  # {'كتاب': 2, 'قلم': 1}
```

## API and limitations

| Function | Behavior |
|---|---|
| strip_diacritics(text) | NFC composition and removal of selected Arabic combining marks |
| normalize(text, *, fold_alef=True) | Remove marks and tatweel; optionally fold alef variants |
| tokenize(text) | Contiguous Arabic letters; punctuation and numbers separate words |
| vocabulary(text) | Token counts in first-seen order |

Normalization is lossy. Preserve original texts, especially religious and scholarly sources. Arabic-script languages other than Arabic and presentation-form glyphs are not comprehensively validated. Tokenization does not segment clitics.

## Development

Run `python -m unittest discover -s tests -v` from the project root. See the contribution guide for review requirements.

## Roadmap

- Validate Unicode edge cases with Arabic speakers.
- Expand CLI and browser accessibility testing.
- Develop examples using appropriately licensed educational texts.

No external adoption or contribution metrics are claimed. MIT licensed.

## Browser playground

The static website lives in `docs/`. Preview locally using `python -m http.server 8000 --directory docs`, then visit `http://localhost:8000`. Run browser-core tests using `node --test tests/web.test.mjs`. For GitHub Pages, select Settings → Pages → Deploy from a branch → main → /docs. The expected public address is https://rayyanhafiz.github.io/lisankit/ once Pages is enabled. Text is processed locally in the browser; the web implementation is experimental and may differ from Python on uncommon Unicode characters.

## Command line

After local installation: `lisankit strip --text "كِتَابٌ"`, `lisankit frequency --file sample.txt`, or `python -m lisankit tokens --text "كتاب قلم"`. Omit source flags to read stdin. Tokens and frequencies produce JSON. Files must be UTF-8. PyPI publication is pending; see [release checklist](RELEASING.md).

### Classroom exercise · تمرين صفي

Read the three sentences. How many times do you hear *hādhā* (“this”)?
Predict which words the counter will group together.

اقرأ الجمل الثلاث. كم مرة تسمع «هذا»؟ توقّع الكلمات التي سيجمعها العدّاد.

```sh
python -m lisankit frequency --text "هذا كتاب. هذا قلم. وهذا كتاب."
```

“This is a book. This is a pen. And this is a book.”

```json
{"هذا": 2, "كتاب": 2, "قلم": 1, "وهذا": 1}
```

The speaker says “this” three times. The counter sees two standalone
`هذا` tokens and one `وهذا` because it keeps the conjunction attached.
Replace `وهذا` with `هذا` and run again. Which count changes to 3?
Keep the original sentence for comparison. Token counts alone cannot
tell you how often a grammatical form occurs inside a longer token.

تسمع «هذا» ثلاث مرات، لكن العدّاد يجد «هذا» مرتين و«وهذا» مرة واحدة لأنه
لا يفصل واو العطف. احتفظ بالنص الأصلي، ثم استبدل «وهذا» بـ«هذا» في نسخة
وأعد التجربة. أيّ عدد أصبح ٣؟ لا يكفي عدّ الكلمات لمعرفة عدد مرات ورود
صيغة داخل كلمة أطول.
