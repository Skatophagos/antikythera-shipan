# The shìpán 式盤 and the Antikythera mechanism, side by side

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25786155.svg)](https://doi.org/10.5281/zenodo.25786155)

![The Antikythera front dial and the shìpán board, side by side](antikythera-shipan-card.png)

An interactive page that runs a reconstruction of the Antikythera mechanism next to a Han-dynasty liùrén 六壬 shì board (式盤 shìpán), both set to the same moment. Turn the crank and the dials move by days and years; turn the heaven plate and it moves by double-hours. The other instrument follows to the same instant.

**Live:** https://koprophagos.neocities.org/antikythera-shipan

The page opens in Chinese (Traditional). Use the switch at the top, or add `#en` to the address, for English. The English text keeps the Hanzi, with tone-marked pinyin.

## What is on the page

- **Antikythera mechanism.** Front dial with zodiac and Egyptian calendar, Sun and Moon pointers (the Moon with its pin-and-slot anomaly) and Moon phase. Back dials: Metonic, Callippic, games, Saros, Exeligmos. The main gear trains are drawn to scale from their tooth counts.
- **Shìpán.** Heaven plate after the board from tomb M1 at Shuānggǔduī 雙古堆, Fùyáng 阜陽 (Northern Dipper, twelve months, twenty-eight lodges). The monthly general 月將 is placed on the hour; the page reads off the day's stem-branch, the four lessons 四課 and the three transmissions 三傳.
- **Calendar in gear ratios.** 254/19 and the 19-year zhāng 章, the 76-year bù 蔀, continued-fraction convergents for the year and the octave.
- **Chinese gears.** The water-driven celestial globe of Yīxíng 一行 and Liáng Lìngzàn 梁令瓚 (725), with Liú Xiānzhōu's 劉仙洲 conjectural Sun and Moon trains; the lǐ-recording drum carriage 記里鼓車 (drag its wheel); the 600-tooth time-announcing wheel of Sū Sòng's 蘇頌 clock tower; the south-pointing carriage 指南車; excavated gears; Zhāng Héng 張衡.
- **Byzantium and the Islamic world.** al-Bīrūnī's geared lunar calendar box, the Isfahan geared astrolabe (1221/2), the Byzantine sundial-calendar, the zāʾirja, the Mosul geomantic instrument, the Taxt-i Tāqdīs.

## Running it

`index.html` is a single self-contained file: no build step, no libraries. Open it in a browser. Fonts come from Google Fonts (GFS Didot, Gentium Book Plus, LXGW WenKai TC, Noto Serif TC); offline, the browser falls back to its own fonts. The chosen language is remembered in the browser.

## Model

- Dates are Julian before 15 October 1582. Mean Sun and Moon from Meeus, without ΔT or local-time corrections.
- Antikythera tooth counts after Freeth et al. 2006 and 2008, with b1 = 224. Saros cell 1 is the new moon of 28–29 April 205 BCE; the Metonic and games dials start four months later (Carman & Evans 2014; Iversen 2017; Jones 2020).
- The monthly general changes when the true solar longitude reaches each zhōngqì 中氣; the day changes at 23:00 (子初).

## Reconstructed, assumed or unchecked

- Wheels n2, n3, o1, p1, p2 and q1 survive in no fragment; their counts are inferred. The planets are not modelled.
- The Saros dots are computed from 223 synodic = 242 draconitic months; they are not the 51 inscribed glyphs of the original. Metonic intercalations are spread evenly.
- The four lessons follow the received liùrén method, which is later than the early Han board. The first transmission uses only the 賊剋 and 比用 rules; other cases are flagged.
- Liú Xiānzhōu's trains are a modern conjecture. No tooth counts survive for the Tang globe.
- Not yet checked against the original texts: the Chinese wording of the 《舊唐書·天文志》 passage (its content agrees with the translation in Needham, Wang & Price, p. 77); the drum-carriage tooth counts in 《宋史·輿服志》; al-Bīrūnī's tooth counts (the set recorded by Price 1959; Needham et al. print a six-wheel version); the name 撥牙機輪.
- The wheels between Sū Sòng's great water-wheel and the time-announcing wheel are not drawn: their tooth counts are on pages missing from the copy of *Heavenly Clockwork* used here.

## Sources

- Freeth et al., *Nature* 444 (2006); Freeth, Jones, Steele & Bitsakis, *Nature* 454 (2008).
- Carman & Evans, *Archive for History of Exact Sciences* 68 (2014); Iversen, *Hesperia* 86 (2017); Jones, *ISAW Papers* 17 (2020).
- 嚴敦傑〈關於西漢初期的式盤和占盤〉、殷滌非〈西漢汝陰侯墓出土的占盤和天文儀器〉，《考古》1978 年 5 期；嚴敦傑〈式盤綜述〉，《考古學報》1985 年 4 期。
- Kalinowski, “The Notion of Shi 式”, *Early China*.
- Price, “On the Origin of Clockwork, Perpetual Motion Devices, and the Compass” (1959); Hill, “Al-Bīrūnī’s Mechanical Calendar”; Field & Wright, “Gears from the Byzantines”, *Annals of Science* 42 (1985).
- Museum of the History of Science, Oxford, inv. 48213; British Museum geomantic instrument; Science Museum Byzantine sundial-calendar.
- 《舊唐書·天文志上》；《宋史·輿服志一》；蘇頌《新儀象法要》。
- Needham, Wang & Price, *Heavenly Clockwork*, 2nd ed. (1986), pp. 31–57 and 77; Liú Xiānzhōu's reconstruction as cited there. Zhāng Yìnlín's 張蔭麟 reconstruction of the drum carriage.

## How it was made

Built by the author with Claude, Anthropic's AI model. Claude wrote the code and worked the model out from the works listed under Sources; the author set the question and directed the work. What is reconstructed, assumed or not yet checked is listed above and at the foot of the page.

## How to cite

Releases of this repository are archived on Zenodo, each with its own DOI. Please cite the release you used. https://doi.org/10.5281/zenodo.25786155 stands for all versions and always leads to the latest one, where the DOI of each version is listed. Version 1.0.0, for example:

> Huang, Patrick. 2026. *The shìpán and the Antikythera mechanism, side by side · 式盤與 Antikythera 並排模擬*, version 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.25786157

## Licence

MIT (see `LICENSE`). The fonts are loaded from Google Fonts and are not part of this repository.

## 中文說明

這一頁把 Antikythera 機械和西漢汝陰侯墓的六壬式盤放在同一個時刻上並排推演：拖搖柄按日、年走，拖天盤按時辰走，另一台跟到同一時刻。另附齒數比裡的曆法、中國的齒輪（水運渾象與劉仙洲的假設輪系、記里鼓車、蘇頌的報時輪），以及拜占庭與伊斯蘭世界的同類器物。哪些是推定、哪些尚未對原書，頁面最後與上面一節都有列出。單一 HTML 檔，直接用瀏覽器打開即可。

製作方式：本頁由作者與 Claude（Anthropic 的 AI 模型）合作完成。程式由 Claude 撰寫，模型由 Claude 依上列文獻推定；題目與取捨由作者決定。引用：各發行版存檔於 Zenodo，各有 DOI，請引用所用的那一版；https://doi.org/10.5281/zenodo.25786155 代表全部版本，總是通向最新一版，1.0.0 版是 https://doi.org/10.5281/zenodo.25786157 。授權：MIT（見 `LICENSE`）。
