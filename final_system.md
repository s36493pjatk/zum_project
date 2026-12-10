# Finalny system

## Wybór

**System:** TF-IDF + MiniLM + Logistic Regression.  
**Wynik na validation:** macro-F1 = 0.97938, accuracy = 0.97902, weighted-F1 = 0.97899; 73 błędy na 3479 przykładach.  
**Uzasadnienie:** Połączenie reprezentacji uzyskało wyższy macro-F1 niż MiniLM + Logistic Regression (0.96946) i TF-IDF + Logistic Regression (0.96270). Zmniejszyło też liczbę błędów odpowiednio ze 106 i 131 do 73. Wymaga jednak więcej pamięci RAM i miejsca na dysku. Pomiary kosztów pochodzą z różnych uruchomień, dlatego są orientacyjne. Wybór oparto wyłącznie na wynikach validation.

## Zapis systemu

**Model:** Dwie reprezentacje nazwy produktu połączone przed klasyfikatorem Logistic Regression.  
**Zapisany klasyfikator i TF-IDF:** `results/final_system/fusion_tfidf_lr.joblib` (2.37 MiB).  
**SHA256 pliku:** `97f42d6ebacc4c93f53688f735e491703816e1c7625a4ebdd01a10dcd00e322b`.  
**Encoder:** `sentence-transformers/all-MiniLM-L6-v2`, rewizja `1110a243fdf4706b3f48f1d95db1a4f5529b4d41`. Wagi są pobierane z Hugging Face i nie są przechowywane w repozytorium.  
**Dane wejściowe:** Kolumna `Product Title`, konwersja wartości na tekst.  
**TF-IDF:** Małe litery, n-gramy słów (1, 2), `min_df=2`, `token_pattern=r'(?u)\b\w+\b'`, bez usuwania stop words. Słownik obejmuje 31 267 cech i został dopasowany wyłącznie na train.  
**MiniLM:** Mean pooling, normalizacja L2, 384-wymiarowe embeddingi, maksymalnie 256 tokenów. `batch_size=32`, `normalize_embeddings=True`, `convert_to_numpy=True`, `device='cpu'`. Parametry encodera pozostają zamrożone.  
**Połączenie cech:** `scipy.sparse.hstack`, kolejność: TF-IDF, następnie MiniLM. Łącznie 31 651 cech.  
**Klasyfikator:** `LogisticRegression(C=1.0, max_iter=1000, random_state=42)`, trenowany wyłącznie na train. Pozostałe hiperparametry mają wartości domyślne użytej wersji scikit-learn.  
**Próg decyzyjny:** Brak dodatkowego progu; klasę wyznacza `predict()`.  
**Seed:** 42.

## Dane i środowisko

**Źródło:** UCI Product Classification and Clustering, plik `product+classification+and+clustering.zip`.  
**SHA256 danych:** `31a79e8b25ef223759c75f6ebd3319a9a519a2aefa55802e3f90187c937c0dbe`.  
**Podział:** train — 28 338 ofert, validation — 3479 ofert, final test — 3494 oferty. Zachowano podział grupowy według `Cluster ID` z dodatkową kontrolą identycznych znormalizowanych tytułów. Wersję podziału identyfikują pliki:

- `splits/train_ids.csv` — SHA256: `cf62d26e7652640d08300e8f6521d2f24f2fb92c58d6e91f226d226a6c5b19b8`
- `splits/validation_ids.csv` — SHA256: `42d69585d518dfb39e7880b10a4db750754b213a1164dd8b1a770f266a0557b2`
- `splits/test_ids.csv` — SHA256: `17a110d7e5d93848291796d8e24dc54b6cf7bd0ba89544ea3974f33dcbf745e5`

**Środowisko:** Python 3.14.2, macOS arm64, CPU. NumPy 2.4.0, pandas 2.3.3, scikit-learn 1.8.0, PyTorch 2.15.0, sentence-transformers 6.3.0, SciPy 1.16.3 i joblib 1.5.3.

## Przechowywanie i uruchomienie

Wytrenowany TF-IDF i klasyfikator są zapisane w pliku `.joblib`. Podczas predykcji należy wczytać ten plik oraz encoder MiniLM ze wskazaną rewizją. System tworzy obie reprezentacje w ustalonej kolejności i przewiduje jedną z 10 kategorii produktów. Ewaluacja final test zostanie wykonana w `notebooks/05_final_evaluation.ipynb`, wyłącznie za pomocą `transform()`, `encode()` i `predict()`, bez ponownego treningu. Final test pozostaje nieużywany do czasu utworzenia tagu `final-freeze`.

**Odtworzenie modelu przed zamrożeniem:** Klasyfikator z pierwotnej sesji Zadania 4 nie został zapisany. Przed `final-freeze` odtworzono TF-IDF i Logistic Regression na tym samym zbiorze train, z niezmienionymi parametrami. Po zapisaniu i ponownym wczytaniu modelu predykcje dla wszystkich 3479 przykładów validation były zgodne z wynikami Zadania 4. Nie potwierdzono identyczności wag obu treningów. Do final test zostanie wykorzystany wyłącznie wskazany plik `.joblib`, bez dalszego dopasowywania.
