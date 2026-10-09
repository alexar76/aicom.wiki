# Languages

## GitHub wiki: English only

This wiki ([alexar76/aicom/wiki](https://github.com/alexar76/aicom/wiki)) is **English-only**. Russian, Spanish, French, and Chinese material lives in the main repository under `docs/`.

## Optional docs companions (repository)

| Language | Full guides in repo |
|----------|---------------------|
| **Russian** | [`USER_GUIDE.ru.md`](https://github.com/alexar76/aicom/blob/main/docs/USER_GUIDE.ru.md), [`FAQ.ru.md`](https://github.com/alexar76/aicom/blob/main/docs/FAQ.ru.md), [`quickstart-ecosystem-deploy.ru.md`](https://github.com/alexar76/aicom/blob/main/docs/quickstart-ecosystem-deploy.ru.md) |
| **Spanish** | [`USER_GUIDE.es.md`](https://github.com/alexar76/aicom/blob/main/docs/USER_GUIDE.es.md), [`FAQ.es.md`](https://github.com/alexar76/aicom/blob/main/docs/FAQ.es.md), [`quickstart-ecosystem-deploy.es.md`](https://github.com/alexar76/aicom/blob/main/docs/quickstart-ecosystem-deploy.es.md) |
| **French** | [`USER_GUIDE.fr.md`](https://github.com/alexar76/aicom/blob/main/docs/USER_GUIDE.fr.md), [`FAQ.fr.md`](https://github.com/alexar76/aicom/blob/main/docs/FAQ.fr.md), [`quickstart-ecosystem-deploy.fr.md`](https://github.com/alexar76/aicom/blob/main/docs/quickstart-ecosystem-deploy.fr.md) |
| **Chinese** | [`USER_GUIDE.zh.md`](https://github.com/alexar76/aicom/blob/main/docs/USER_GUIDE.zh.md), [`FAQ.zh.md`](https://github.com/alexar76/aicom/blob/main/docs/FAQ.zh.md), [`quickstart-ecosystem-deploy.zh.md`](https://github.com/alexar76/aicom/blob/main/docs/quickstart-ecosystem-deploy.zh.md) |

Oracle family i18n: [`oracles/docs/ru.md`](https://github.com/alexar76/oracles/blob/main/docs/ru.md) · [`oracles/docs/es.md`](https://github.com/alexar76/oracles/blob/main/docs/es.md)

## Product UI (en / ru / es / fr / zh)

Separate from wiki locale — shared `marketing_locale` in browser localStorage:

| Surface | How |
|---------|-----|
| **Storefront** | Globe switcher · `NEXT_PUBLIC_MARKETING_LOCALE=es` → [`marketing-es.ts`](https://github.com/alexar76/aicom/blob/main/web/frontend/lib/marketing-es.ts) |
| **In-app docs** `/docs` | Globe **EN / RU / ES / FR / ZH** — language packs [`web/frontend/language-packs/docs/`](https://github.com/alexar76/aicom/blob/main/web/frontend/language-packs/docs/) (regenerate: `python3 scripts/generate_docs_i18n.py`) |
| **Admin panel** | In-app language switcher (en, ru, es, fr, zh) |
| **Support (Lumen)** | Replies respect user `locale` including `es` |
| **Desktop SKUs** | Per-app JSON packs under `{sku}/language-packs/` |

You can run a **Spanish storefront** and **Russian `/docs`** with an **English wiki** — by design.
