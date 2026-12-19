# Katalog gier planszowych

Strona katalogu gier z użyciem serweru Express oraz Bootstrapa 

## Uruchomienie

```
npm install
npm start
```

Serwer działa pod adresem http://localhost:3000

`npm install` jest konieczne
`node_modules` nie jest przechowywany w repozytorium.

## Struktura projektu

| Plik | Zawartość |
|---|---|
| `serwer.js` | serwer Express ktory udostępnia Bootstrap |
| `public/index.html` | strona |
| `public/skrypt.js` | wypełnianie okna danymi klikniętej gry |
| `package.json` | zależności |
| `.gitignore` | wyklucza node_modules z repozytorium |
| `docs/zrzuty/` | zrzuty ekranu  |

## Interfejs

| Element strony | Komponent | Klasy |
|---|---|---|
| menu u góry | navbar | `navbar navbar-expand-lg` |
| przycisk | collapse | `navbar-toggler`, `data-bs-toggle="collapse"` |
| komunikat | alert | `alert alert-info alert-dismissible fade show` |
| lista kategorii | list-group | `list-group list-group-item-action` |
| liczby przy kategoriach | badge | `badge text-bg-primary rounded-pill` |
| gry w kolekcji | card | `card h-100`, `card-body`, `card-footer` |
| oznaczenie „Promocja" | badge | `badge text-bg-danger` |
| okno ze szczegółami | modal | `modal fade`, `data-bs-toggle="modal"` |
| układ strony | siatka | `row g-4`, `col-12 col-lg-3`, `col-12 col-md-6 col-xl-4` |

## Zrzuty ekranu

![Cała strona, 1400 px](docs/zrzuty/szeroki.png)

*Szeroki ekran*

![Wąski ekran z menu, 400 px](docs/zrzuty/menu.png)

*Wąski ekran z menu*

![Okno szczegółów gry](docs/zrzuty/okno.png)

*Okno ze szczegółami.*

## Autor

Jakub Czapnik 4p1t
