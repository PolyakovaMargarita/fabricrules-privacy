# BIP: Robot Pet Games — public store pages

Static pages for **App Store** / **Google Play** (GitHub Pages).

## Files (flat — no folders)

| Page | File | Public URL |
|------|------|------------|
| Home | `index.html` | https://polyakovamargarita.github.io/fabricrules-privacy/ |
| Support | `support.html` | https://polyakovamargarita.github.io/fabricrules-privacy/support.html |
| Data deletion | `data-deletion.html` | https://polyakovamargarita.github.io/fabricrules-privacy/data-deletion.html |
| Privacy Policy | `privacy.html` | https://polyakovamargarita.github.io/fabricrules-privacy/privacy.html |
| AdMob sellers | `app-ads.txt` | see below (domain root) |

## Upload to GitHub

1. Open [fabricrules-privacy](https://github.com/PolyakovaMargarita/fabricrules-privacy).
2. In the repo root keep these files. Delete leftovers named `privacy` and `support` **without** `.html` (if they exist), and delete old `privacy/` / `support/` folders:

```
index.html
privacy.html
support.html
data-deletion.html
app-ads.txt
README.md
```

3. Settings → Pages → branch `main`, folder `/ (root)`.
4. Wait 1–2 minutes and open the links above.

### app-ads.txt (AdMob) — важно

AdMob crawls **`https://polyakovamargarita.github.io/app-ads.txt`** (корень домена),  
**не** `/fabricrules-privacy/app-ads.txt`.

Положите тот же файл `app-ads.txt` ещё и в репозиторий user-site  
[`PolyakovaMargarita.github.io`](https://github.com/PolyakovaMargarita/PolyakovaMargarita.github.io)  
(создайте репо с таким именем, если его нет → Settings → Pages → `main` / root).

Проверка: открыть в браузере  
https://polyakovamargarita.github.io/app-ads.txt  
Должна быть одна строка:

```text
google.com, pub-1605602622129198, DIRECT, f08c47fec0942fa0
```

Приложение уже опубликовано. После обновления страницы магазина повторно проверьте
привязку App Store / Google Play в AdMob и статус `app-ads.txt`.

## App Store Connect

- **Support URL** → `https://polyakovamargarita.github.io/fabricrules-privacy/support.html`
- **Privacy Policy URL** → `https://polyakovamargarita.github.io/fabricrules-privacy/privacy.html`

## Contact

margaritka251289@gmail.com
