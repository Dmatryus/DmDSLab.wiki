# Примеры использования

## Базовые примеры

### Загрузка и исследование датасета
```python
from dmdslab.datasets import load_uci_by_name

# Загрузка датасета
iris = load_uci_by_name('iris')

# Основная информация
print(f"Название: {iris.metadata['name']}")
print(f"Размер: {iris.shape}")
print(f"Признаки: {iris.feature_names}")
print(f"Тип задачи: {iris.task_type}")

# Преобразование в pandas для анализа
features_df, target_series = iris.to_pandas()
print("\nПервые 5 строк:")
print(features_df.head())
print("\nРаспределение классов:")
print(target_series.value_counts())
```

### Создание train/test разбиения
```python
from dmdslab.datasets import create_data_split

# Простое разбиение 80/20
split = create_data_split(iris.features, iris.target, test_size=0.2, random_state=42)

print(f"Train: {split.train.n_samples} samples")
print(f"Test: {split.test.n_samples} samples")

# Стратифицированное разбиение
split_stratified = create_data_split(
    iris.features, 
    iris.target, 
    test_size=0.2, 
    stratify=True, 
    random_state=42
)
```

## Машинное обучение

### Классификация с RandomForest
```python
from dmdslab.datasets import load_uci_by_name, create_data_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# Загрузка данных
wine = load_uci_by_name('wine')

# Разбиение на выборки
split = create_data_split(wine.features, wine.target, test_size=0.2, random_state=42)

# Обучение модели
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(split.train.features, split.train.target)

# Предсказание
predictions = model.predict(split.test.features)

# Оценка
accuracy = accuracy_score(split.test.target, predictions)
print(f"Accuracy: {accuracy:.3f}")
print("\nClassification Report:")
print(classification_report(split.test.target, predictions))
```

### Кросс-валидация
```python
from dmdslab.datasets import load_uci_by_name, create_kfold_data
from sklearn.svm import SVC
from sklearn.preprocessing import StandardScaler
import numpy as np

# Загрузка данных
data = load_uci_by_name('breast_cancer')

# Создание 5-fold разбиений
kfolds = create_kfold_data(data.features, data.target, n_splits=5, random_state=42)

# Обучение и оценка на каждом фолде
scores = []
for i, fold in enumerate(kfolds):
    # Масштабирование
    scaler = StandardScaler()
    X_train = scaler.fit_transform(fold.train.features)
    X_val = scaler.transform(fold.validation.features)
    
    # Обучение
    model = SVC(kernel='rbf', random_state=42)
    model.fit(X_train, fold.train.target)
    
    # Оценка
    score = model.score(X_val, fold.validation.target)
    scores.append(score)
    print(f"Fold {i+1}: {score:.3f}")

print(f"\nСредняя точность: {np.mean(scores):.3f} ± {np.std(scores):.3f}")
```

## Работа с кешем

### Управление кешированием
```python
from dmdslab.datasets.uci import UCIDatasetManager
import time

# Создание менеджера
manager = UCIDatasetManager(show_progress=True)

# Первая загрузка (из интернета)
start = time.time()
data1 = manager.load_dataset(53)
print(f"Первая загрузка: {time.time() - start:.2f} сек")

# Вторая загрузка (из кеша)
start = time.time()
data2 = manager.load_dataset(53)
print(f"Загрузка из кеша: {time.time() - start:.2f} сек")

# Информация о кеше
info = manager.get_cache_info()
print(f"\nДатасетов в кеше: {info['total_datasets']}")
print(f"Размер кеша: {info['total_size']}")

# Принудительная перезагрузка
data3 = manager.load_dataset(53, force_reload=True)
```

### Пакетная загрузка датасетов
```python
from dmdslab.datasets.uci import UCIDatasetManager

manager = UCIDatasetManager(show_progress=True)

# ID популярных датасетов для классификации
dataset_ids = [
    53,   # Iris
    17,   # Breast Cancer Wisconsin
    19,   # Wine
    45,   # Heart Disease
    73,   # Mushroom
]

# Загрузка всех датасетов
datasets = manager.load_datasets(dataset_ids)

# Анализ загруженных датасетов
for i, data in enumerate(datasets):
    if isinstance(data, Exception):
        print(f"Ошибка загрузки ID {dataset_ids[i]}: {data}")
    else:
        print(f"{data.metadata['name']}:")
        print(f"  Размер: {data.shape}")
        print(f"  Тип задачи: {data.task_type}")
        print()
```

## Препроцессинг данных

### Работа с пропущенными значениями
```python
from dmdslab.datasets import load_uci_dataset
import numpy as np
import pandas as pd

# Загружаем датасет с пропусками (например, Adult)
data = load_uci_dataset(2)  # Adult dataset

# Преобразуем в pandas
features_df, target_series = data.to_pandas()

# Анализ пропусков
print("Пропущенные значения по столбцам:")
print(features_df.isnull().sum())

# Заполнение пропусков
# Для числовых - медианой
numeric_columns = features_df.select_dtypes(include=[np.number]).columns
features_df[numeric_columns] = features_df[numeric_columns].fillna(
    features_df[numeric_columns].median()
)

# Для категориальных - модой
categorical_columns = features_df.select_dtypes(include=['object']).columns
for col in categorical_columns:
    features_df[col] = features_df[col].fillna(features_df[col].mode()[0])
```

### Кодирование категориальных признаков
```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
import pandas as pd

# Предположим, у нас есть датасет с категориальными признаками
# Определяем категориальные столбцы
categorical_features = features_df.select_dtypes(include=['object']).columns

# Label Encoding для бинарных признаков
le = LabelEncoder()
for col in categorical_features:
    if features_df[col].nunique() == 2:
        features_df[col] = le.fit_transform(features_df[col])

# One-Hot Encoding для остальных
features_encoded = pd.get_dummies(features_df, columns=[
    col for col in categorical_features 
    if features_df[col].dtype == 'object'
])
```

## Визуализация

### Исследование данных
```python
import matplotlib.pyplot as plt
import seaborn as sns
from dmdslab.datasets import load_uci_by_name

# Загрузка данных
iris = load_uci_by_name('iris')
features_df, target_series = iris.to_pandas()

# Добавляем целевую переменную
features_df['species'] = target_series

# Pairplot для визуализации
plt.figure(figsize=(12, 10))
sns.pairplot(features_df, hue='species', diag_kind='kde')
plt.suptitle('Iris Dataset Pairplot', y=1.02)
plt.show()

# Корреляционная матрица
plt.figure(figsize=(10, 8))
correlation_matrix = features_df.drop('species', axis=1).corr()
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', center=0)
plt.title('Feature Correlation Matrix')
plt.show()
```

## Создание собственных данных

### Использование ModelData для синтетических данных
```python
from dmdslab.datasets import ModelData, DataInfo
import numpy as np
from sklearn.datasets import make_classification

# Генерация синтетических данных
X, y = make_classification(
    n_samples=1000,
    n_features=20,
    n_informative=15,
    n_redundant=5,
    n_classes=3,
    random_state=42
)

# Создание метаинформации
info = DataInfo(
    name="synthetic_multiclass",
    description="Синтетический датасет для мультиклассовой классификации",
    source="sklearn.make_classification",
    metadata={
        "n_classes": 3,
        "n_informative_features": 15,
        "n_redundant_features": 5
    }
)

# Создание контейнера данных
synthetic_data = ModelData(
    features=X,
    target=y,
    feature_names=[f"feature_{i}" for i in range(20)],
    info=info
)

# Работа с данными как с обычным датасетом
split = create_data_split(
    synthetic_data.features,
    synthetic_data.target,
    test_size=0.2,
    random_state=42
)
```

## См. также
- [ML Data Container](https://github.com/Dmatryus/DmDSLab/wiki/ML-Data-Container) - детали работы с контейнерами данных
- [UCI Dataset Loader](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Dataset-Loader) - детали работы с UCI репозиторием