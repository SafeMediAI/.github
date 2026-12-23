<div align="center">

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/wordmark-dark.png">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/wordmark-light.png" width="330" alt="Safe Media AI">
</picture>
</p>

**We build AI for regulated work in law, health, finance and the public sector.<br>Our first product, DeclassifAI, finds personal data in documents, photos and video and removes it from the file.**

[![product: DeclassifAI](https://img.shields.io/badge/product-DeclassifAI-0a6b76)](https://declassifai.com)
[![processed in: Norway](https://img.shields.io/badge/processed_in-Norway-0a6b76)](https://declassifai.com/security)
[![API: documentation](https://img.shields.io/badge/API-documentation-0a6b76)](https://declassifai.com/developers)
[![service: status](https://img.shields.io/badge/service-status-0a6b76)](https://status.declassifai.com)

[How it works](#how-it-works) · [What it finds](#what-it-finds) · [Photos and video](#photos-and-video) · [Where files go](#where-your-files-go) · [API](#for-developers) · [The company](#the-company) · [Contact](#contact)

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/still-phone-dark.webp">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/still-phone-light.webp">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/still-dark.webp">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/still-light.webp">
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/hero-phone-dark.webp">
  <source media="(max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/hero-phone-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/hero-dark.webp">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/hero-light.webp" width="100%" alt="DeclassifAI at work on an invented letter. Seven pieces of personal data are found and marked, one is left out, the other six are redacted, and the pasted text has empty gaps where they were.">
</picture>
</p>

<sub>An invented letter. The name, the address, the numbers and the municipality are made up.</sub>

</div>

## DeclassifAI

Access requests, case files and recordings often have to be shared, and they are full of personal data. DeclassifAI marks it, a person decides what goes, and the text is taken out of the file together with the hidden text layer and the metadata.

A black box drawn over a PDF leaves the text underneath, where anyone can copy it out. You can test a document redacted with DeclassifAI yourself: select the line, copy it, and paste it into a note.

<p>
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tiles-phone-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tiles-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tiles-dark.svg">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tiles-light.svg" width="100%" alt="DeclassifAI in numbers. 59 types of personal data in text. 15 file formats. 3 detection engines. 13 interface languages. Photos kept for 2 hours at most and video for 24 hours. No documents saved in a database or in file storage.">
</picture>
</p>

## How it works

1. **Add files.** One or many at a time. The app works on a copy and leaves your original as it is.
2. **Find.** Choose the types of personal data that matter and the engines that look for them. You can also search for a word, or describe what you are looking for in your own words with AI search.
3. **Decide.** Every finding is a suggestion, marked in the colour of its type. Keep it, leave it out, or add your own by selecting text or drawing a box.
4. **Redact.** The text you chose is removed from the file itself.
5. **Download.** Documents come back in their own format, and several files come as one zip.

Automatic detection can miss things, so a person should go through every file before it is shared. The whole workflow can be done with the keyboard alone, in light or dark mode.

### What it finds

<p>
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/types-phone-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/types-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/types-dark.svg">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/types-light.svg" width="100%" alt="The 59 types of personal data in six families. Person 25, ID number 21, contact 7, place 3, vehicle 2, organisation 1.">
</picture>
</p>

The list covers Norwegian formats such as fødselsnummer, organisation numbers, bank account numbers, addresses and licence plates written in text. It also covers the special categories in GDPR article 9, such as health, religious belief and trade union membership.

### Three engines

You choose the engines for each run, and several can work together.

| Engine | What it is | Where the text is read |
| --- | --- | --- |
| **Fast** | Our own Norwegian model, and the quickest | On our servers in Norway East |
| **Standard** | A GLiNER model we fine-tuned | On our servers in Norway East |
| **Advanced** | gpt-4o in Azure OpenAI, for text where the context decides. Off until you switch it on | By Microsoft in Norway East, reached only from our private network |

Twelve pattern rules for identity numbers, account numbers, email addresses, phone numbers and similar run whichever engine you choose.

### Photos and video

<p>
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tracks-phone-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tracks-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tracks-dark.svg">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/tracks-light.svg" width="100%" alt="A drawn video frame with three people. Person 1 stays visible, person 2 has a solid cover, person 3 is pixelated. A timeline shows when each person is in the clip.">
</picture>
</p>

<sub>Illustration. The people are drawn.</sub>

DeclassifAI finds faces, people and vehicles, and follows them through a clip as tracks. You decide which tracks stay visible and which are covered with a solid fill, pixels or blur, and a timeline lets you check every second before export. It finds where a person is in the picture and does not identify who it is.

### File formats

| Files | Formats |
| --- | --- |
| **Documents** | PDF (also scanned), Word, Excel, PowerPoint, plain text, Markdown, CSV, HTML, email (EML), JSON |
| **Photos** | JPEG, PNG, WebP |
| **Video** | MP4, WebM |

## Where your files go

<p>
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/path-phone-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/path-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/path-dark.svg">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/path-light.svg" width="100%" alt="Your browser sends the file over HTTPS to Microsoft Azure, Norway East. There the text is read and redacted, Fast and Standard run on our servers, and photos and video are searched. Azure OpenAI is used only when you choose Advanced or AI search. The redacted copy comes back to you.">
</picture>
</p>

<p>
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/keep-phone-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/keep-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/keep-dark.svg">
  <img src="https://raw.githubusercontent.com/SafeMediAI/.github/main/profile/assets/keep-light.svg" width="100%" alt="How long files are kept. Documents are not saved in a database or in file storage. Photos are deleted within 2 hours of upload and video within 24 hours.">
</picture>
</p>

- **In Norway:** files are processed in Microsoft Azure's Norway East region.
- **No training:** your files are never used to train models.
- **Encryption:** connections to the service use HTTPS, and stored data is encrypted at rest.

The [security page](https://declassifai.com/security) and the [privacy policy](https://declassifai.com/privacy) have the details, including who our suppliers are.

## For developers

The same detection and redaction is available as a REST API at `api.declassifai.com`. This request looks for names, national ID numbers and health information in a letter:

```sh
curl -X POST https://api.declassifai.com/batch/text \
  -H "raw-api-key: $DECLASSIFAI_API_KEY" \
  -F "files=@letter.pdf" \
  -F 'categories=["PERSON", "NATIONAL_ID", "HEALTH"]' \
  -F 'engines=["fast", "standard"]' \
  -F 'text=true'
```

Each finding comes back with its category, the engines that found it and a score:

```json
{
  "original_text": "Kari Nordmann",
  "category": "PERSON",
  "engines": ["fast"],
  "score": 0.91
}
```

Send the file and the findings you kept to `POST /redact`, and you get the redacted file back. The [API documentation](https://declassifai.com/developers) covers every route, all 59 category ids and the error codes. A key needs an active plan, so [contact us](https://declassifai.com/contact) to get started.

## The company

Safe Media AI AS is based in Gjøvik, Norway. DeclassifAI began as a project at NTNU in Gjøvik. The company won NTNU's Eureka Prize in 2025 and is funded by Innovation Norway.

We are taking on pilot customers in the public sector, law firms and the security industry. Send us samples similar to the material you redact today, and we will go through the results with you. If they hold real personal data, we agree on a data processing agreement first.

DeclassifAI is sold as a yearly licence or as pay per use, on a quote that fits what you need.

### From our blog

- [How to redact a PDF properly, and check that it worked](https://safemediai.com/blog/how-to-redact-a-pdf)
- [Redacting documents for an innsynskrav: personal data under the Norwegian Freedom of Information Act](https://safemediai.com/blog/sladding-innsynskrav-offentleglova)
- [AI hallucinations in legal workflows: building verifiable pipelines](https://safemediai.com/blog/ai-hallucinations-legal-workflows)

## Contact

- **Ask for a quote or a demo:** [declassifai.com/contact](https://declassifai.com/contact)
- **Everything else, security reports included:** [support@safemediai.no](mailto:support@safemediai.no)
- **Follow us:** [LinkedIn](https://www.linkedin.com/company/safemediai)

If you have found a vulnerability, please give us reasonable time to fix it before you make it public.

<sub>Safe Media AI AS · Gjøvik, Norway · Org. no. 936 227 821<br>The source code of DeclassifAI is private. This repository holds the page you are reading.</sub>
