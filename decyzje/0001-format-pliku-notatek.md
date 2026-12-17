# 0001 — Format pliku z notatkami

## Kontekst
Zgodnie z konstytucją (pkt 3) notatki muszą trafiać do zwykłego pliku tekstowego w UTF-8, który da się otworzyć i poprawić w dowolnym edytorze bez udziału aplikacji. W poprzednim projekcie z Budowy 2 (`notatnik`) w rundzie 1 i jej powtórce model domyślnie zapisał dane jako JSON w `%LocalAppData%\notatnik\notes.json` z kodowaniem znaków w formie ucieczek `\uXXXX` i dodatkowymi polami technicznymi (`Id`, `DisplayTitle`, `DisplayDate`), a w rundzie 5 (meta-prompt) utworzył `notes.json` sortowany od najstarszej notatki. Dopiero rundy 2–4 doprowadziły do czytelnego pliku Markdown w katalogu projektu.

## Decyzja
Wszystkie notatki trafiają do jednego pliku `notatki.md` w katalogu projektu, kodowanego w UTF-8 bez BOM, z końcami linii `\n`. Każdy wpis zaczyna się od nagłówka `## yyyy-MM-dd HH:mm — Tytuł` (pauza `—`, przy odczycie akceptowane też `–` i `-`), pusty tytuł dostaje wartość `Bez tytułu`, treść znajduje się bezpośrednio pod nagłówkiem, a kolejne wpisy oddziela jedna pusta linia. Wpisy są ułożone od najnowszej daty aktualizacji (`UpdatedAt`) na górze pliku, a każdy zapis odbywa się atomowo przez plik tymczasowy `notatki.md.tmp` i podmianę `File.Move(..., overwrite: true)`.

## Odrzucone
- **JSON w `%LocalAppData%\notatnik\notes.json` (wariant z rundy 1 i powtórki)**: nieczytelny dla człowieka w zwykłym edytorze przez nawiasy, ucieczki Unicode (`\u0105...`) dla polskich znaków oraz nadmiarowe pola (`Id`, `DisplayTitle`, `DisplayDate`), a do tego schowany w folderze systemowym poza katalogiem projektu.
- **JSON sortowany od najstarszej (wariant z rundy 5)**: nadal nie spełnia wymogu wygodnej ręcznej edycji w dowolnym edytorze tekstu.
- **Osobny plik `.md` dla każdej notatki**: szybko zaśmieca katalog przy większej liczbie wpisów i utrudnia szybki przegląd całości w jednym miejscu.

## Skutki
Format pozwala od razu przeczytać i poprawić wszystkie notatki w dowolnym edytorze tekstu bez gubienia polskich znaków, a podmiana przez plik `.tmp` chroni przed zostawieniem uciętego pliku po awarii.

Jednocześnie decyzja wprowadza konkretne utrudnienia i ryzyka:
- **Konieczność przepisywania całego pliku przy każdym zapisie**: ponieważ najnowszy wpis ląduje na górze, a edycja starszej notatki przenosi ją na sam początek, nie da się dopisywać zmian na końcu pliku. Przy błędzie zapisu (np. plik tylko do odczytu) lub błędzie logiki formularza (jak brak czyszczenia edytora wyłapany w rundzie 4) łatwo utracić albo nadpisać wpisy w pamięci, co wymusza osobne wycofywanie zmian listy w pamięci, sprzątanie pliku `.tmp` i dopisanie tych przypadków do kryteriów specyfikacji.
- **Kruchość ręcznego parsowania nagłówków**: jeśli użytkownik w treści notatki albo przy ręcznej edycji w edytorze wpisze linię pasującą do wzorca `## RRRR-MM-DD GG:MM — ...`, parser potraktuje ją jako początek nowej notatki i rozetnie poprzedni wpis.
- **Rozdzielczość czasu tylko do minuty i brak identyfikatora**: nagłówek nie zapisuje sekund ani `Id`, więc dwie notatki zapisane w tej samej minucie mają identyczny znacznik czasu i przy ponownym wczytaniu nie mają jednoznacznego klucza tożsamości.
- **Rosnący koszt przy wielu wpisach**: im więcej notatek w jednym pliku, tym więcej danych trzeba za każdym razem sparsować i przepisać od nowa.
