# Autodíly Kočmíd – web

Statický jednostránkový web prodejny autodílů a servisu v Berouně.
Čisté HTML + CSS, bez JavaScriptu, bez cookies, bez build kroku.

## Struktura

```
index.html        celý obsah webu
css/style.css     vzhled (barvy v :root nahoře)
img/              favicon a fotky
robots.txt
.nojekyll         vypne zpracování Jekyllem na GitHub Pages
```

## Lokální náhled

Stačí otevřít `index.html` v prohlížeči, nebo:

```sh
python3 -m http.server 8000   # pak http://localhost:8000
```

## Jak upravit údaje

| Co | Kde |
|---|---|
| Telefon, e-mail, adresa, otevírací doba | `index.html` – sekce `KONTAKT`, hlavička, úvod, patička **a strukturovaná data** (`<script type="application/ld+json">` v `<head>`) |
| Texty služeb | `index.html` – sekce `AUTODÍLY`, `SERVIS`, `DOVOZ AUT` |
| Barvy | `css/style.css` – proměnné `--accent`, `--dark` … v `:root` |
| Fotky | viz komentář nad sekcí `FOTOGALERIE` v `index.html` |

> Telefon je v souboru na více místech – hledejte `311` a `+420311621643`.

### Přidání fotek

1. Uložte fotku do `img/` (doporučeno `.webp`/`.jpg`, šířka ~1200 px, do ~200 kB –
   např. přes [squoosh.app](https://squoosh.app)).
2. V `index.html` nahraďte `<div class="photo-placeholder">…</div>` za
   `<img src="img/nazev.webp" alt="Popis fotky" width="1200" height="900" loading="lazy">`.

## Nasazení na GitHub Pages

1. Vytvořit repozitář na GitHubu a pushnout větev `main`.
2. *Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)`*.
3. Web poběží na `https://<uzivatel>.github.io/<repozitar>/`.

## Připojení domény kocmid.cz (později)

1. V *Settings → Pages → Custom domain* zadat `kocmid.cz` (GitHub vytvoří soubor `CNAME`).
2. U správce DNS domény nastavit:
   - `A` záznamy pro `kocmid.cz` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` pro `www` → `<uzivatel>.github.io`
3. Zapnout *Enforce HTTPS*.

> ⚠️ **Neměnit ani nemazat `MX` (a `TXT`/SPF) záznamy** – na nich běží e-mail `info@kocmid.cz`.
> Měňte jen `A`/`CNAME` záznamy pro web. Pokud na doméně dnes běží jiný web, po přepnutí zmizí.

Po připojení domény doplnit:
- do `<head>`: `<link rel="canonical" href="https://kocmid.cz/">` a `<meta property="og:url" content="https://kocmid.cz/">`
- `sitemap.xml` a do `robots.txt` řádek `Sitemap: https://kocmid.cz/sitemap.xml`
- do strukturovaných dat `"url": "https://kocmid.cz/"`
- odkaz na web do profilu na Firmy.cz a Google Business Profile
