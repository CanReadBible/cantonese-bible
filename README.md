# 粵讀聖經 Can Read Bible

香港粵語聖經經文，收錄主版、次經及天主教版嘅繁體和簡體正文。

[閱讀主版](https://canread.bible/) · [閱讀天主教版](https://canread.bible/catholic/) · [閱讀次經](https://canread.bible/apocrypha/) · [公開資料及 API](https://canread.bible/data/)

## 2026 年 12 月 30 日更新

[更新日誌及逐卷統計](CHANGELOG.md) · [翻譯原則增補](https://github.com/CanReadBible/translation-methodology) · [下載全部檔案](https://github.com/CanReadBible/cantonese-bible/archive/refs/heads/main.zip) · [SHA-256 校驗值](SHA256SUMS)

| 版本 | 卷數 | 章或分部 | 正文 | 譯註或原稿 | 修訂前後對照 |
|---|---:|---:|---|---|---|
| 主版 | 66 | 1,189 | [繁](main-Hant.jsonl) · [簡](main-Hans.jsonl) | [繁](main-Hant-notes.jsonl) · [簡](main-Hans-notes.jsonl) | [逐筆對照](changes-main.jsonl) |
| 次經 | 13 | 174 | [繁](apocrypha-Hant.jsonl) · [簡](apocrypha-Hans.jsonl) | [繁](apocrypha-Hant-notes.jsonl) · [簡](apocrypha-Hans-notes.jsonl) | [逐筆對照](changes-apocrypha.jsonl) |
| 天主教版 | 73 | 1,335 | [繁](catholic-Hant.jsonl) · [簡](catholic-Hans.jsonl) | [繁](catholic-Hant-notes.jsonl) · [簡](catholic-Hans-notes.jsonl) | [逐筆對照](changes-catholic.jsonl) |

## 點樣讀取

檔案採用 UTF-8 JSON Lines，每行一個 JSON 物件。較大檔案請下載後開啟。

- 正文每行一章或一個分部。用 `book`、`chapter` 定位，`verses` 按原來次序排列，`url` 指向網站來源。
- 主版及次經用 `verse`。天主教版保留思高章節編排，用 `display_label` 顯示節號，用 `id` 對照修訂。合節、缺底本及跳號記錄保留原有狀態。
- 馬可福音／馬爾谷福音第 16 章嘅無節號短結尾存放喺 `unnumberedSegments`，按 `beforeVerse` 定位。
- 主版譯註逐章、天主教版譯註逐卷收錄。次經附帶各分部嘅完整 Markdown，保留題記及來源說明。
- `changes-*.jsonl` 每行一筆修訂，`Hant` 及 `Hans` 各有 `before` 同 `after` 欄位。首發記錄無日期，之後嘅修訂按次序附加，用 `date` 標明日期。

## 授權與引用

粵讀聖經 Can Read Bible 原創譯文採用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。引用時請註明「粵讀聖經 Can Read Bible」、版本、經文位置、來源網址及任何修改。第三方資料按各自條款使用。
