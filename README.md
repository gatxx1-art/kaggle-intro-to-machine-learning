# Kaggle: Intro to Machine Learning

Rozwiązane ćwiczenia z kursu [Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning). Zadaniem jest prognozowanie cen domów w Ames (Iowa).

Autor: Kamil Kupczyk

## Notatniki

| Nr | Plik | Temat |
|---|---|---|
| 1 | [exercise-explore-your-data](exercise-explore-your-data.ipynb) | wczytanie i przegląd danych |
| 2 | [exercise-your-first-machine-learning-model](exercise-your-first-machine-learning-model.ipynb) | pierwsze drzewo decyzyjne |
| 3 | [exercise-model-validation](exercise-model-validation.ipynb) | podział danych i błąd na walidacji |
| 4 | [exercise-underfitting-and-overfitting](exercise-underfitting-and-overfitting.ipynb) | dobór wielkości drzewa |
| 5 | [exercise-random-forests](exercise-random-forests.ipynb) | las losowy |
| 6 | [exercise-machine-learning-competitions](exercise-machine-learning-competitions.ipynb) | prognozy do konkursu |

## Wyniki

Średni błąd bezwzględny (MAE) na tych samych 365 domach walidacyjnych:

| Model | MAE [USD] |
|---|---|
| Drzewo bez limitu liści | 29 653 |
| Drzewo, 100 liści | 27 283 |
| Las losowy | 21 857 |

## Uruchomienie

Notatniki korzystają z danych i modułu `learntools` dostępnych na Kaggle. Najprościej wgrać je tam przez **File → Import Notebook** i dodać zbiór `home-data-for-ml-course`.
