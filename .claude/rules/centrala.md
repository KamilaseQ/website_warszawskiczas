# Projekt w centrali

Sklonowany 2026-12-08 z GitHuba do `C:\Users\kamil\projects\web-warszawski-czas`, żeby można było nim sterować z telefonu przez Remote Control. Obowiązują zasady wspólne z `zasady-wspolne.md`; główne instrukcje projektu są w `documentation/`. Przy sprzeczności zapytaj użytkownika.

- **Co to jest:** publiczna strona Warszawski Czas (Next.js) z produktami publikowanymi z CMS-a. Repo jest publiczne na GitHubie: nie commituj niczego poufnego. Pokrewne repozytoria (w `C:\Users\kamil\source\repos`, nie ruszaj bez prośby): `warszawskiczas` (monorepo), `app_warszawskiczas` (panel CMS i API), `v0_web_warszawskiczas`.
- **Repozytorium:** https://github.com/KamilaseQ/website_warszawskiczas (nazwa repo zostaje bez zmian, folder ma nazwę według zasad centrali).
- **Dwa komputery:** użytkownik pracuje nad projektem także na laptopie (tam folder może mieć inną nazwę). Przed pracą `git pull`, po sprawdzonej zmianie push, żeby laptop i ten komputer się nie rozjechały.
- **Działa publicznie:** tak, projekt na Vercelu wdraża się automatycznie z `main`. Zmiany przez gałąź i podgląd; na `main` dopiero po akceptacji użytkownika. Na starcie sprawdź domenę i wpisz ją tutaj.
- **Sekrety:** pliki `.env*` z kluczami nie są w repozytorium; są na laptopie albo w panelu hostingu (np. `vercel env pull`). Nie wypisuj ich wartości.
- **Dokumentacja:** dotychczasowa zostaje na miejscu. Przy najbliższej okazji uzupełnij na jej podstawie `docs/PROJEKT.md`, `docs/TECHNICZNA.md` i `docs/DECYZJE.md`. Starych plików nie przenoś ani nie usuwaj bez zgody użytkownika.
- **Pliki centrali** (ten plik, `zasady-wspolne.md`, `wnioski/`, `materialy/README.md`) nie są jeszcze w repozytorium. Dołącz je do najbliższego commita albo pull requestu.
- **CMS robi commity:** panel CMS sam wypycha na `main` publikacje produktów (`chore(cms): publish …`, katalog `from-cms/`). Zawsze `git pull` przed pracą i nie edytuj ręcznie tego, co generuje CMS.
