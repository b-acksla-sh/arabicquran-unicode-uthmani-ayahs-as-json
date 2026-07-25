### about

This repository restructures the page data from [`MohamadHajjRabee/quran-qcf4`](https://github.com/MohamadHajjRabee/quran-qcf4) into a simpler, ayah-oriented JSON format.

The upstream dataset represents each Mushaf page as lines containing individual word and ayah-ending glyphs. This repository groups those words by ayah and provides:

* the complete ayah as directly readable **Uthmani Unicode** text;
* the corresponding ayah number;
* the Mushaf page number;
* basic surah metadata.

The text uses standard Unicode characters and does not require QCF page fonts to render. Surah-title glyphs may still require the corresponding QCF4 header font.

The source repository is included as the [`qcf4dataset`](./qcf4dataset) Git submodule at commit [`ccf9fef`](https://github.com/MohamadHajjRabee/quran-qcf4/tree/ccf9fefea56a957d1e3b161f17ad72b3bd2cb1ae).
