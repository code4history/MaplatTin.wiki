# Gallery

Demos, integrations, and case studies using MaplatTin.

## Table of Contents

- [Apps built on the Maplat viewer](#apps-built-on-the-maplat-viewer)
- [Preprocessing pipelines](#preprocessing-pipelines)
- [Talks and presentations](#talks-and-presentations)
- [See Also](#see-also)

---

## Apps built on the Maplat viewer

MaplatTin is the coordinate-transform core of the
[Maplat](https://github.com/code4history/Maplat) viewer (`@maplat/ui`). The
public Maplat demo applications are therefore also demonstrations of
MaplatTin's homeomorphic transform.

| Demo | Location | Description |
|---|---|---|
| Nara | [s.maplat.jp/r/naramap/](https://s.maplat.jp/r/naramap/) | Maplat Nara (ぷらっと奈良) |
| Aizuwakamatsu | [s.maplat.jp/r/aizumap/](https://s.maplat.jp/r/aizumap/) | Maplat Aizuwakamatsu (ぷらっと会津若松) |
| Iwaki | [s.maplat.jp/r/iwakimap/](https://s.maplat.jp/r/iwakimap/) | Maplat Iwaki (ぷらっといわき) |
| Tatebayashi | [s.maplat.jp/r/tatebayashimap/](https://s.maplat.jp/r/tatebayashimap/) | Maplat Tatebayashi (ぷらっと館林) |
| Tokyo Chuo-ku | [s.maplat.jp/r/chuokumap/](https://s.maplat.jp/r/chuokumap/) | Maplat Tokyo Chuo-ku (ぷらっと東京中央区) |
| Ueda | [s.maplat.jp/r/uedamap/](https://s.maplat.jp/r/uedamap/) | Ueda city (上田市版) |
| Morioka | [s.maplat.jp/r/moriokamap/](https://s.maplat.jp/r/moriokamap/) | Morioka city (盛岡市版) |
| Sabae | [s.maplat.jp/r/sabaemap/](https://s.maplat.jp/r/sabaemap/) | Sabae city (鯖江市版) |
| Nobeoka | [s.maplat.jp/r/nobeokamap/](https://s.maplat.jp/r/nobeokamap/) | Nobeoka city (延岡市版) |

> **Hiroshima demo** (`s.maplat.jp/r/hiroshimamap/`): currently returns 404.
> This is a known issue being addressed separately.

## Preprocessing pipelines

[MaplatTransform](https://github.com/code4history/MaplatTransform)
(`@maplat/transform`) is the preprocessing toolchain that uses MaplatTin in a
Node.js context to pre-compute compiled transform data. It is used for batch
generation of map data consumed by the viewer.

## Talks and presentations

These talks cover the Maplat ecosystem (including MaplatTin):

- **ICC Tokyo 2019** —
  [Introduction slide](https://www.slideshare.net/kokogiko/maplat-historical-map-viewer-technology-that-guarantees-nonlinear-bijective-conversion-without-distortion) /
  [Paper](https://www.slideshare.net/kokogiko/maplat-historical-viewer-technology-that-guarantees-nonlinear-bijective-conversion-without-distortion)
- **FOSS4G Tokyo 2017** —
  [Introduction slide (Japanese)](https://www.slideshare.net/kokogiko/maplat)

---

**[日本語版はこちら / Read this page in Japanese](Gallery.ja)**

## See Also

- [Home](Home)
- [Concepts](Concepts) — relationship to MaplatCore / MaplatTransform
- [FAQ](FAQ)
- [README](../blob/master/README.md)
- [Maplat Wiki Gallery](https://github.com/code4history/Maplat/wiki/Gallery)
