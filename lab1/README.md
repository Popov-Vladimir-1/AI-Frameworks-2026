# Лабораторная работа №1. Метод ближайших соседей

Исследование KNN для классификации и регрессии. Сравниваются исходные и улучшенные модели sklearn, а также собственные реализации на NumPy.

## Данные

- [VertebralColumnDataSet](https://www.kaggle.com/datasets/caesarlupum/vertebralcolumndataset) - классификация пациентов по шести биомеханическим признакам.
- [Graduate Admission 2](https://www.kaggle.com/datasets/mohansacharya/graduate-admissions) - прогноз Chance of Admit по учебным показателям и исследовательскому опыту.

## Содержание работы

1. Подготовка и анализ данных.
2. Обучение исходных моделей.
3. Проверка предобработки и подбор параметров на кросс-валидации.
4. Реализация собственного KNN.
5. Сравнение результатов и выводы.

Для классификации используются F1 macro, accuracy, precision macro и recall macro. Для регрессии - RMSE, MAE и R².

## Файлы

- `lab1_knn.ipynb` - код, пояснения и результаты.
- `column_3C.csv` - данные классификации.
- `Admission_Predict_Ver1.1.csv` - данные Graduate Admission для регрессии.

## Запуск

Поместить три файла в одну папку, открыть `lab1_knn.ipynb` в Jupyter и выполнить ячейки сверху вниз.
