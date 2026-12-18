# GP Fitness 3.1 – pełna podmiana plików

1. W GitHub otwórz repozytorium `gp-fitness`.
2. Usuń stare pliki z katalogu głównego oraz stary folder `assets` (lub nadpisz je nowymi).
3. Wgraj zawartość tego pakietu do katalogu głównego repozytorium. Zachowaj strukturę `assets/exercises/`.
4. Zatwierdź zmiany (Commit changes).
5. Po wdrożeniu otwórz stronę i wykonaj twarde odświeżenie. Na iPhonie zamknij PWA i uruchom ponownie.

## Zawartość
- `index.html` – nowa aplikacja 3.1
- `assets/exercises/` – dopasowane obrazy ćwiczeń (oddzielne pliki)
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`

## MorphoScan
W zakładce Więcej znajduje się import CSV/JSON. Import jest lokalny w przeglądarce i dopisuje rozpoznane pomiary do dziennika, bez nadpisywania istniejących wpisów. Bezpośrednia synchronizacja z Apple Health nie jest możliwa w zwykłej aplikacji PWA; do tego potrzebna byłaby natywna aplikacja iOS.
