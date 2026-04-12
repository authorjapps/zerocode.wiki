# Migration Guide: `ignoreHeader` --> `withHeaders`

**Affects:** Parameterized CSV scenarios | **Deprecated in:** v1.4.0 | **Removed in:** v1.4.1
- See detailed ACs in this issue https://github.com/authorjapps/zerocode/issues/743
- See this PR whic implements this change https://github.com/authorjapps/zerocode/pull/755

---

## What's changing and why

`ignoreHeader` had confusing double-negative logic (`ignoreHeader: false` to *enable* headers).  
The new `withHeaders` field says exactly what it does, so easy to interpret and use.

---

## Migration Steps

**Step 1 — Search** your scenario files (`.json` / `.yaml`) for `ignoreHeader`.

**Step 2 — Replace** using this mapping:

| Remove | Replace with | Meaning |
|---|---|---|
| `"ignoreHeader": false` | `"withHeaders": true` | First CSV row is a header |
| `"ignoreHeader": true` | `"withHeaders": false` | First CSV row is data |

**Step 3 — Verify** your scenarios run as before. 

No other changes needed for existing index-based params (`${0}`, `${1}` etc.) — they are unaffected.

---

## Using Named Parameters (new in v1.4.0)

Once migrated, you can reference CSV columns by name instead of index:

```json
"parameterized": {
    "withHeaders": true,
    "csvSource": "test-data/users.csv"
}
```

Then in your steps:

```json
"url": "/users/${PARAM.username}",
"assertions": {
    "name": "${PARAM.fullname}",
    "id":   "(int)${PARAM.userid}"
}
```

---

## Timeline

| Version | Status |
|---|---|
| v1.3.46 and below | `ignoreHeader` only |
| **v1.4.0** | `withHeaders` introduced — `ignoreHeader` **deprecated** (still works, logs a warning) |
| **v1.4.1+** | `ignoreHeader` **removed** — migrate before upgrading |

---

## Need help?

Open an [issue](https://github.com/authorjapps/zerocode/issues/new/choose) or start a [Discussion](https://github.com/authorjapps/zerocode/discussions) if you run into any migration problems.
