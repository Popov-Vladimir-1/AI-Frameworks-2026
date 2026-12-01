# Фреймворки искусственного интеллекта

Лабораторные работы по классификации и регрессии: модели sklearn, проверка гипотез, подбор параметров и собственные реализации на NumPy.

## Лабораторные работы

| Работа | Тема | Ноутбук |
| --- | --- | --- |
| [ЛР1](lab1/README.md) | Метод ближайших соседей | [lab1_knn.ipynb](lab1/lab1_knn.ipynb) |
| [ЛР2](lab2/README.md) | Логистическая и линейная регрессии | [lab2_regression.ipynb](lab2/lab2_regression.ipynb) |
| [ЛР3](lab3/README.md) | Решающее дерево | [lab3_trees.ipynb](lab3/lab3_trees.ipynb) |
| [ЛР4](lab4/README.md) | Случайный лес | [lab4_random_forest.ipynb](lab4/lab4_random_forest.ipynb) |
| [ЛР5](lab5/README.md) | Градиентный бустинг | [lab5_gradient_boosting.ipynb](lab5/lab5_gradient_boosting.ipynb) |

В каждой папке находятся ноутбук работы, входные CSV и README.

## Итоговое сравнение

[comparison.ipynb](comparison.ipynb) находится отдельно, в корне репозитория. В нем сопоставлены результаты всех пяти работ: исходные модели, варианты после подбора и собственные реализации. Таблицы содержат сохраненные метрики выполненных лабораторных.

## Данные

- [VertebralColumnDataSet](https://www.kaggle.com/datasets/caesarlupum/vertebralcolumndataset) - классификация пациентов на три класса по биомеханическим признакам.
- [Graduate Admission 2](https://www.kaggle.com/datasets/mohansacharya/graduate-admissions) - прогноз Chance of Admit по показателям заявок на обучение.

Во всех работах используются одинаковые разбиения данных. Основные метрики - F1 macro для классификации и RMSE для регрессии.
