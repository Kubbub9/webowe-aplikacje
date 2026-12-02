# Klub gier planszowych

Strona klubu gier planszowych zrobiona w HTML i Bootstrapie. Układ responsywny.

## Uruchomienie

npm install

Stronę otwiera się przez dwukliknięcie `index.html`.

npm install jest konieczne.

## Struktura projektu

| Plik | Zawartość |
|---|---|
| `index.html` | strona |
| `package.json` | zależność od Bootstrapa |
| `.gitignore` | inoruje `node_modules` |
| `docs/zrzuty/` | zrzuty ekranu |

## Użyte klasy

| Element | Klasy | Po co |
|---|---|---|
| nagłówek strony | `bg-primary text-white py-5` | czarne tło, biały tekst, duże odstępy pionowe |
| treść nagłówka | `container text-center text-md-start` | wyśrodkowana treść, od md do lewej |
| main | `col-12 col-lg-3` i `col-12 col-lg-9` | menu oraz gry w jednym rzędzie |
| kafelki gier | `col-12 col-md-6 col-xl-4` | kafelki ustawione w rzędzie zależnie od szerokości |
| wygląd kafelka | `border rounded p-3 h-100 bg-body-tertiary shadow-sm` | ramka, zaokrąglenia, ustalona wysokość, cienie |
| odstępy w siatce | `row g-4`, `row g-3` | odstępy między kolumnami i rzędami |
| stopka | `bg-dark text-white py-4`, `row text-center text-md-start` | ciemne tło |

## Autor
Jakub Czapnik 4p1t
