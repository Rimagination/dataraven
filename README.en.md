# 🦅 DataRaven | 数鸦

[简体中文](./README.md) · **English**

**[Search DataRaven](https://dataset.scansci.com/)** for research datasets and data papers across repositories such as Zenodo and Figshare. Filter by year, inspect source records and export citations.

## Quick start

To find satellite temperature data for an urban heat island study, select only **公开数据文件** (Public data files) and try this query.

```text
urban heat island satellite temperature
```

Open a candidate record and check geographic coverage, observation dates and spatial resolution at the source. Narrow broad results with a city name or a year filter.

## Choose a source

| Goal | Filter | What to check |
| --- | --- | --- |
| Find reusable files | 公开数据文件 | Check the version and license in Zenodo, Figshare, Dryad, PANGAEA or ScienceDB. |
| Understand collection and quality control | 数据期刊 (Data journals) | Read data descriptions in journals such as *Scientific Data*, *Earth System Science Data* and *Big Data Research*. |
| See how researchers used the data | 综合学术期刊 (General journals) | Sort by relevance or citations and read the methods. |

For Chinese sources, the site also links to Findata and the National Data Administration.

## Citations and reuse

Copy GB/T 7714 or APA citations, or save a BibTeX entry. Check the author, year and DOI before citing. A dataset and the paper describing it can have separate identifiers. Refer to the source record for download, reuse and redistribution terms.

## Implementation and deployment

[`index.html`](index.html) uses HTML5, vanilla JavaScript and Tailwind CSS from a CDN. GitHub Pages serves the static app. The browser sends queries directly to third-party services. DataCite supplies repository records, OpenAlex powers paper searches and a journal list narrows data-paper results. Crossref provides recent data articles.

## Author and license

Liang Ren · Tsinghua University · [rl23@mails.tsinghua.edu.cn](mailto:rl23@mails.tsinghua.edu.cn)

The project uses the MIT license. Individual datasets have their own terms.
