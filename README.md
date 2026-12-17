# Notatnik v2 — Zadanie 4.2

Repozytorium rozpoczęte przed napisaniem pierwszej linijki kodu: pierwszy commit (`konstytucja i pierwsza decyzja`) zawiera wyłącznie [konstytucja.md](konstytucja.md) oraz [decyzje/0001-format-pliku-notatek.md](decyzje/0001-format-pliku-notatek.md).

## Rozsortowanie dwunastu zdań

### 1. Plik reguł (jak pisać kod i pracować nad repozytorium)
- **Metoda nie może być dłuższa niż dwadzieścia linii.** — reguła stylu i struktury kodu sprawdzana przy jego pisaniu.
- **Nie zmieniaj plików, o które nie było prośby.** — zasada pracy dla agenta pilnująca zakresu zmian w kodzie.

### 2. Specyfikacja (co robi konkretna funkcja)
- **Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.** — konkretne, testowalne zachowanie interfejsu w funkcji zapisu.
- **Notatki sortujemy od najnowszej.** — opis zachowania konkretnej funkcji wyświetlania/zapisu listy notatek, który może się zmienić między wersjami.

### 3. Konstytucja (co zostaje prawdą niezależnie od funkcji)
- **Program nie wymaga połączenia z internetem.** — niezmienna własność działania całego programu.
- **Program jest dla jednej osoby na jednym komputerze.** — podstawowe założenie określające, czym ten program jest.
- **Komunikaty o błędach są po polsku.** — stała zasada obowiązująca w całej aplikacji niezależnie od tego, jaką funkcję się dopisuje.
- **Dane nigdy nie opuszczają komputera użytkownika.** — niepodważalna gwarancja prywatności dla każdej obecnej i przyszłej funkcji.

### 4. Zapis decyzji (dlaczego wybrano lub odrzucono dane rozwiązanie)
- **Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.** — zawiera podjęty wybór, odrzuconą alternatywę i uzasadnienie „dlaczego”.
- **Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.** — zapis świadomego odrzucenia zakresu wraz z powodem projektowym.

### Zdania dwuznaczne (od czego zależy miejsce)
- **Wszystkie pliki w UTF-8.** — miejsce zależy od tego, *jakich plików* dotyczy zdanie:
  - jeśli chodzi o **pliki źródłowe kodu** (`.cs`, `.axaml`, `.md` tworzone przez agenta i programistę), trafia do **pliku reguł** jako konwencja kodowania w repozytorium;
  - jeśli chodzi o **pliki danych tworzone przez program dla użytkownika** (żeby polskie znaki otwierały się poprawnie w każdym edytorze niezależnie od funkcji), trafia do **konstytucji** (albo przy opisie formatu konkretnego pliku `notatki.md` — do **specyfikacji** / **zapisu decyzji**).
- **Program uruchamia się w mniej niż dwie sekundy.** — miejsce zależy od tego, *jaką rolę pełni ten wymóg*:
  - jeśli traktujemy go jako **stały niezmiennik lekkości programu** (żadna przyszła funkcja nie może zamienić prostego notatnika w ociężałą aplikację), trafia do **konstytucji**;
  - jeśli traktujemy go jako **konkretny, mierzalny próg testowy i kryterium odbioru** dla etapu startu aplikacji (np. sprawdzane podczas testów wydania), trafia do **specyfikacji**.

---

## Zasada z szablonu konstytucji Spec Kit

- **Zasada (`I. Library-First`):** *„Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries”*
- **Dlaczego dla notatnika byłaby bez sensu:** Dla małego, jednoekranowego notatnika dla jednej osoby rozbijanie każdej prostej czynności (np. dopisania lub odczytania notatki) na osobne, samodzielne i niezależnie dokumentowane biblioteki byłoby czystą biurokracją architektoniczną, która tylko utrudniałaby pracę bez żadnego zysku z ponownego użycia kodu.
- **Źródło:** [Spec Kit — constitution-template.md](https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md) (data odczytania: 2026-12-17).
