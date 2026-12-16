# Bazy danych — interaktywna wizualizacja

Prosta, interaktywna strona HTML tłumacząca podstawowe pojęcia modelu relacyjnego i diagramów ERD:

- **Encja i instancja** — szablon obiektu (`OSOBA`, `KSIĄŻKA`) kontra konkretny egzemplarz
- **Atrybut** — kolumna z nazwą i typem (z przyciskiem mieszania kolumn pokazującym, że kolejność atrybutów nie ma znaczenia)
- **Krotka (tuple)** — pojedynczy wiersz w tabeli (interaktywny pokaz pułapki z `Liczba_ksiazek`)
- **Dziedzina (domain)** — interaktywny walidator wartości (`1..49` oraz `int(11)`)
- **Diagram ERD** — interaktywny schemat SVG (prostokąt = encja, owal = atrybut, równoległobok = związek + przełącznik na romb)
- **Mini-quiz** — 5 krótkich pytań na utrwalenie

## Jak uruchomić na żywo (GitHub Pages)
1. Otwórz **Settings → Pages** w tym repozytorium.
2. W polu **Branch** wybierz `main` (`/ (root)`) i kliknij **Save**.
3. Po ok. 30 sekundach strona będzie dostępna pod adresem:
   **https://nnnxgg.github.io/bazy-danych-wizualizacja/**
