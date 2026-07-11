# Awesome Dungan NLP [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of Dungan (хуэйзў йүян, ISO 639-3: `dng`) language processing software, data and reference materials. Inspired by [awesome-ML](https://github.com/josephmisiti/awesome-machine-learning).

The main focus is on **open source** tools, **downloadable** data and primary research literature, preferrably open.

If you want to contribute to this list (please do), send me a pull request. Also, a listed repository should be tagged as deprecated if:

- Repository's owners explicitly say that "this library is not maintained".
- Not committed to for a long time (2~3 years).

## Table of Contents

- [Datasets](#datasets)
  * [Corpora](#corpora)
  * [Machine-readable dictionaries](#machine-readable-dictionaries)
- [Methods/Software](#methodssoftware)
  * [Morphology](#morphology)
- [Miscellaneous](#miscellaneous)
- [Key grammars and papers](#key-grammars-and-papers)

## Datasets

#### Corpora

- [Dungan Wikipedia](https://incubator.wikimedia.org/wiki/Wp/dng): Wikimedia Incubator, ~130 articles; encyclopedic register, mostly Shaanxi-leaning conventions; CC BY-SA, only sizeable open Dungan corpus. Caveat: some article *titles* use Latin homoglyphs for Cyrillic letters (C, X), which breaks naive tokenizers; running text unaffected.
- [Institute for Bible Translation, Dungan texts](https://ibtrussia.org/Dungan/bible): full New Testament, Pentateuch + Proverbs ("Гуйҗун Китаб"), Psalms, folk proverbs collection; PDF/EPUB, some with audio; Pentateuch alone ~120K tokens; not redistributable.

#### Machine-readable dictionaries

- [Wiktionary: Dungan lemmas](https://en.wiktionary.org/wiki/Category:Dungan_lemmas): ~5,300 lemma pages, 16 PoS subcategories; Cyrillic and hanzi headwords mixed into the same category listings
- [Salmi's Dungan-English Dictionary, PDF](http://www.tsalo.fi/Dungan-English%20Dictionary.pdf): 9,945 headwords, Chinese-character etymologies, grammatical notes; from pre-1991 Dungan newspapers and books; free PDF on the author's site, also [in print](https://www.camphorpress.com/books/dungan-english-dictionary/) (Camphor Press)
- Yanshansin's Краткий дунганско-русский словарь (1968; 2nd ed. Bishkek, 2009): dictionary of record, headword tone marks; scan in the ODADS library (see below).

## Methods/Software

#### Morphology

- [dungan-fst](https://github.com/DunganNLP/dungan-fst): finite-state analyzer/generator (HFST lexc+twol), both dialect groups — Gansu three-tone literary standard and Shaanxi; ~7,850 stems, headword-tone tags resolving Cyrillic homography; gold-standard tests, CI. Token coverage 72.6%/73.8% (Gansu/Shaanxi) on a 12.7K-token dev corpus, 85.2%/79.8% on held-out IBT texts. Only known morphological processor for Dungan; absent from Apertium and GiellaLT, where Dungan appears only as a hypothetical example **[in progress]**.

## Miscellaneous

- [Olli Salmi's homepage](http://www.tsalo.fi/): the single best starting point! Parallel-text folk tales ("Laohu dai dacaidi", "Lixin" — Cyrillic, Latin transliteration, English), full HTML text of the 1984 aspect paper, essay "Central Asian Dungan as a Chinese Dialect", the dictionary PDF above.
- [Digital Archive of Dungan Studies (ODADS)](https://www.kromatikon.eu/odads/): scans of the classic literature — Dragunov 1936/1940, Polivanov 1937, Kalimov 1968, Rimsky-Korsakoff 1967, Yanshansin's 1968 dictionary and his Tokmak-dialect study, folk-literature collections — plus two Salmi manuscripts deposited in 2023:
  [The Syntax of Central Asian Dungan](https://www.kromatikon.eu/odads/Library/Studies_Language/Salmi%20-%20Dungan%20Syntax.pdf),
  [Notes on the Shaanxi Dialect of Central-Asian Dungan](https://www.kromatikon.eu/odads/Library/Studies_Language/Salmi%20-%20Notes%20on%20the%20Shaanxi%20Dialect%20of%20Central-Asian%20Dungan.pdf).
- [Glottolog: dung1253](https://glottolog.org/resource/languoid/id/dung1253) | [ISO 639-3: dng](https://iso639-3.sil.org/code/dng) | [OLAC resources for Dungan](http://www.language-archives.org/language/dng).
- [Omniglot: Dungan](https://www.omniglot.com/chinese/dungan.htm): alphabet, transliteration, basic notes.
- [Wikipedia: Dungan language](https://en.wikipedia.org/wiki/Dungan_language): history, script reforms, dialects — general overview.

## Key grammars and papers

Little Dungan NLP exists, but the descriptive literature is solid and any serious processing work stands on it. APA style, chronological; most items scanned at ODADS or on the author's site (see above).

| Year | Work | What it is about |
|---|---|---|
| 1936 | Dragunow, A., & Dragunowa, E. (1936). Ueber die dunganische Sprache. *Archiv Orientalni, 8*, 34–48. | Earliest linguistic treatment; Dungan as an independent language, Gansu dialect becoming the literary standard. |
| 1937 | Драгунов, А. А., & Драгунова, Е. Н. (1937). Дунганский язык. *Записки Института востоковедения АН СССР, 6*, 117–131. | Concise general sketch of the language. |
| 1937 | Поливанов, Е. Д. (1937). Музыкальное слогоударение, или «тоны» дунганского языка. In *Вопросы орфографии дунганского языка* (pp. 41–58). Фрунзе. | Tones, privative analysis, why the Cyrillic orthography leaves them unwritten. |
| 1940 | Драгунов, А. А. (1940). *Исследования в области дунганской грамматики. Ч. 1: Категория вида и времени в дунганском языке (диалект Ганьсу)* (Труды Института востоковедения АН СССР, 27). М.–Л.: Изд-во АН СССР. | The classic monograph on aspect markers -ли/-ни/-дини; still the core grammatical reference. |
| 1949 | Цунвазо, Ю. (1949). Повторение в дунганском языке. *Вестник Академии наук Казахской ССР*, (7(52)). | Reduplication, nominal and verbal stems. |
| 1949 | Цунвазо, Ю. (1949). К вопросу о средствах выражения отрицания в дунганском языке. *Вестник Академии наук Казахской ССР*, (10(55)). | Negation, interaction with aspect markers. |
| 1955 | Цунвазо, Ю. (1955). К вопросу о способах словообразования в дунганском языке. *Известия Академии наук Казахской ССР. Серия филологии и искусствоведения*, (3–4). | Word formation: compounding, the -зы/-р suffixes. |
| 1958 | Калимов, А. (1958). Счётные суффиксы в современном дунганском языке. In *Вопросы грамматики и истории восточных языков*. М.–Л.: Изд-во АН СССР. | Classifiers (measure words). |
| 1963 | Цунвазо, Ю. (1963). О морфологическом способе словообразования наречия в дунганском языке. *Труды Института языкознания АН Казахской ССР, 3*. | Adverb formation. |
| 1967 | Rimsky-Korsakoff, S. (1967). Soviet Dungan: The Chinese language of Central Asia: Alphabet, phonology, morphology. *Monumenta Serica, 26*, 352–421. | Standard English-language description, alphabet and morphology. |
| 1968 | Калимов, А. (1968). Дунганский язык. In *Языки народов СССР: Т. 5* (pp. 475–488). Л. | Survey chapter; three-tense analysis later disputed by Salmi (1984). |
| 1968 | Яншансин, Ю. (1968). *Краткий дунганско-русский словарь*. Фрунзе. (2nd ed., Бишкек, 2009). | Dictionary of record, headword tone marks; scan at ODADS. |
| 1979 | Имазов, М. Х. (1979). О частях речи в дунганском языке. In *Актуальные вопросы дунгановедения* (pp. 74–83). Фрунзе. | Fourteen-part-of-speech inventory, the criteria behind it. |
| 1979 | Завьялова, О. И. (1979). *Диалекты Ганьсу*. М. | Gansu dialect background, tonal system. |
| 1979 | Rimsky-Korsakoff Dyer, S. (1979). *Soviet Dungan kolkhozes in the Kirghiz SSR and the Kazakh SSR* (Oriental Monograph Series, 25). Canberra: Australian National University Press. | The community, sociolinguistic setting. |
| 1980 | Salmi, O. (1980). Tone and stress in Soviet Dungan. In P. Hurme (Ed.), *Papers in speech research*. Jyvaskyla: University of Jyvaskyla. | Three tones in isolation, four in connected speech; scan at ODADS. |
| 1982 | Имазов, М. Х. (1982). *Очерки по морфологии дунганского языка*. Фрунзе. | Morphology monograph: degrees of comparison, classifiers, aspect. |
| 1984 | Salmi, O. (1984). The aspectual system of Soviet Dungan. *Folia Fennistica & Linguistica, 11*. Tampere: University of Tampere. | Aspect, not tense; full HTML text on the author's site. |
| 1987 | Имазов, М. Х. (1987). *Очерки по синтаксису дунганского языка*. Фрунзе: Илим. | Syntax monograph. |
| 1996 | Завьялова, О. И. (1996). *Диалекты китайского языка*. М.: Научная книга. | Dungan within Sinitic dialectology; tone alternations under reduplication. |
| 2001 | Зевахина, Т. С. (2001). Функционально-грамматическая параметризация прилагательного (по данным полевого исследования дунганского языка). *Язык, сознание, коммуникация, 20*, 69–86. | Adjective as predicate; fieldwork data. |
| 2018 | Зевахина, Т. С. (2018). Редупликативы дунганского языка в словаре и тексте. In К. П. Семёнова (Ed.), *Малые языки в большой лингвистике* (pp. 57–62). М.: Буки-Веди. | Reduplicatives, dictionary vs. text. |
| 2018 | Salmi, O. (2018). *Dungan-English dictionary*. Camphor Press. | 9,945 headwords with hanzi; PDF on the author's site. |
| 2023 | Salmi, O. (2023). *The syntax of Central Asian Dungan* [Unpublished manuscript]. Digital Archive of Dungan Studies. | Fullest recent grammatical treatment; draft Licentiate's thesis, deposited with ODADS 2023. |
| 2023 | Salmi, O. (2023). *Notes on the Shaanxi dialect of Central-Asian Dungan* [Unpublished manuscript]. Digital Archive of Dungan Studies. | Sketch of Shaanxi Dungan, particles -җи/-җы/җə; examples from Khasanov's 1976 folk-tale collection. |
| 2024 | Honkasalo, S. (2024). Kazakhstani Gansu Dungan as a contact language: An analysis of Russian influence. *Languages, 9*(2), 59. https://doi.org/10.3390/languages9020059 | Contact grammar of the spoken language, fieldwork recordings; open access. |
| 2025 | Honkasalo, S., Nurlan, U., & Abik, Z. (2025). Linguistic corpus design as negotiation: A case study of Kazakhstani Gansu Dungan. *Asian Highlands Perspectives, 65*, 106–134. https://doi.org/10.5281/zenodo.16064476 | Building a spoken Dungan corpus in practice; methodology, constraints. |
