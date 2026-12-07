# Plan projektu
 
Zakres: samochody osobowe według rodzaju napędu w Polsce na tle pozostałych krajów Unii Europejskiej. Źródło danych: Eurostat, dwa zbiory:
- `road_eqr_carpda` – nowe rejestracje samochodów osobowych według rodzaju napędu,
- `road_eqs_carpda` – park samochodów osobowych (wszystkie zarejestrowane pojazdy) według rodzaju napędu.
## Pytania badawcze
1. Jak zmieniał się udział BEV i PHEV w nowych rejestracjach i w parku samochodów w Polsce od 2013 roku?
2. Jak Polska wypada na tle UE pod względem udziału EV: miejsce w rankingu, odległość od mediany UE, tempo wzrostu?
3. Jak zmieniała się struktura napędów (benzyna, diesel, hybrydy, LPG, EV) w Polsce w porównaniu z UE?
4. Jak szybko nowe rejestracje zmieniają strukturę całego parku samochodów w Polsce i w innych krajach UE?
5. Które kraje UE mają strukturę napędów najbardziej zbliżoną do Polski?
## Etap 0. Przygotowanie
- [x] Repozytorium na GitHubie, README, opis
- [x] Środowisko Python 3.12 (.venv), requirements.txt
- [x] Akceptacja tematu przez prowadzącego
- [x] Usunięcie plików CEPiK
- [x] Usunięcie `data/raw/` z .gitignore
- [x] Zawężenie zakresu do danych Eurostatu (Polska na tle UE)
- [ ] Usunięcie z requirements.txt niepotrzebnych pakietów (geopandas)
## Etap 1. Pozyskanie danych
- [ ] Eurostat `road_eqr_carpda` → data/raw/eurostat/nowe_rejestracje.csv
- [ ] Eurostat `road_eqs_carpda` → data/raw/eurostat/park_samochodow.csv
- [ ] docs/data_sources.md: linki, kody tabel, data pobrania, opis kolumn i kodów `mot_nrg`
## Etap 2. Wczytanie i wstępna inspekcja (sekcja 1–2)
- [ ] Notebook notebooks/eda_elektromobilnosc.ipynb z sekcjami
- [ ] Wczytanie obu zbiorów
- [ ] Dla każdego zbioru: shape, head, dtypes, info, describe
- [ ] Słownik skrótów (BEV, PHEV, HEV…) i kodów `mot_nrg`
- [ ] Porównanie zakresu obu zbiorów: kraje, lata, dostępne kody napędu
- [ ] Klasyfikacja zmiennych: kategoryczne, porządkowe, liczbowe
## Etap 3. Czyszczenie i ujednolicenie (sekcja 3)
- [ ] Zamiana formatu szerokiego na długi (melt)
- [ ] Ujednolicenie nazw kolumn, typów i kodów w obu zbiorach
- [ ] Filtr EU27: usunięcie agregatów (EU27_2020, EA) i krajów spoza UE (NO, IS, CH, TR, UK itd.)
- [ ] Mapowanie kodów na rozłączne grupy: BEV, PHEV, HEV, benzyna, diesel, LPG, inne
- [ ] Kontrola sumy grup rozłącznych względem `TOTAL`
- [ ] Braki danych: ile, gdzie, dlaczego, decyzja z uzasadnieniem
- [ ] Duplikaty
- [ ] Przeliczenie liczby pojazdów na udziały procentowe
- [ ] Połączenie zbiorów po kraju, roku i grupie napędu
- [ ] Zapis czystych danych → data/processed/
## Etap 4. Statystyki opisowe i rozkłady (sekcja 4)
- [ ] Średnia, mediana, kwantyle, wariancja, odchylenie standardowe udziału BEV i PHEV w krajach UE dla wybranych lat
- [ ] Histogramy i wykresy pudełkowe udziałów EV według lat
- [ ] Skośność rozkładu, porównanie z transformacją logarytmiczną
- [ ] Pozycja Polski w rozkładzie (percentyl, odległość od mediany)
## Etap 5. Obserwacje odstające (sekcja 5)
- [ ] Wykrycie: IQR i z-score w obrębie każdego roku
- [ ] Interpretacja (kraje nordyckie i Beneluks z wysokim udziałem BEV, małe rynki jak Malta i Luksemburg)
- [ ] Decyzja i uzasadnienie (pozostawienie rzeczywistych wartości, miary odporne)
## Etap 6. Analiza i odpowiedzi na pytania badawcze (sekcja 6)
- [ ] P1: trend udziału BEV i PHEV w Polsce (rejestracje i park), dynamika r/r, adnotacje lat programów dopłat (Mój Elektryk, NaszEauto)
- [ ] P2: ranking krajów, Polska na tle mediany UE, heatmapa kraj × rok
- [ ] P3: struktura napędów Polska vs UE (wykresy skumulowane), spadek udziału diesla
- [ ] P4: relacja rejestracji do parku (wskaźnik odnowienia floty), udział EV w rejestracjach vs w parku
- [ ] P5: podobieństwo krajów na podstawie wektora udziałów napędów (odległość, korelacja)
- [ ] Macierz korelacji (Pearson i Spearman) z interpretacją
## Etap 7. Przygotowanie danych pod ML (sekcja 7)
- [ ] Zbiór na poziomie kraj–rok
- [ ] Inżynieria cech: udziały napędów w rejestracjach i parku, dynamika r/r, wartości z poprzedniego roku, wskaźnik odnowienia floty, log liczby pojazdów
- [ ] Zmienna kategoryczna: region Europy (mapowanie z `geo`) → one-hot
- [ ] Zmienna porządkowa: poziom elektryfikacji (niski/średni/wysoki, z kwantyli, z poprzedniego roku) → kodowanie porządkowe
- [ ] Wybór cech z uzasadnieniem
- [ ] StandardScaler i MinMaxScaler z porównaniem
- [ ] Podział train/test według czasu
- [ ] Model bazowy: regresja liniowa przewidująca udział BEV w kolejnym roku
- [ ] Raport ydata-profiling → reports/profiling.html
- [ ] Zapis → data/processed/ml_ready.csv
## Etap 8. Dashboard (opcjonalnie)
- [ ] Plotly lub Streamlit: trend w Polsce, ranking UE, filtr roku i typu napędu
## Etap 9. Finalizacja
- [ ] Podsumowanie i wnioski na końcu notebooka
- [ ] Ograniczenia danych w notebooku i README
- [ ] Najlepsze wykresy w reports/figures/ i w README
- [ ] README: najważniejsze wnioski, instrukcja uruchomienia, struktura repozytorium
- [ ] Restart & Run All
- [ ] Prezentacja na obronę (5–10 slajdów)
- [ ] Oddanie projektu
 