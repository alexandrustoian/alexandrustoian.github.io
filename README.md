# Pauză de joc

Pagina principală a site-ului [pauzadejoc.ro](https://pauzadejoc.ro): lista jocurilor.

- `index.html`: pagina de start (un singur fișier, fără build).
- `CNAME`: domeniul site-ului, `pauzadejoc.ro`.
- Fiecare joc stă în propriul repository și apare automat la `pauzadejoc.ro/<numele-repository-ului>/`.
  De exemplu, [country-founder](https://github.com/alexandrustoian/country-founder) e la [pauzadejoc.ro/country-founder/](https://pauzadejoc.ro/country-founder/).

Un joc nou se adaugă pe pagină copiind blocul `<a class="game" …>` din `index.html`.
