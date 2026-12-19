# Klub gier — zgłoszenie gry (MB10)

Strona do zgłaszaniem gier do katalogu, uzywa bootstrap i express

## Uruchomienie

```
npm install
npm start
```

Strona działa pod adresem http://localhost:3000.

## Struktura projektu

```
mb10-zgloszenia-gry/
├── package.json
├── serwer.js          serwer Express (pliki statyczne + Bootstrap)
├── .gitignore         ignoruje node_modules
├── public/
│   ├── index.html     strona: formularz i tabela
│   └── skrypt.js      walidacja i komunikat po zgłoszeniu
└── docs/zrzuty/       zrzuty ekranu
```

## Interfejs

| Element strony | Komponent | Klasy |
|---|---|---|
| pasek tytułowy | navbar | `navbar bg-body-tertiary border-bottom` |
| układ strony | siatka | `row g-4`, `col-12 col-lg-5`, `col-12 col-lg-7` |
| pole tekstowe | form-control | `form-label form-control` |
| min i maks | siatka w formularzu | `row g-3`, `col-6` |
| lista kategorii | form-select | `form-select` |
| cena | input-group | `input-group has-validation`, `input-group-text` |
| dostępność | form-switch | `form-check form-switch`, `form-check-input` |
| przyciski | button | `btn btn-primary`, `btn btn-outline-secondary` |
| komunikat po zgłoszeniu | alert | `alert alert-success alert-dismissible d-none` |
| tabela gier | table | `table table-striped table-hover align-middle`, `table-dark`, `table-responsive` |

## Walidacja

| Pole | Reguła | Komunikat |
|---|---|---|
| Nazwa gry | co najmniej 2 znaki | Wpisz nazwę (co najmniej 2 znaki). |
| Min. graczy | wieksze lub rowne niż 1 | Minimum to 1 gracz. |
| Maks. graczy | wieksze lub rowne niż minimum (i ≥ 1) | Maksimum musi być co najmniej równe minimum. |
| Kategoria | wybrana opcja inna niż „Wybierz…" | Wybierz kategorię. |
| Cena | wieksza lub rowna 1 | Podaj cenę w pełnych złotych (co najmniej 1). |

Po udanym zgłoszeniu pojawia się zielony alert, a formularz jest czyszczony.

## Zrzuty ekranu

![formularz po kliknięciu „Zgłoś grę" przy pustych polach](docs/zrzuty/walidacja.png)

*formularz po kliknięciu „Zgłoś grę" przy pustych polach*


![zielony alert po udanym zgłoszeniu](docs/zrzuty/zgłoszenie.png)

*alert po udanym zgłoszeniu*

![cała strona na ekranie 400 px.](docs/zrzuty/waski.png)

*strona na ekranie 400 px.*

## Autor

Jakub Czapnik 4p1t