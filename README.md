# Prezydent wszystkich Polaków

Mała infografika o tym, jak **margines przewagi w II turach wyborów prezydenckich
w Polsce topnieje** od 1990 do 2025 roku - od miażdżącego zwycięstwa Lecha Wałęsy
(48,5 pkt proc.) do rekordowo wyrównanej wygranej Karola Nawrockiego (1,78 pkt proc.).

## Uruchomienie

Otwórz **`index.html`** dwuklikiem w przeglądarce. To jeden samodzielny plik - działa
spod `file://` i na statycznym hostingu (np. GitHub Pages: Settings → Pages → źródło
`main` / root).

## Co jest w środku

- Linia marginesu przewagi (pkt proc.) dla każdej elekcji, punkty w kolorach obozów.
- Rok 2000 (rozstrzygnięty w I turze) pokazany jako przewaga zwycięzcy nad całą resztą stawki.
- Wszystko w jednym `index.html` (inline CSS + SVG rysowany w JS, bez bibliotek).

## Źródło danych

Dane Wyborcze KBW — [danewyborcze.kbw.gov.pl](https://danewyborcze.kbw.gov.pl).
Autor wizualizacji: Bartosz Ciołek.


## GitHub Pages i pomiar odwiedzin

1. Wgraj `index.html` i `README.md` bezpośrednio do głównego katalogu repozytorium (nie jako ZIP).
2. W GitHub wybierz **Settings → Pages → Deploy from a branch → main → /(root) → Save**.
3. Kod Umami został już dodany do `index.html`. Licznik jest ograniczony do `bartosztosz.github.io`, więc podgląd lokalny nie jest liczony.
4. Po udostępnieniu strony otwórz jej adres z GitHub Pages i sprawdź **Realtime** w Umami. Jeśli nie widać odsłony, sprawdź, czy przeglądarka nie blokuje skryptu.

Dokumentacja: [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Umami](https://docs.umami.is/docs/collect-data).
