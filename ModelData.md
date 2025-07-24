# 📊 ModelData - Контейнер данных

ModelData — это центральный класс DmDSLab для структурированного хранения и манипулирования данными машинного обучения. Он обеспечивает единообразный интерфейс для работы с признаками, целевыми переменными и метаданными.

## 🎯 Основные возможности

- **Унифицированное хранение** признаков и целевых переменных
- **Автоматическая валидация** размерностей данных
- **Гибкое преобразование** между pandas и numpy
- **Метаинформация** о датасете
- **Выборка и манипуляция** данными
- **Интеграция** с scikit-learn и другими библиотеками

## 🏗️ Структура класса

```python
@dataclass
class ModelData:
    features: Union[np.ndarray, pd.DataFrame]
    target: Union[np.ndarray, pd.Series, None] = None
    feature_names: Optional[List[str]] = None
    info: Optional[DataInfo] = None
```

## 🚀 Создание ModelData

### Базовое создание

```python
import numpy as np
from dmdslab.datasets import ModelData

# Создание с numpy arrays
X = np.random.randn(100, 5)
y = np.random.randint(0, 2, 100)

data = ModelData(features=X, target=y)
print(f"Размер данных: {data.shape}")  # (100, 5)
print(f"Количество признаков: {data.n_features}")  # 5
print(f"Количество объектов: {data.n_samples}")  # 100
```

### Создание с pandas

```python
import pandas as pd

# Создание DataFrame
df = pd.DataFrame({
    'age': [25, 30, 35, 40],
    'income': [30000, 50000, 60000, 80000],
    'score': [0.6, 0.7, 0.8, 0.9]
})
target = pd.Series([0, 1, 1, 1], name='approved')

# ModelData автоматически преобразует в numpy и сохраняет имена
data = ModelData(features=df, target=target)

print(f"Имена признаков: {data.feature_names}")
# ['age', 'income', 'score']

print(f"Тип features: {type(data.features)}")
# <class 'numpy.ndarray'>
```

### Создание без целевой переменной

```python
# Для задач кластеризации или анализа данных
X = np.random.randn(200, 10)
unsupervised_data = ModelData(features=X)

print(f"Есть целевая переменная: {unsupervised_data.has_target}")  # False
print(f"Целевая переменная: {unsupervised_data.target}")  # None
```

### С метаинформацией

```python
from dmdslab.datasets import DataInfo
from datetime import datetime

# Создание метаинформации
info = DataInfo(
    name="Synthetic Dataset",
    description="Artificially generated data for testing",
    source="numpy.random",
    metadata={
        'created_by': 'researcher',
        'experiment_id': 'exp_001',
        'data_type': 'synthetic'
    }
)

data = ModelData(features=X, target=y, info=info)
print(f"Название датасета: {data.info.name}")
print(f"Источник: {data.info.source}")
```

## 🔍 Основные свойства

### Размерности данных

```python
data = ModelData(features=np.random.randn(1000, 15), target=np.random.randint(0, 3, 1000))

# Основная информация о размерах
print(f"Форма данных: {data.shape}")           # (1000, 15)
print(f"Количество объектов: {data.n_samples}") # 1000
print(f"Количество признаков: {data.n_features}") # 15

# Проверка наличия целевой переменной
print(f"Есть целевая переменная: {data.has_target}")  # True
```

### Имена признаков

```python
# Автоматическая генерация имен
data_auto = ModelData(features=np.random.randn(50, 3))
print(f"Автоматические имена: {data_auto.feature_names}")
# ['feature_0', 'feature_1', 'feature_2']

# Кастомные имена признаков
custom_names = ['temperature', 'humidity', 'pressure']
data_custom = ModelData(
    features=np.random.randn(50, 3),
    feature_names=custom_names
)
print(f"Кастомные имена: {data_custom.feature_names}")
# ['temperature', 'humidity', 'pressure']
```

## 🔄 Преобразования данных

### Конвертация в pandas

```python
# Создаем ModelData
data = ModelData(
    features=np.random.randn(100, 4),
    target=np.random.randint(0, 2, 100),
    feature_names=['A', 'B', 'C', 'D']
)

# Преобразуем в pandas
features_df, target_series = data.to_pandas()

print(f"Тип features_df: {type(features_df)}")     # DataFrame
print(f"Колонки: {list(features_df.columns)}")     # ['A', 'B', 'C', 'D']
print(f"Имя target_series: {target_series.name}")  # 'target'
```

### Работа с индексами

```python
# Доступ к конкретным объектам (как numpy array)
first_object = data.features[0]
first_target = data.target[0]

print(f"Первый объект: {first_object}")
print(f"Первая целевая переменная: {first_target}")

# Срезы данных
subset_features = data.features[:10]  # Первые 10 объектов
subset_target = data.target[:10]

print(f"Подмножество: {subset_features.shape}")  # (10, 4)
```

## 🎲 Выборка данных

### Выборка по количеству

```python
data = ModelData(features=np.random.randn(1000, 8), target=np.random.randint(0, 2, 1000))

# Случайная выборка 100 объектов
sample = data.sample(n=100, random_state=42)

print(f"Размер исходных данных: {data.n_samples}")     # 1000
print(f"Размер выборки: {sample.n_samples}")           # 100
print(f"Количество признаков сохранено: {sample.n_features}")  # 8

# Имена признаков тоже сохраняются
print(f"Имена признаков: {sample.feature_names == data.feature_names}")  # True
```

### Выборка по доле

```python
# Выборка 25% данных
fraction_sample = data.sample(frac=0.25, random_state=42)

print(f"25% выборка: {fraction_sample.n_samples} объектов")  # 250
```

### Стратифицированная выборка

```python
# ModelData не имеет встроенной стратификации, но можно использовать scikit-learn
from sklearn.model_selection import train_test_split

# Стратифицированная выборка
indices = np.arange(len(data.features))
_, sample_indices = train_test_split(
    indices, 
    test_size=0.3, 
    stratify=data.target, 
    random_state=42
)

# Создание выборки по индексам
stratified_sample = ModelData(
    features=data.features[sample_indices],
    target=data.target[sample_indices],
    feature_names=data.feature_names,
    info=data.info
)

print(f"Стратифицированная выборка: {stratified_sample.n_samples}")
```

## 📋 Копирование данных

```python
# Создание независимой копии
original = ModelData(features=np.random.randn(100, 5), target=np.random.randn(100))
copy_data = original.copy()

# Изменение копии не влияет на оригинал
copy_data.features[0, 0] = 999
print(f"Оригинал не изменился: {original.features[0, 0] != 999}")  # True

# Все атрибуты копируются
print(f"Имена признаков скопированы: {copy_data.feature_names == original.feature_names}")
```

## ⚠️ Валидация данных

ModelData автоматически проводит валидацию при создании:

```python
# Пример ошибки валидации
try:
    X = np.random.randn(100, 5)
    y = np.random.randn(50)  # Неправильный размер!
    
    invalid_data = ModelData(features=X, target=y)
except ValueError as e:
    print(f"Ошибка валидации: {e}")
    # Ошибка валидации: Количество объектов в features (100) не совпадает с target (50)
```

## 🔗 Интеграция с scikit-learn

```python
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline

# Создание данных
data = ModelData(
    features=np.random.randn(500, 10),
    target=np.random.randint(0, 2, 500)
)

# Использование с scikit-learn
X, y = data.features, data.target

# Создание и обучение модели
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', LogisticRegression(random_state=42))
])

pipeline.fit(X, y)
predictions = pipeline.predict(X)

print(f"Точность: {pipeline.score(X, y):.3f}")
```

## 🔬 Расширенные примеры

### Работа с временными рядами

```python
import pandas as pd

# Создание временного ряда
dates = pd.date_range('2023-01-01', periods=365, freq='D')
time_features = np.column_stack([
    np.sin(2 * np.pi * np.arange(365) / 365),  # Сезонность
    np.random.randn(365),                       # Шум
    np.arange(365) / 365                        # Тренд
])
time_target = np.random.randn(365)

# Создание с метаданными временного ряда
time_info = DataInfo(
    name="Daily Time Series",
    metadata={
        'start_date': '2023-01-01',
        'end_date': '2023-12-31',
        'frequency': 'daily',
        'features': ['seasonality', 'noise', 'trend']
    }
)

time_data = ModelData(
    features=time_features,
    target=time_target,
    feature_names=['seasonality', 'noise', 'trend'],
    info=time_info
)

print(f"Временной ряд: {time_data.shape}")
print(f"Период: {time_data.info.metadata['start_date']} - {time_data.info.metadata['end_date']}")
```

### Обработка категориальных данных

```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

# Исходные данные с категориями
categories = np.random.choice(['A', 'B', 'C'], 200)
numerical = np.random.randn(200, 3)

# Кодирование категорий
le = LabelEncoder()
categories_encoded = le.fit_transform(categories)

# Объединение с численными признаками
all_features = np.column_stack([categories_encoded, numerical])

categorical_data = ModelData(
    features=all_features,
    target=np.random.randint(0, 2, 200),
    feature_names=['category', 'num1', 'num2', 'num3']
)

print(f"Данные с категориями: {categorical_data.shape}")
print(f"Уникальные значения категории: {np.unique(categorical_data.features[:, 0])}")
```

### Работа с пропущенными значениями

```python
# Создание данных с пропусками
features_with_nan = np.random.randn(100, 5)
features_with_nan[np.random.rand(100, 5) < 0.1] = np.nan  # 10% пропусков

nan_data = ModelData(
    features=features_with_nan,
    target=np.random.randint(0, 2, 100),
    feature_names=['f1', 'f2', 'f3', 'f4', 'f5']
)

# Проверка пропусков
nan_count = np.isnan(nan_data.features).sum()
print(f"Количество пропусков: {nan_count}")

# Заполнение пропусков средними значениями
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy='mean')
features_imputed = imputer.fit_transform(nan_data.features)

clean_data = ModelData(
    features=features_imputed,
    target=nan_data.target,
    feature_names=nan_data.feature_names
)

print(f"После заполнения пропусков: {np.isnan(clean_data.features).sum()}")
```

## 💡 Лучшие практики

### 1. Используйте метаданные

```python
# Всегда добавляйте информацию о датасете
info = DataInfo(
    name="Experiment_A_Dataset",
    description="Features extracted using method X",
    metadata={
        'preprocessing': 'standardized',
        'feature_selection': 'none',
        'outliers_removed': True,
        'train_size': 0.8
    }
)

data = ModelData(features=X, target=y, info=info)
```

### 2. Сохраняйте имена признаков

```python
# Осмысленные имена помогают в анализе
meaningful_names = ['age', 'income', 'education_years', 'experience']
data = ModelData(features=X, target=y, feature_names=meaningful_names)
```

### 3. Валидируйте данные

```python
# Проверяйте данные после создания
assert data.has_target, "Датасет должен содержать целевую переменную"
assert data.n_features > 0, "Датасет должен содержать признаки"
assert not np.any(np.isnan(data.features)), "Данные не должны содержать NaN"
```

### 4. Используйте копирование для экспериментов

```python
# Создавайте копии для разных экспериментов
base_data = ModelData(features=X, target=y)

# Эксперимент 1: только подмножество признаков
exp1_data = base_data.copy()
exp1_data.features = exp1_data.features[:, :5]  # Первые 5 признаков

# Эксперимент 2: выборка данных
exp2_data = base_data.sample(frac=0.5, random_state=42)
```

## 🚫 Частые ошибки

### 1. Несовпадение размеров

```python
# ❌ Неправильно
X = np.random.randn(100, 5)
y = np.random.randn(90)  # Размер не совпадает!

# ✅ Правильно
X = np.random.randn(100, 5)
y = np.random.randn(100)
data = ModelData(features=X, target=y)
```

### 2. Изменение оригинальных данных

```python
# ❌ Неправильно - изменяет оригинальные данные
original_X = np.random.randn(100, 5)
data = ModelData(features=original_X)
data.features[0, 0] = 999  # Изменяет original_X!

# ✅ Правильно - используйте копию
data = ModelData(features=original_X.copy())
```

### 3. Потеря метаданных при операциях

```python
# ❌ Неправильно - теряем метаданные
subset = ModelData(features=data.features[:50])

# ✅ Правильно - сохраняем метаданные
subset = ModelData(
    features=data.features[:50],
    target=data.target[:50] if data.has_target else None,
    feature_names=data.feature_names,
    info=data.info
)
```

---

**Следующий шаг**: Изучите [DataSplit](https://github.com/Dmatryus/DmDSLab/wiki/DataSplit) для работы с разбиениями данных!