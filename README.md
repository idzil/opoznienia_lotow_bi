# Opóźnienia lotów USA — Power BI & Tableau

Projekt z przedmiotu **Platformy wizualizacji danych** (studia magisterskie, UG).  
Analiza krajowego ruchu lotniczego w USA w 2015 r. — identyfikacja wąskich gardeł, ocena punktualności przewoźników oraz porównanie implementacji w **Power BI** i **Tableau**.

## Cel biznesowy

- Analiza opóźnień i odwołań lotów (standard BTS: punktualność ≤ 15 min)
- Rankingi lotnisk, stanów i tras (Top N, filtry What-If)
- Dekompozycja przyczyn opóźnień (linia lotnicza, system, pogoda, samolot, bezpieczeństwo)
- Porównanie modelowania danych: schemat gwiazdy (Power BI) vs relacje logiczne (Tableau)

## Źródło danych

- [Kaggle — 2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) (dane pierwotne: U.S. DOT / BTS)
- ~5,8 mln lotów, 322 lotniska, 14 przewoźników

## Struktura repozytorium

```
dane/
  ready_airlines.csv          # wymiar przewoźników
  ready_airports.csv          # wymiar lotnisk
  ready_flights_sample.csv    # próbka 5 000 lotów (do podglądu)
  ready_flights.csv           # pełny zbiór — lokalnie (nie w repo, ~570 MB)
tableau/
  Projekt_platformy.twb       # workbook Tableau (ścieżki względne do dane/)
powerbi/
  README.md                   # informacja o pliku .pbix
Raporty/
  czesc_opisowa_opoznienia_lotow.pdf
  prezentacja.html            # interaktywna dokumentacja projektu (R Markdown)
```

## Model danych

Schemat gwiazdy z tabelą faktów `ready_flights` i wymiarami:
- `ready_airlines` (IATA_CODE)
- `ready_airports` — role-playing: lotnisko odlotu i przylotu

Audyt jakości: brak duplikatów, 100% spójność relacyjna kodów IATA.

## Miary i parametry (DAX / Tableau)

- Wolumen: łączna liczba lotów, odwołania, przekierowania, wskaźniki awaryjności
- Punktualność odlotów/przylotów (BTS), wskaźniki z progiem min. 1000 lotów
- Parametry What-If: próg opóźnienia (15/30/60/120 min), typ punktualności, Top N
- Dekompozycja minut opóźnień wg przyczyn (udziały %)

## Uruchomienie

### Tableau
1. Pobierz pełny `ready_flights.csv` i umieść w `dane/` (patrz sekcja Dane poniżej).
2. Otwórz `tableau/Projekt_platformy.twb` w Tableau Desktop.

### Power BI
Plik `.pbix` jest zbyt duży na GitHub (~135 MB). Zobacz `powerbi/README.md`.

### Pełne dane (`ready_flights.csv`)

Plik nie jest w repozytorium ze względu na rozmiar. Opcje:
1. Użyj własnej kopii po ETL z projektu studiów, lub
2. Pobierz zbiór z Kaggle i przygotuj kolumny zgodnie ze schematem w `ready_flights_sample.csv`.

W repozytorium jest **próbka** `ready_flights_sample.csv` (5 000 wierszy) do weryfikacji struktury.

## Dokumentacja

- [Prezentacja HTML](Raporty/prezentacja.html) — pełna dokumentacja: ETL, model, miary, dashboardy
- [Raport PDF](Raporty/czesc_opisowa_opoznienia_lotow.pdf) — część opisowa

## Autorzy

Idzi Łopatniuk — [portfolio](https://idzil.github.io) · [GitHub](https://github.com/idzil)

Maksym Dunajewski

Marcel Gołąb

