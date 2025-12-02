🎬 Movie Recommender System

System rekomendacji filmów zbudowany przy użyciu dwóch metod:
FunkSVD (matrix factorization) oraz kNN With Means (item-based collaborative filtering).
Projekt wykonany w ramach zajęć z Uczenia Maszynowego w Finansach.

📌 Cel projektu

Celem projektu było:

przygotowanie danych i ich eksploracja (EDA),

stworzenie dwóch modeli systemów rekomendacji:

FunkSVD (Funk Singular Value Decomposition),

kNN With Means (item-based),

przeprowadzenie walidacji krzyżowej,

dostrojenie parametrów metodą Grid Search,

wygenerowanie rekomendacji po obejrzeniu filmów:

NeverEnding Story III

📁 Struktura projektu
movie-recommender-system/
│
├── notebooks/
│   ├── 03-11-25-sys-rekomendacyjne.ipynb   # główny notebook projektu
│   ├── 17-11-2025.ipynb                    # dodatkowe analizy
│
├── models/                                 # (opcjonalnie) modele zapisane lokalnie
│
├── data/                                   # folder na dane (nie znajduje się w repo)
│
├── .gitignore
└── README.md

🧠 Zastosowane algorytmy
🔵 1. FunkSVD (Funk Singular Value Decomposition)

Model wykorzystuje:

czynniki latentne,

bias użytkowników i filmów,

optymalizację gradientową,

regularyzację,

uczenie przez epoki.

Parametry:

n_factors = 20

n_epochs = 10

lr = 0.005

reg = 0.02

🟢 2. kNN With Means (Item-Based CF)

obliczanie średnich ocen filmów,

centrowanie ocen użytkowników,

podobieństwo kosinusowe między filmami,

przewidywanie oceny na podstawie k najbardziej podobnych filmów.

🔧 Grid Search + Cross Validation

Dla kNN testowano wartości:

k = 3, 4, 5, 6, 7, 8, 9, 10


Użyto:

KFold (k=3)

metryki RMSE

Wyniki RMSE (średnie z 3 foldów):
k=3  → 0.925
k=4  → 0.902
k=5  → 0.889
k=6  → 0.880
k=7  → 0.875
k=8  → 0.871
k=9  → 0.868
k=10 → 0.866   ← najlepszy wynik

👉 Wybrane najlepsze k:
k = 10
🎥 Rekomendacje końcowe

Na podstawie obejrzanych filmów:

NeverEnding Story III

Pi

oba modele wygenerowały listę filmów, które użytkownik powinien lubić.
Pełne zestawienie rekomendacji znajduje się w notebooku.

📦 Dane

Dane muszą zostać dodane lokalnie do:

data/


W projekcie użyto plików:

ratings.csv

movies.csv

tags.csv

(lub danych z folderu "dane-do-case")

Ze względu na rozmiar nie znajdują się w repozytorium.
