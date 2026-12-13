# NumKong · ספרייה חישובית

[חזרה למפת המאגר](../../../CODE_ATLAS.md) · [תיקיות מימוש](MODULES.md) · [עץ מלא](TREE.txt) · [מפתח נתיבים](paths.tsv) · [הצהרות נבחרות](symbols.tsv)

**davidpovarsky/NumKong** · [עץ הגרסה](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/) · 576 נתיבים

`vreader-spm-link-fix-7.8.2` · `6904348d319bf573e95a7a38259155a78d0e7320`

מקור ההשוואה — [ashvardanian/NumKong](https://github.com/ashvardanian/NumKong/tree/de20ea8b63476a5e701fd4f266bcf6405bd7edb1) · de20ea8b63476a5e701fd4f266bcf6405bd7edb1

## משימה לדוגמה · בחינת פעולת מרחק חדשה

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| פעולות מרחק | [`include/numkong/spatial`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/spatial) | [`include/numkong/spatial/rvv.h`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/spatial/rvv.h)  | נתיב משותף שהשתנה |
| חישוב מרובה | [`include/numkong/spatials`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/spatials) | [`include/numkong/spatials/rvv.h`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/spatials/rvv.h)  | נתיב משותף שהשתנה |
| בדיקות נכונות | [`test`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/test) | [`test/test.mjs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test.mjs) [assertAlmostEqual](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test.mjs#L28) | ללא התאמה במקור |
| מדידות ביצועים | [`bench`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/bench) | [`bench/bench.js`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/bench/bench.js) [angular](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/bench/bench.js#L8) | ללא התאמה במקור |

לבעיית קישור ב־VReader התחילו בתיאור החבילה ובצרכן. שמרו מימושים מקוריים. בדיקות דיוק וביצועים הן בדיקות נפרדות.

## איפה משלבים שינוי

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| מכפלה פנימית | [`include/numkong/dot`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/dot) | [`include/numkong/dot/rvv.h`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/dot/rvv.h)  | נתיב משותף שהשתנה |
| המרות | [`include/numkong/cast`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/cast) | [`include/numkong/cast/rvv.h`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/include/numkong/cast/rvv.h)  | נתיב משותף שהשתנה |
| ממשק Rust | [`rust`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/rust) | [`rust/set.rs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/rust/set.rs) [nk_hamming_u1](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/rust/set.rs#L13) | נתיב משותף שהשתנה |
| ממשק Python | [`python`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/python) | [`python/each.h`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/python/each.h)  | נתיב משותף שהשתנה |
| שילוב SwiftPM | [`Package.swift`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/Package.swift) | ↩  | נתיב משותף שהשתנה |

הטבלה מתארת סדר בדיקה מומלץ. הדוגמאות בתיקיות הן נקודות עיון. התאימו את השינוי למחלקה או לממשק הקיימים לאחר בדיקת הקריאות והבעלות.

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים. קראו את הוראות המאגר והוראות התיקיות החלות על הקובץ. [`AGENTS.md`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/AGENTS.md)
2. השוו את שורות היעד למקור ולהיסטוריה. שמרו את קוד המקור ואת החוזים הקיימים. הרחבה מקומית שייכת לשכבת הפורק. נתיב חדש או שונה אינו הוכחת בעלות.
3. ודאו שהקובץ נכלל ביעד, בחבילה או ברישום הנכון. [`Cargo.toml`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/Cargo.toml) · [`package.json`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/package.json) · [`Package.swift`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/Package.swift) · [`pyproject.toml`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/pyproject.toml) · [`javascript/@numkong-linux-x64/package.json`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/javascript/%40numkong-linux-x64/package.json) · [`javascript/@numkong-win32-x64/package.json`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/javascript/%40numkong-win32-x64/package.json) · [`javascript/@numkong-darwin-x64/package.json`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/javascript/%40numkong-darwin-x64/package.json)
4. התחילו בבדיקה הקרובה לפעולה, שחזרו את המקרה המקורי והוסיפו מקרה גבול. [`test`](https://github.com/davidpovarsky/NumKong/tree/6904348d319bf573e95a7a38259155a78d0e7320/test) · [`test/test.mjs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test.mjs) · [`test/test_dot.py`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test_dot.py) · [`test/test_set.py`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test_set.py) · [`test/test_base.py`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test_base.py)
5. ודאו שההפרש כולל רק את השינוי שלכם. תעדו גרסה, קבצים ובדיקות בפועל.

```sh
git status --short --branch
git rev-parse HEAD
git log -5 --oneline -- "include/numkong/spatial"
git diff --check
```

## עץ ברמה העליונה

```text
  .github/  (17)
  .vscode/  (5)
  AGENTS.md
  Cargo.toml
  Package.swift
  bench/  (31)
  c/  (28)
  cmake/  (18)
  golang/  (15)
  include/  (266)
  javascript/  (18)
  package.json
  probes/  (40)
  pyproject.toml
  python/  (26)
  rust/  (18)
  scripts/  (1)
  swift/  (7)
  test/  (56)
```

## אינדקס לפי שמות ונתיבים

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| מימוש נוסף | 356 | [`rust/set.rs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/rust/set.rs) · [`rust/cast.rs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/rust/cast.rs) |
| בנייה וכלים | 30 | [`Package.swift`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/Package.swift) · [`.spi.yml`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/.spi.yml) |
| בדיקות | 87 | [`test/test.cpp`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test.cpp) · [`test/test.mjs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/test/test.mjs) |
| מודלים וחוזים | 5 | [`python/types.h`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/python/types.h) · [`rust/types.rs`](https://github.com/davidpovarsky/NumKong/blob/6904348d319bf573e95a7a38259155a78d0e7320/rust/types.rs) |

העץ משקף את גרסת המקור שלפני הוספת המדריך. הסיווג האוטומטי הוא כלי איתור. סימוני ההצהרות נלקחו מסריקה טקסטואלית של קובצי מפתח לפי מזהה Git. היקף הבדיקות במדריך הוא המלצה בלבד.
