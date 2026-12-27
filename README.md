# Demo weby

Demo webové stránky pro malé firmy v Porubě. Každá složka je samostatný statický web (`index.html`).

## Nasazení na Vercel
Celý repozitář je jeden projekt ve Vercelu (Root Directory: kořen repozitáře, Framework Preset: **Other**, bez build příkazu).
Každé demo má vlastní adresu podle složky, např. `/autoservis/`. Kořen (`/`) je přehled ukázek.

- `vercel.json` posílá `X-Robots-Tag: noindex`, aby se smyšlené firmy neobjevily ve vyhledávání.
- `pilates-ka` je návrh pro skutečné studio, proto není v přehledu ukázek.
