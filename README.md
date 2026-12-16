# Projekt końcowy ZUM 2026/2027

To repozytorium rozwijasz przez cały semestr. Górna część tego pliku mówi, jak pracować. Dolna część to dokumentacja Twojego projektu, którą uzupełniasz w kolejnych zadaniach.

## Jak pracować z tym repozytorium

### Co robisz

Przeprowadzasz jeden wiarygodny eksperyment nadzorowanej klasyfikacji jednolabelowej. Każdy przykład ma dokładnie jedną klasę docelową. Pracujesz na tekście, obrazie, audio albo danych multimodalnych. Projekt jest indywidualny.

Projekt ma trzy poziomy:
1. **Poziom A. Punkt odniesienia.** Prosty, sensowny baseline.
2. **Poziom B. Podejście pretrained.** Co najmniej jedno podejście pretrained. Dobrym pierwszym krokiem jest zamrożony encoder i prosty klasyfikator. Fine tuning nie jest obowiązkowy.
3. **Poziom C. Jedno uzasadnione rozszerzenie.** Odpowiada na to samo pytanie projektu i nie zmienia zmiennej docelowej ani problemu klasyfikacyjnego.

Pełne zasady są w pliku [PROJECT_RULES.md](PROJECT_RULES.md). Przeczytaj je przed zgłoszeniem tematu.

### Od czego zacząć

1. Utwórz własne repozytorium z tego szablonu: wybierz „Use this template”, a następnie „Create a new repository”.
2. Nazwij repozytorium `ZUM_2026_ImięNazwisko`.
3. Repozytorium może być publiczne albo prywatne. Jeśli jest prywatne, dodaj konto prowadzącej wskazane na platformie kursu. Jeśli Twoje dane zawierają informacje osobowe albo wrażliwe, przeczytaj najpierw zasadę o prywatności w [zasadach projektu](PROJECT_RULES.md).
4. Przeczytaj [instrukcję zgłoszenia tematu](assignments/00_topic_submission.md) i zgłoś temat.

### Kolejność i terminy

Wszystkie terminy przypadają w niedzielę o godzinie 23:59. Wszystko oddajesz na platformie kursu.

| Etap | Instrukcja | Termin | Punkty | Co oddajesz |
|---|---|---|---|---|
| Zgłoszenie tematu | [00_topic_submission.md](assignments/00_topic_submission.md) | 18 października 2026 | 0, obowiązkowe | wypełniony szablon zgłoszenia |
| Zadanie 1 | [01_data_and_protocol.md](assignments/01_data_and_protocol.md) | 8 listopada 2026 | 15 | link do repozytorium i tag `task-1` |
| Akceptacja artykułu spoza listy | [scientific_paper_review.md](assignments/scientific_paper_review.md) | 22 listopada 2026 | 0, obowiązkowe dla źródeł spoza listy | pełny opis bibliograficzny oraz DOI albo oficjalny link |
| Zadanie 2 | [02_baseline.md](assignments/02_baseline.md) | 29 listopada 2026 | 15 | link i tag `task-2` |
| Artykuł naukowy | [scientific_paper_review.md](assignments/scientific_paper_review.md) | 6 grudnia 2026 | 10, poza projektem | plik PDF albo Markdown |
| Zadanie 3 | [03_pretrained.md](assignments/03_pretrained.md) | 20 grudnia 2026 | 20 | link i tag `task-3` |
| Zadanie 4 | [04_extension.md](assignments/04_extension.md) | 17 stycznia 2027 | 20 | link i tag `task-4` |
| Zadanie 5 | [05_final_evaluation.md](assignments/05_final_evaluation.md) | 31 stycznia 2027 | 30 | link oraz tagi `final-freeze` i `task-5` |

Projekt jest wart 100 punktów. Artykuł jest osobnym zadaniem za 10 punktów.

### Final test w skrócie

1. Final test wydzielasz w Zadaniu 1 i od razu go zamrażasz.
2. Do końca Zadania 4 nie uruchamiasz na nim żadnego modelu. Wszystkie porównania i wybór systemu robisz na validation.
3. W Zadaniu 5 wybierasz dokładnie jeden finalny system, zapisujesz go w `final_system.md` i tworzysz tag `final-freeze`.
4. Nie trenujesz systemu ponownie na `train + validation` ani na żadnym większym zbiorze.
5. Dopiero potem uruchamiasz final test, jeden raz, tylko dla tego systemu. Wynik testu nie może zmienić systemu.

Szczegóły są w [zasadach projektu](PROJECT_RULES.md), w części „Zasady final test”.

### Tagi Git

Każde oddanie wskazuje commit oznaczony tagiem. Oceniamy stan repozytorium z tego commita.

```bash
git add .
git commit -m "Zadanie 1: protokół i podział danych"
git tag -a task-1 -m "Zadanie 1"
git push origin main
git push origin task-1
```

Polecenie `git ls-remote --tags origin` pokazuje, czy tag jest już na GitHub. Tag możesz też utworzyć na stronie GitHub w zakładce Releases. Nie przesuwaj i nie usuwaj tagów po oddaniu.

### Gdzie co zapisujesz

| Miejsce | Co tam trafia |
|---|---|
| `README.md`, część dolna | dokumentacja projektu |
| `notebooks/` | notebooki kolejnych etapów |
| `src/` | kod wspólny dla notebooków (opcjonalnie) |
| `splits/` | identyfikatory przykładów train, validation i final test ([opis formatu](splits/README.md)) |
| `results/` | metryki i predykcje na validation, dziennik eksperymentów, wynik final test (dopiero po `final-freeze`); [opis układu](results/README.md) |
| `final_system.md` | zapis finalnego systemu (Zadanie 5); [szablon](templates/final_system_template.md) |
| `data/sample/` | mała próbka danych, jeśli licencja i zasady prywatności na to pozwalają |
| `templates/` | szablony do skopiowania |

### Czego nie wrzucasz

* pełnych zbiorów danych;
* dużych wag modeli i checkpointów (przechowujesz je poza repozytorium i opisujesz, gdzie są);
* danych, próbek ani identyfikatorów umożliwiających identyfikację osób;
* haseł, tokenów i kluczy API;
* plików tymczasowych środowiska.

Plik `.gitignore` blokuje typowe przypadki, ale to Ty odpowiadasz za zawartość repozytorium.

### Jak oceniamy

Liczy się poprawność metodologiczna, uzasadnienie decyzji i jakość analizy. Wysokość wyniku nie jest sama w sobie kryterium. Projekt z niższym F1, wykonany poprawnie i dobrze przeanalizowany, może dostać więcej punktów niż projekt z bardzo wysokim wynikiem uzyskanym przy wycieku danych. Kryteria każdego zadania są w jego instrukcji, a rubryka ogólna w [zasadach projektu](PROJECT_RULES.md).

---

# Dokumentacja projektu

Uzupełniaj sekcje w zadaniach podanych w nawiasach. Zastępuj teksty w nawiasach kwadratowych.

## Informacje ogólne

* Tytuł: Klasyfikacja kategorii produktów na podstawie ich nazw z wykorzystaniem klasycznych i pretrained metod reprezentacji tekstu.
* Autor: Sandra Świderek
* Modalność: Tekst
* Problem klasyfikacji: Klasyfikacja jednolabelowa do jednej z 10 kategorii produktów na podstawie pola `Product Title`.

## Problem i pytanie eksperymentalne (Zadanie 1)

Celem projektu jest przypisanie ofert produktów do odpowiednich kategorii na podstawie ich nazw. Każda oferta ma jedną etykietę zapisaną w kolumnie `Category Label`.
Pytanie eksperymentalne: Czy reprezentacja tekstu uzyskana za pomocą pretrained modelu `sentence-transformers/all-MiniLM-L6-v2` pozwoli osiągnąć lepszy wynik macro-F1 niż klasyczne podejście TF-IDF?

Porównane zostaną dwa podejścia: TF-IDF + Logistic Regression oraz embeddingi z zamrożonego modelu `sentence-transformers/all-MiniLM-L6-v2` + Logistic Regression.

## Dane i licencja (Zadanie 1)

Źródło: UCI Machine Learning Repository – Product Classification and Clustering.

https://archive.ics.uci.edu/dataset/837/product%2Bclassification%2Band%2Bclustering

Licencja: CC BY 4.0.
Autor zbioru: Leonidas Akritidis.

Zbiór pochodzi z PriceRunner i zawiera 35 311 ofert produktów od 306 sprzedawców. Oferty należą do 13 233 unikalnych produktów (`Cluster ID`).

Kategorie: CPUs, Digital Cameras, Dishwashers, Fridge Freezers, Freezers, Fridges, Microwaves, Mobile Phones, TVs i Washing Machines.

Etykiety są dostępne w kolumnie `Category Label`. Do klasyfikacji wykorzystywane będą wyłącznie tytuły z kolumny `Product Title`.

Audyt danych wykazał:
* Brak brakujących wartości.
* Brak całkowicie zduplikowanych wierszy.
* 4 318 powtórzeń tytułów produktów.
* 617 tytułów występujących w różnych klastrach.
* Dwa identyczne tytuły z różnymi etykietami kategorii.
* Średnia długość tytułu wynosi około 53 znaki i 8,7 słowa.
* Najliczniejsza klasa to Fridge Freezers (5 501 ofert), a najmniej liczna to Freezers (2 212 ofert).

## Protokół (Zadanie 1)

* Jednostka generalizacji: Unikalny produkt określony przez `Cluster ID`. Jeden produkt może mieć wiele ofert od różnych sprzedawców. Model ma poprawnie klasyfikować nowe produkty, których nie było w danych treningowych. Zgodnie z uwagą prowadzącej zastosowano podział grupowy zamiast losowego podziału pojedynczych ofert.
* Podział: Około 80% train, 10% validation i 10% final test. Zastosowano `StratifiedGroupKFold` z 10 podziałami, `shuffle=True` i `random_state=42`. Fold 1 przeznaczono na validation, fold 2 na final test, a pozostałe na train (indeksy foldów w kodzie: 1 i 2). Grupy utworzono na podstawie `Cluster ID`, łącząc dodatkowo klastry ze znormalizowanymi, identycznymi tytułami. Sprawdzono brak wspólnych `Cluster ID` i znormalizowanych tytułów pomiędzy zbiorami. Rozkład klas pozostał zbliżony, choć nie jest idealnie równy ze względu na grupowanie.
* Metryka główna i pomocnicze: Główna metryka to macro-F1, ponieważ klasy mają różne liczebności i każda ma mieć jednakowy wpływ na ocenę. Metryki pomocnicze to accuracy, weighted-F1 oraz F1 dla poszczególnych klas.
* Seed: 42. Ten sam seed będzie stosowany w eksperymentach, gdy dana metoda wykorzystuje losowość. Identyfikatory podziału zapisano w plikach CSV, aby nie wykonywać ponownego losowania w kolejnych zadaniach.
* Final test: Identyfikatory final test zapisano w `splits/test_ids.csv`. Podział zostanie zamrożony w commicie oznaczonym tagiem `task-1`. Do końca Zadania 4 final test nie będzie wykorzystywany do trenowania, strojenia ani wyboru modeli.

| Zbiór | Liczba przykładów | Liczba niezależnych jednostek (`Cluster ID`) |
|---|---:|---:|
| train | 28 338 | 10 684 |
| validation | 3 479 | 1 282 |
| final test | 3 494 | 1 267 |

## Wyniki (Zadania 2 do 5)

Wyniki na validation:

| Podejście | Zadanie | Metryka główna | Metryki pomocnicze | Czas i sprzęt | Uwagi |
|---|---|---|---|---|---|
| DummyClassifier (most_frequent) | 2 | macro-F1: 0.0273 | accuracy: 0.1581; weighted-F1: 0.0432 | 0.0111 s; CPU, Darwin arm64 | Zawsze przewiduje Fridge Freezers |
| TF-IDF + Logistic Regression | 2 | macro-F1: 0.9627 | accuracy: 0.9623; weighted-F1: 0.9623 | 1.1664 s; CPU, Darwin arm64 | TF-IDF 1–2 gramy, 131 błędów na validation |
| MiniLM + Logistic Regression | 3 | macro-F1: 0.9695 | accuracy: 0.9695; weighted-F1: 0.9695 | CPU, Darwin arm64; embeddingi train: 18.35 s, validation: 2.21 s; trening LR: 0.47 s | Zamrożony encoder, 106 błędów na validation |
| TF-IDF + MiniLM + Logistic Regression | 4 | macro-F1: 0.9794 | accuracy: 0.9790; weighted-F1: 0.9790 | CPU, Darwin arm64; trening i przygotowanie: 25.22 s; validation: 2.40 s; RAM: 1075.66 MB; rozmiar modelu: 89.72 MiB | Połączenie dwóch reprezentacji tekstu, 73 błędy na validation |


**Model pretrained:** Wykorzystano `sentence-transformers/all-MiniLM-L6-v2` (rewizja `1110a243fdf4706b3f48f1d95db1a4f5529b4d41`). Jest to encoder Transformer z 6 warstwami, zbudowany na bazie wcześniej trenowanego MiniLM. Do uczenia reprezentacji zdań zastosowano metodę kontrastową na ponad miliardzie par tekstów, m.in. z Reddit i S2ORC.
Model tworzy embeddingi o 384 wymiarach za pomocą mean pooling. W eksperymencie embeddingi są normalizowane, encoder pozostaje zamrożony, a Logistic Regression jest trenowana wyłącznie na train.
Licencja wag: Apache 2.0. Limit wejścia: 256 tokenów. Żaden tytuł z train ani validation nie przekroczył tego limitu.
Źródło: https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2


### Plan rozszerzenia (Zadanie 4)

**Uzasadnienie:** MiniLM uzyskał wyższy macro-F1 niż TF-IDF (0.9695 względem 0.9627). Jednocześnie TF-IDF poprawnie sklasyfikował 40 przykładów, w których MiniLM popełnił błąd. Obie reprezentacje mogą więc dostarczać uzupełniających się informacji o nazwach produktów.  
**Hipoteza:** Połączenie reprezentacji TF-IDF i embeddingów MiniLM pozwoli uzyskać wyższy macro-F1 niż wykorzystanie samych embeddingów MiniLM.  
**Plan eksperymentu:** Wykorzystane zostaną cechy TF-IDF (n-gramy słów 1–2, min_df=2) oraz znormalizowane embeddingi modelu `sentence-transformers/all-MiniLM-L6-v2` o 384 wymiarach. Obie reprezentacje zostaną połączone w jeden wektor cech. Klasyfikację wykona Logistic Regression (C=1.0, max_iter=1000, random_state=42). TF-IDF i Logistic Regression zostaną dopasowane wyłącznie na train. Encoder MiniLM pozostanie zamrożony. Nie będą strojone hiperparametry ani wagi poszczególnych reprezentacji.  
**Kryterium sukcesu:** Hipoteza zostanie uznana za potwierdzoną, jeśli rozszerzenie osiągnie na validation macro-F1 wyższy niż MiniLM (0.969459). Za bardziej znaczącą poprawę uznana zostanie różnica wynosząca co najmniej 0.0020 macro-F1. Dodatkowo porównane zostaną accuracy, weighted-F1 oraz koszt obliczeniowy. Wykorzystany zostanie dotychczasowy podział train i validation.

### Wynik rozszerzenia (Zadanie 4)

**Wynik:** Połączenie TF-IDF i MiniLM uzyskało macro-F1 = 0.97938, czyli więcej niż MiniLM (0.96946) i TF-IDF (0.96270). Poprawa względem MiniLM wyniosła 0.00992 i przekroczyła wcześniej ustalony próg 0.0020. Hipoteza została potwierdzona na validation.  
**Analiza błędów:** Rozszerzenie popełniło 73 błędy, MiniLM 106, a TF-IDF 131. W 43 przypadkach poprawiło predykcję MiniLM, ale w 10 przypadkach było od niego gorsze. Konkretne przykłady opisano w notebooku `04_extension.ipynb`.  
**Koszt i ograniczenia:** Połączenie reprezentacji zwiększyło zużycie RAM i rozmiar modelu. Pomiary kosztów są orientacyjne ze względu na różne warunki uruchomienia. Wynik nie dowodzi, że poprawa utrzyma się na nowych danych, przy innym podziale lub ponownym treningu.


Wynik na final test, wyłącznie dla finalnego systemu i dopiero po utworzeniu tagu `final-freeze`:

| System | Metryka główna | Metryki pomocnicze |
|---|---|---|
| TF-IDF + MiniLM + Logistic Regression | macro-F1: 0.97070 | accuracy: 0.96909; weighted-F1: 0.96907 |


## Finalny system (Zadanie 5)

Na podstawie wyników validation wybrano TF-IDF + MiniLM + Logistic Regression. System uzyskał najwyższy macro-F1 (0.97938) i popełnił najmniej błędów (73 z 3479 przykładów). Wymaga jednak więcej pamięci i miejsca niż wcześniejsze podejścia.
Dokładna konfiguracja, zapis modelu i wersje danych znajdują się w [`final_system.md`](final_system.md). Wytrenowany TF-IDF i klasyfikator zapisano w `results/final_system/fusion_classifier_tfidf.joblib`, a encoder MiniLM jest pobierany ze wskazaną rewizją.

Po utworzeniu tagu `final-freeze` wykonano jednorazową ewaluację na final test. Uzyskano macro-F1 = 0.97070, czyli o 0.00868 mniej niż na validation. System popełnił 108 błędów na 3494 przykładach. Najczęstsze pomyłki dotyczyły kategorii Fridges i Fridge Freezers. Wyniki i szczegółową analizę zapisano w `notebooks/05_final_evaluation.ipynb` oraz `results/final_test/`.


## Reprodukcja

Dane pobrano z UCI Machine Learning Repository:
https://archive.ics.uci.edu/dataset/837/product%2Bclassification%2Band%2Bclustering

Archiwum `product+classification+and+clustering.zip` należy umieścić lokalnie w folderze `data/` lub `data/sample/`. Pełny zbiór danych nie jest przechowywany w repozytorium.

Do uruchomienia projektu potrzebne jest środowisko Python 3.14.2 oraz biblioteki z requirements.txt. Notebooki można uruchamiać w VS Code lub Jupyter.

Zadanie 1: Notebook notebooks/01_data_and_protocol.ipynb wykonuje audyt danych i przygotowuje podział na train, validation i final test. Identyfikatory podziału są zapisane w folderze splits/.

Zadanie 2: Notebook notebooks/02_baseline.ipynb korzysta z podziału przygotowanego w Zadaniu 1. Trenuje modele DummyClassifier oraz TF-IDF + Logistic Regression, oblicza metryki na validation i zapisuje wyniki w results/validation/.

Zadanie 3: Notebook `notebooks/03_pretrained.ipynb` wykorzystuje zamrożony model MiniLM i klasyfikator Logistic Regression. Korzysta z tych samych splitów co poprzednie eksperymenty. Wyniki porównania zapisuje w `results/validation/`.

Zadanie 4: Notebook `notebooks/04_extension.ipynb` łączy reprezentacje TF-IDF i MiniLM oraz trenuje Logistic Regression. Korzysta z tych samych splitów i zapisanych wyników poprzednich eksperymentów. Wymaga lokalnego archiwum danych UCI. Wyniki zapisuje w `results/validation/`. Final test nie jest używany.

Zadanie 5: Notebook `notebooks/05_final_evaluation.ipynb` wczytuje zamrożony system z `results/final_system/fusion_classifier_tfidf.joblib` oraz encoder MiniLM ze wskazaną rewizją. Wykorzystuje plik `splits/test_ids.csv` i lokalne dane UCI. Nie wykonuje ponownego treningu. Jednorazowa ewaluacja została przeprowadzona po utworzeniu tagu `final-freeze`. Zapisane predykcje, metryki, macierz pomyłek i przykłady znajdują się w `results/final_test/`.


## Ograniczenia

Zbiór zawiera wyłącznie 10 kategorii produktów z platformy PriceRunner. Tytuły zostały wcześniej przetworzone przez autorów zbioru (m.in. zamiana liter na małe i usunięcie części interpunkcji).

Dwa identyczne tytuły mają różne etykiety kategorii. W danych występują też bardzo podobne nazwy produktów, dlatego pomimo podziału grupowego nie można całkowicie wykluczyć podobieństwa między zbiorami.

Model był oceniany na danych pochodzących z jednej platformy i obejmujących tylko 10 kategorii produktów. Nie wiadomo, jak zachowa się dla ofert z innych sklepów, nowych kategorii lub nazw o innej strukturze. Część pomyłek może wynikać z niejednoznacznych nazw albo błędnych etykiet.

Błędna klasyfikacja może prowadzić do nieprawidłowego przypisywania produktów do kategorii i utrudniać ich wyszukiwanie. Przy praktycznym zastosowaniu warto przewidzieć możliwość ręcznej weryfikacji niejednoznacznych ofert. Wyniki nie potwierdzają skuteczności systemu poza badanym zbiorem danych.


## Dziennik zmian

| Data | Zadanie | Co zmieniono i dlaczego |
|---|---|---|
| 2026-11-04 | 1 | Audyt danych, przygotowanie podziału grupowego i dodatkowa kontrola podobnych tytułów. |
| 2026-11-12 | 2 | Uruchomiono DummyClassifier i TF-IDF + Logistic Regression, zapisano metryki na validation oraz przeanalizowano błędy. |
| 2026-11-12 | 3 | Porównano MiniLM + Logistic Regression z baseline TF-IDF, zapisano wyniki i przeanalizowano różnice w predykcjach. |
| 2026-12-09 | 4 | Połączono TF-IDF i embeddingi MiniLM, porównano trzy podejścia na validation oraz przeanalizowano błędy i koszt obliczeniowy. |
| 2026-12-10 | 5 | Wybrano i zamrożono finalny system, wykonano jednorazową ewaluację na final test oraz przeanalizowano wyniki, błędy i ograniczenia. |


## Licencja projektu

Kod projektu nie jest udostępniany na osobnej licencji.

Wykorzystany zbiór danych „Product Classification and Clustering” jest dostępny na licencji CC BY 4.0.
Źródło i autor zbioru są podani w sekcji „Dane i licencja”.
