# AI Model Optimization Lab

An interactive, browser-based learning project for Mojtaba Akhundzadeh / Mojora AI, with an independently prepared, AI-assisted educational edition. This is a standalone educational edition inspired by an earlier React learning prototype, not an official university course or assessment. The earlier private learning prototype explored topics from [JKU’s public Hands-on AI II course outline](https://studienhandbuch.jku.at/125292?id=125292&lang=en). This edition uses newly written explanations, examples and quiz questions, with attribution to public research sources. It neither reproduces course slides nor claims university affiliation.

## What the project demonstrates

- Eight concise lessons covering data augmentation, dropout, batch normalization, regularization, residual connections, transfer learning, learning-rate schedules and vanishing gradients.
- Eight self-check questions with revealable answers.
- Two interactive mathematical examples: L1/L2 penalties and a simplified scalar chain-rule gradient product.
- A responsive interface with keyboard navigation and locally handled state; no backend, accounts, API credentials or external model calls.

The examples illustrate mathematical concepts. They are not benchmarks, training runs, or full implementations of the underlying research.

## Run locally

Requires the Node.js version supported by the locked Vite release and npm. From this directory:

```bash
npm ci
npm run dev
npm run build
npm run lint
```

## Research references

- [Dropout — Srivastava et al., JMLR (2014)](https://www.jmlr.org/papers/v15/srivastava14a.html)
- [Batch Normalization — Ioffe and Szegedy, ICML (2015)](https://proceedings.mlr.press/v37/ioffe15.html)
- [Deep Residual Learning — He et al., CVPR (2016)](https://openaccess.thecvf.com/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html)

## Technology and third-party acknowledgments

The project uses React, React DOM, Vite, TypeScript, Tailwind CSS and other development dependencies from the npm registry. Their respective licenses remain applicable. See `THIRD_PARTY_NOTICES.md` for the inventory and license sources. The educational summaries and examples are independently written, with the original references linked above. No course materials, datasets, model weights, or proprietary Mojora AI software are bundled.

## Scope

Educational prototype; not a production or accredited training application. The original private prototype and its history remain separate from this standalone public-facing edition.

[Moji-bit](https://github.com/Moji-bit) · [Mojora AI](https://mojora.ai) · [AI knowledge portal](https://mojora.ai/wissen)

## License

The newly written application source and documentation are available under the [MIT License](LICENSE), to the extent rights are held by the project owner. Third-party components retain their original licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). No rights are granted to university materials or other third-party works beyond their respective licenses.
