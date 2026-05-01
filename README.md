# Most k učení

Jednostránkový statický web (`index.html`) připravený pro publikaci přes **GitHub Pages**.

## Lokální spuštění

Stačí otevřít `index.html` v prohlížeči.

Alternativně (doporučeno kvůli CORS/chování skriptů):

```bash
python3 -m http.server 8000
```

A potom otevřít: `http://localhost:8000`

## Publikace na GitHub Pages

1. Nahrajte repozitář na GitHub (pokud ještě není).
2. Na GitHubu otevřete **Settings → Pages**.
3. V části **Build and deployment** nastavte:
   - **Source:** Deploy from a branch
   - **Branch:** `main` (nebo vaše výchozí větev)
   - **Folder:** `/ (root)`
4. Uložte. Za 1–2 minuty bude stránka dostupná na URL ve stejné sekci.

> Pokud používáte project repository (ne user/organization stránku), URL obvykle vypadá:
> `https://<uzivatel>.github.io/<nazev-repozitare>/`
