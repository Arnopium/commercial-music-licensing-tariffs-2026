# Commercial background music licensing tariffs across 14 countries (2026-2027)

An open, source-linked dataset of official 2026 and 2027 background-music tariffs published by performing rights organizations (PROs) and neighboring-rights bodies across 14 countries, together with each jurisdiction's published position on purely AI-generated music.

Maintained by [Melodiza Ltd](https://melodiza.com) (Companies House CRN 17187133, London) and [Arno Villareal](https://www.linkedin.com/in/arnovillareal) under a **CC-BY-4.0** license.

- **Data files**: `data/pro_music_tariffs_2026.csv` and `data/pro_music_tariffs_2026.json`
- **Hugging Face mirror**: https://huggingface.co/datasets/melodiza/commercial-music-licensing-tariffs-2026
- **Zenodo PDF report & DOI**: https://doi.org/10.5281/zenodo.25594008

## Why this dataset exists

Hospitality and retail operators face radically different licensing rules from one country to the next. A 60-seat restaurant pays 21,120 NOK per year in Norway (TONO, Gramo, and the Performers' Fund), 1,994.64 AUD in Australia (OneMusic Gold streaming), 1,119.49 EUR in France (SACEM general tariff in a mid-sized town), or 255.88 EUR in Italy (SIAE plus neighboring rights).

Most public tariff PDFs are scattered across national portals, written in local languages, and updated once a year. This repository gathers verified 2026 and 2027 rate-card benchmarks into one structured CSV/JSON schema with direct links to each official source.

## Summary table (14 countries, 2026-2027)

| Country | Authors PRO | Neighboring rights / window | Pricing basis | Benchmark venue | Annual fee (local) | Official source |
|---|---|---|---|---|---:|---|
| France | SACEM | SPRE (collected by SACEM) | Seats (incl. terrace) + town size | Restaurant 31-60 seats, town 15k-50k | 1,119.49 EUR (excl. VAT, SACEM only) | [SACEM](https://www.clients.sacem.fr/autorisations) |
| Belgium | SABAM | PlayRight / SIMIM (Unisono) | Floor area (m2) + sector | Restaurant up to 100 m2 | 754.73 EUR (excl. VAT) | [Unisono](https://www.unisono.be/fr/support/licence-musique-libre-de-droits) |
| Netherlands | Buma/Stemra | Sena (separate billing) | Floor area (m2) + FTE | Retail up to 100 m2, up to 5 FTE | 310.64 EUR (excl. VAT) | [Buma/Stemra](https://bumastemra.nl/tarieven/) |
| United Kingdom | PRS for Music | PPL (PPL PRS / TheMusicLicence) | Seats / audible area + devices | Restaurant 60 seats, music player | 780.97 GBP (excl. VAT) | [PPL PRS](https://pplprs.co.uk/themusiclicence/sectors/restaurants-cafes/) |
| United States | ASCAP, BMI, SESAC, GMR | None for in-store background music | Fire-code occupancy | Restaurant 150 occupants (3 PROs) | 1,933.50 USD (+GMR from 500 USD) | [Colorado SOS 2026](https://www.coloradosos.gov/pubs/performingRights/Files/2026/2026ASCAPLicensingBook.pdf) |
| Australia | APRA AMCOS | PPCA (OneMusic Australia) | Indoor + outdoor seats | Restaurant 51-100 seats (Gold) | 1,994.64 AUD (incl. GST) | [OneMusic](https://assets.onemusic.com.au/images/PDFs/guides/Dining.pdf) |
| Canada | SOCAN | Re:Sound (Entandem) | Floor area + operating days | Restaurant 100 m2 | 233.23 CAD (excl. tax) | [Copyright Board](https://decisions.cb-cda.gc.ca/cb-cda/certified-homologues/en/522363/1/document.do) |
| Spain | SGAE | AGEDI / AIE | Floor area + TV screens | Bar 51-100 m2, no TV, year 2 (SGAE) | 224.76 EUR (excl. VAT) | [SGAE 2026](https://documentos-sgae.s3.eu-west-1.amazonaws.com/2026/Revision_SGAE_REVISION_Libro_tarifas_2025_v04sept-sin-hoteles+textos_2026_PRIMERA_REVISION_INDICE_18_MAYO.pdf) |
| Italy | SIAE | SCF (partly collected via SIAE) | Floor area + audio devices | Restaurant 75-250 m2, 1 player | 255.88 EUR (excl. VAT) | [SIAE](https://d2aod8qfhzlk6j.cloudfront.net/SITOIS/Permesso_Musica_Ambiente_8bb3bd83ef.pdf) |
| Portugal | SPA | PassMusica (AudioGest / GDA) | Venue type + capacity | Hospitality standard benchmark | 601.50 EUR (excl. VAT) | [PassMusica](https://servicolicenciamento.audiogest.pt/Licensing) |
| Denmark | Koda | Gramex (joint admin) | Venue type + capacity | Cafe standard annual licence | 10,861.00 DKK (excl. VAT) | [Koda](https://koda.dk/koeb-musiklicens/vaelg-din-musiklicens/restaurant-og-cafe) |
| Sweden | Stim | SAMI (separate billing) | Seats / area + open days | Restaurant 50 seats, 60 m2, 6 d/wk | 11,179.00 SEK (excl. VAT, 2027) | [Stim](https://stim.se/vanliga-fragor/stimlicens/vad-ar-skillnaden-pa-royaltyfri-musik-och-musik-fran-stim) |
| Norway | TONO | Gramo + Performers' Fund | Seats + area + open days | Restaurant 60 seats, 100 m2, 6 d/wk | 21,120.00 NOK (excl. VAT) | [TONO](https://en.tono.no/ki-assistert-musikk-har-opphavsrett-ki-generert-ikke/) |
| Finland | Teosto | Gramex (Musiikkiluvat) | Customer seating tiers | Restaurant 25-50 seats | 665.28 EUR (excl. VAT, 2027) | [Musiikkiluvat](https://www.musiikkiluvat.fi/en/general-terms-and-conditions/) |

## Three legal paths for commercial venues

Across all 14 jurisdictions, a commercial venue playing background music has three legal options:

1. **Collective-management repertoire**: playing radio, TV audio, or licensed commercial streaming services backed by PRO agreements, while paying the local PRO (and neighboring-rights body where applicable). Consumer streaming accounts (Spotify Personal, Apple Music, YouTube Premium) are restricted to private, non-commercial use under their terms of service and do not cover public-performance licensing.
2. **Independent human artists outside PROs**: licensing tracks directly from composers and producers who have never assigned their rights to any collecting society.
3. **Purely AI-generated music outside PRO repertoires**: playing original recordings created entirely by AI without protected human authorship. Multiple PROs, including SACEM (May 2025 documentation, page 7, which explicitly refuses to register purely AI-generated works) and TONO (published AI policy), state that purely AI-generated outputs cannot be registered in their copyright repertoires.

## How neighboring rights differ by country for AI-generated music

While copyright (authors' rights) follows a consistent rule across the 14 countries (no human author means no PRO copyright registration), neighboring rights (phonogram producers and performers) fall into three distinct statutory regimes:

- **No in-store neighboring right**: United States (no terrestrial/in-store public performance right for sound recordings).
- **Exclusive producer right or statutory exclusion of purely AI tracks**: United Kingdom (PPL), Australia (PPCA / OneMusic), Spain (AGEDI/AIE under TRLPI art. 105), Italy (SCF), Sweden (SAMI under Copyright Act section 47 and statement Ju2024/02104), Norway (Gramo 2025 annual report p. 22), and Netherlands (Sena, subject to ongoing Dutch litigation).
- **Statutory equitable remuneration or neutral prudent treatment**: France (SPRE), Belgium (Unisono equitable remuneration under art. XI.212 CDE), Canada (Re:Sound), Portugal (PassMusica), Denmark (Gramex), and Finland (Gramex). In these markets, venues should verify neighboring-rights obligations separately.

## Country guides and methodology

Full rate breakdowns, statutory citations, and sector tables (restaurants, cafes, bars, retail, hair salons, gyms, hotels) are published in local languages across the 16 regional guides at [melodiza.com](https://melodiza.com):

- France: [Tarif SACEM restaurant 2026](https://melodiza.com/tarif-sacem-restaurant) and [Alternatives à la SACEM](https://melodiza.com/alternative-sacem)
- Belgium: [Tarif SABAM / Unisono restaurant](https://melodiza.com/fr-be/tarif-sabam-restaurant) and [Alternative SABAM Unisono](https://melodiza.com/fr-be/alternative-sabam-unisono)
- Netherlands: [Buma-tarief horeca](https://melodiza.com/nl-nl/buma-tarief-horeca) and [Muziek zonder Buma/Stemra](https://melodiza.com/nl-nl/muziek-zonder-buma)
- United Kingdom: [PPL PRS restaurant licence cost](https://melodiza.com/en-gb/music-licence-cost-restaurant-cafe) and [PPL PRS alternatives](https://melodiza.com/en-gb/themusiclicence-alternatives)
- United States: [Restaurant music license cost](https://melodiza.com/en-us/music-license-cost-restaurant) and [Alternatives to ASCAP and BMI](https://melodiza.com/en-us/alternatives-to-ascap-bmi)
- Australia: [OneMusic restaurant licence cost](https://melodiza.com/en-au/onemusic-licence-cost-restaurant) and [OneMusic alternatives](https://melodiza.com/en-au/onemusic-alternative)
- Canada: [Music without SOCAN or Entandem](https://melodiza.com/en-ca/music-without-socan) and [Tarif SOCAN (FR-CA)](https://melodiza.com/fr-ca/tarif-socan)
- Spain: [Tarifa SGAE bar](https://melodiza.com/es-es/tarifa-sgae-bar) and [Alternativa a la SGAE](https://melodiza.com/es-es/alternativa-sgae)
- Italy: [Tariffa SIAE ristorante](https://melodiza.com/it-it/tariffa-siae-ristorante) and [Alternativa alla SIAE](https://melodiza.com/it-it/alternativa-siae)
- Portugal: [Licença SPA e PassMúsica restaurante](https://melodiza.com/pt-pt/licenca-spa-restaurante) and [Alternativa à SPA e PassMúsica](https://melodiza.com/pt-pt/alternativa-spa-passmusica)
- Denmark: [Koda-afgift café](https://melodiza.com/da-dk/koda-afgift-cafe) and [Koda alternativ](https://melodiza.com/da-dk/koda-alternativ)
- Sweden: [Stim-avgift restaurang](https://melodiza.com/sv-se/stim-avgift-restaurang) and [Musik utan Stim](https://melodiza.com/sv-se/musik-utan-stim)
- Norway: [TONO-avgift restaurant](https://melodiza.com/nb-no/tono-avgift-restaurant) and [Musikk uten TONO](https://melodiza.com/nb-no/musikk-uten-tono)
- Finland: [Teosto-maksu ravintola](https://melodiza.com/fi-fi/teosto-maksu-ravintola) and [Musiikki ilman lupaa](https://melodiza.com/fi-fi/musiikki-ilman-lupaa)

## Quick usage (Python)

```python
import pandas as pd

df = pd.read_csv("data/pro_music_tariffs_2026.csv")
print(df[["country_code", "authors_pro", "benchmark_annual_fee_local", "currency"]])
```

## Citation

If you use this dataset in research, journalism, or software documentation:

```bibtex
@dataset{melodiza_pro_tariffs_2026,
  author       = {Melodiza Ltd},
  title        = {Commercial Background Music Licensing Tariffs Across 14 Countries (2026-2027)},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.25594008},
  license      = {CC-BY-4.0},
  url          = {https://doi.org/10.5281/zenodo.25594008}
}
```

*Disclaimer: Figures reflect official tariffs published for 2026 or 2027 at the time of compilation (December 2026). This repository is provided for informational and research purposes and does not constitute legal advice.*
