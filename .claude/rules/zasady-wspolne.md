# Zasady wspólne wszystkich projektów

Ten plik jest kopią wzorca z `C:\Users\kamil\projects\_centrala\zasady\zasady-wspolne.md`. Nie zmieniaj go w projekcie: zmiany robi centrala i rozsyła je do wszystkich projektów.

## Komunikacja
- Odpowiedzi i dokumentacja po polsku. Kod, komentarze w kodzie, commity i nazwy gałęzi po angielsku.
- Pisz krótko i konkretnie. Użytkownik czyta z telefonu.
- Pytaj tylko o decyzje projektowe: co budujemy, jak ma wyglądać i działać, kompromisy. Polecenia, instalacje zależności, commity i push wykonujesz bez pytania. Gdy tryb auto sam o coś zapyta, to w porządku.

## Granice projektu
- Pracujesz tylko w folderze tego projektu. Do innych projektów w `C:\Users\kamil\projects` zaglądasz wyłącznie na wyraźną prośbę użytkownika.
- Nie zakładasz nowych projektów. Gdy użytkownik o to prosi, powiedz mu, żeby otworzył sesję centrali i napisał „utwórz nowy projekt”.

## Dostarczanie zmian
- Po każdej większej zmianie, która działa i jest sprawdzona: zaktualizuj dokumentację, zrób commit (Conventional Commits, np. `feat: add contact form`) i push. Potem raport w 1–3 linijkach.
- „Sprawdzona” znaczy: przechodzi wszystko z sekcji „Jak sprawdzić” w `CLAUDE.md`, a przy zmianach w interfejsie zrzut ekranu został obejrzany.
- Zmiany czysto wizualne: przed wypchnięciem na `main` pokaż zrzut ekranu i zapytaj „czy o to chodziło?”.
- Projekt działający publicznie (sekcja „Wdrożenie” w `CLAUDE.md`): gałąź `feat/…` albo `fix/…`, pull request i podgląd; scalenie dopiero po akceptacji użytkownika.
- Bez dopisków o współautorstwie Claude w commitach i pull requestach.

## Dokumentacja
- `docs/PROJEKT.md`: ogólnie, czym jest projekt, dla kogo, cele, zakres, wygląd.
- `docs/TECHNICZNA.md`: dokładnie, technologie, struktura, uruchamianie, sprawdzanie, wdrożenie, integracje, zmienne środowiskowe.
- `docs/DECYZJE.md`: decyzje z datą i uzasadnieniem, najnowsze na górze.
- Aktualizuj je w tej samej zmianie, której dotyczą, nie później.
- Gdy prośba użytkownika przeczy dokumentacji albo wcześniejszej decyzji, powiedz o tym wprost przed rozpoczęciem pracy.

## Wnioski
- Na starcie sesji przeczytaj `wnioski/WNIOSKI.md` i trzymaj się zapisanych tam wniosków.
- Na bieżąco analizuj przebieg pracy i rozmowy. Wniosek dopisz od razu, gdy: użytkownik Cię poprawi, coś zrozumiesz inaczej, niż chciał, próba się nie uda albo poznasz jego preferencję.
- Format jednej linijki: `RRRR-MM-DD — co się stało — czego się trzymać następnym razem`. Konkretnie, bez ogólników.
- Po większym etapie przejrzyj rozmowę pod kątem błędów i poprawek, uzupełnij `WNIOSKI.md` i zapisz podsumowanie w `wnioski/podsumowania/RRRR-MM-DD-temat.md`: co zrobione, co poszło źle i jak to poprawiono.

## Pliki
- Kod trzymaj w folderach odpowiednich dla wybranych technologii (np. `src/`, `tests/`), nie w `docs/`, `materialy/` ani `wnioski/`. Strukturę opisz w `docs/TECHNICZNA.md`.
- `materialy/`: pliki od użytkownika. Nie zmieniaj ich i nie usuwaj bez prośby.
- Sekrety nigdy nie trafiają do repozytorium. `.env` jest w `.gitignore`; nazwy zmiennych opisz w `.env.example`.
- Pliki powyżej 50 MB nie trafiają do gita. Pliki `.blend`, tekstury i podobne idą przez Git LFS: skonfiguruj je przy pierwszym takim pliku.

## Kilka sesji w jednym projekcie
- W projekcie może pracować kilka sesji naraz. Widzicie się przez `ListAgents` i możecie pisać do siebie przez `SendMessage`.
- Kod w danej chwili zmienia jedna sesja. Pozostałe analizują, testują albo piszą dokumentację, chyba że użytkownik zdecyduje inaczej (wtedy każda pracuje w osobnym worktree).
- Nazwy sesji: `<projekt> · <rola>`. Role: główna, kod, wygląd, testy, docs, research.
