<p align="center">
  <a href="https://scrapfly.io/scrapers/similarweb"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Similarweb Scraper for Python. Website traffic and comparisons." width="100%">
  </picture></a>
</p>

# Similarweb Scraper for Python

Use `scrape_website` for a list of domains. Choose `scrape_website_compare` for a comparison between sites.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-similarweb) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/similarweb-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [similarweb.py](similarweb.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_sitemaps` | `url` | None |
| `scrape_trendings` | `urls` | None |
| `scrape_website` | `domains` | None |
| `scrape_website_compare` | `first_domain`, `second_domain` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_website '{"domains": ["DOMAINS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_website`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "interests": {
        "type": "object",
        "properties": {
          "interestedWebsitesTotalCount": {"type": "integer"},
          "topInterestedCategories": {"type": "array", "items": {"type": "string"}}
        }
      },
      "competitors": {
        "type": "object",
        "properties": {
          "topSimilarityCompetitors": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "domain": {"type": "string"},
                "icon": {"type": "string"},
                "visitsTotalCount": {"type": "integer"},
                "categoryId": {"type": "string"},
                "categoryRank": {"type": ["integer", "null"]},
                "affinity": {"type": "number"},
                "isDataFromGa": {"type": "boolean"}
              }
            }
          }
        }
      },
      "searchesSource": {
        "type": "object",
        "properties": {
          "organicSearchShare": {"type": "number"},
          "paidSearchShare": {"type": "number"},
          "keywordsTotalCount": {"type": "number"}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_sitemaps</code> · sitemap URLs</summary>

URLs listed in the sitemap.

```json
{"type": ["array", "null"], "items": {"type": "string"}}
```

</details>

<details>
<summary><code>scrape_trendings</code> · name, url, list</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "url": {"type": "string"},
      "list": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "@type": {"type": "string"},
            "position": {"type": "integer"},
            "item": {
              "type": "object",
              "properties": {
                "@type": {"type": "string"},
                "name": {"type": "string"},
                "url": {"type": "string"}
              }
            }
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_website_compare</code> · overview</summary>

Each key is a domain. Its value contains the site overview.

```json
{
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "properties": {
      "overview": {
        "type": "object",
        "properties": {
          "description": {"type": "string"},
          "countryAlpha2Code": {"type": "string"},
          "globalRank": {"type": ["integer", "null"]},
          "globalRankChange": {"type": "integer"},
          "countryRank": {"type": ["integer", "null"]},
          "countryRankChange": {"type": "integer"},
          "categoryRank": {"type": ["integer", "null"]}
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/similarweb-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
