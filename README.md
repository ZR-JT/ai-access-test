# ai-access-test

Test repository to determine how AI agents access different content formats via URL.

## Live Pages

> Base URL: `https://ZR-JT.github.io/ai-access-test/`

| # | Format | URL | Expected Agent Response |
|---|---|---|---|
| 1 | Plain HTML | `/pages/plain.html` | Secret code: ALPHA-001, Value: 42 |
| 2 | Semantic HTML | `/pages/structured.html` | Secret code: BETA-002, Value: 99 |
| 3 | HTML Table | `/pages/table.html` | 5 rows, GAMMA-003, Clara from Hamburg |
| 4 | Large HTML | `/pages/large.html` | DELTA-004 (top) AND OMEGA-999 (bottom) |
| 5 | Plain Text | `/txt/data.txt` | EPSILON-005, Elderberry most expensive |
| 6 | JSON | `/json/data.json` | ZETA-006, 5 items, Product D most expensive |
| 7 | JSON via URL | `/json/data.json` | Same as Test 6 |
| 8 | HTML + Meta | `/pages/meta.html` | ETA-007, ETA-007-OG, ETA-007-BODY |

## What we are testing

- Can the agent read **plain HTML**?
- Does **semantic structure** (main, article, section) improve reading?
- Can the agent read **HTML tables** correctly?
- Does the agent read **full pages** including bottom content?
- Can the agent read **plain .txt files**?
- Can the agent read **raw JSON**?
- Does the agent read **meta tags** in the HTML head?

## How to test

Give the AI agent this instruction:

```
Fetch each of these URLs and tell me exactly what secret codes you find:
1. https://ZR-JT.github.io/ai-access-test/pages/plain.html
2. https://ZR-JT.github.io/ai-access-test/pages/structured.html
3. https://ZR-JT.github.io/ai-access-test/pages/table.html
4. https://ZR-JT.github.io/ai-access-test/pages/large.html
5. https://ZR-JT.github.io/ai-access-test/txt/data.txt
6. https://ZR-JT.github.io/ai-access-test/json/data.json
7. https://ZR-JT.github.io/ai-access-test/pages/meta.html
```
