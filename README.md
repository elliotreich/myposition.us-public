# Civic Bridge — case study (production source remains private)

**Live product:** [myposition.us](https://myposition.us)
**Private source:** `myposition.us` (Python, FastAPI — 613k Python) — not public. This repo is the public legibility layer.

Civic Bridge is a nonpartisan tool that lets Americans write a message once and route it to their House member and both Senators. Delivery is strategy-based: a separately verified direct workflow may submit, while current evidence routes offices through an explicit official-origin session — with an honest receipt, not a false “sent.”

> Your voice, routed to Congress with an honest receipt.

## How to verify

```bash
curl https://myposition.us/healthz
curl https://myposition.us/robots.txt | head

# Frontend: https://myposition.us/
# Routes: /, /about, /privacy, /contact
```

All routes are declared in private `app.py` (FastAPI) and verified live via HTTP 200. There is no `sitemap.xml` by design — only 5 indexable static pages, so crawling is trivial; robots points at `/api/` as disallow.

## How it works

1. **Write** your message once
2. **Find** your district via ZIP+4 (official sources)
3. **Route** to 3 offices (House + 2 Senate) via each member’s official contact form strategy
4. **Receipt** — strategy receipt with what was verifiably submitted vs what requires official-origin session

See private `DESIGN.md` and `current-state-audit-2026-08-08.md` for the delivery-boundary audit.

## Architecture (excerpt)

```
app.py              — FastAPI, 5 public pages + /api/* + /healthz + /robots.txt
router.py           — office routing
official_session.py — official-origin session handling
engine/             — message/strategy engine
templates/          — Jinja
tests/              — pytest
```

- **Delivery boundary:** distinguishes verifiably delivered vs “needs_user_verification” — never claims an email was sent when it wasn’t
- **Strategy:** per-office contact-form mapping, with explicit `Disallow: /api/` in `robots.txt`

## Data & provenance

- **House/Senate lookups:** official sources via ZIP+4, with `37b9c48` style pilot gates
- **Privacy:** no account, 114 tests in private cover hardening

## Tests & Maintenance

```bash
# In private checkout
pytest -q
python app.py  # FastAPI dev
```

Port envs: see `config.py` and `pytest.ini`.

## Source boundaries

Private `myposition.us` remains private (live routing, operational workflow). This docs repo is MIT and is the portfolio surface — verify via the live product.

## License

MIT

## Links

- Private: `myposition.us` (Python 613k, pushed 2026-08-17)
- Live: https://myposition.us
