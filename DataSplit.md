# 🔄 DataSplit - Разбиения данных

DataSplit — это класс для структурированного хранения и управления разбиениями данных на обучающую, валидационную и тестовую выборки. Он обеспечивает гибкую организацию данных для различных сценариев машинного обучения.

## 🎯 Основные возможности

- **🔀 Гибкие конфигурации** разбиений (train/test, train/val, train/val/test)
- **📊 Автоматический расчет** размеров и пропорций выборок
- **📋 Метаинформация** о параметрах разбиения
- **🔍 Удобные методы** для доступа к данным
- **✅ Валидация** корректности разбиений
- **🔗 Интеграция** с ModelData и scikit-learn

## 🏗️ Структура класса

```python
@dataclass
class DataSplit:
    train: ModelData                        # Обучающая выборка (обязательно)
    test: Optional[ModelData] = None        # Тестовая выборка
    validation: Optional[ModelData] = None  # Валидационная выборка
    split_info: Dict[str, Any] = field(default_factory=dict)  # Метаданные
```

## 📊 Типы разбиений

### 1. Train-Only (только обучение)

Используется для кросс-валидации или когда внешнее тестирование не требуется.

```python
from dmdslab.datasets import ModelData, DataSplit
import numpy as np

# Создание данных
X = np.random.randn(1000, 10)
y = np.random.randint(0, 2, 1000)
train_data = ModelData(features=X, target=y)

# Только обучающая выборка
train_only_split = DataSplit(train=train_data)

print(f"Тип разбиения: train-only")
print(f"Размер обучающей выборки: {train_only_split.train.n_samples}")
print(f"Есть тестовые данные: {train_only_split.has_test}")
print(f"Есть валидационные данные: {train_only_split.has_validation}")
```

### 2. Train/Test разбиение

Классическое разбиение для финального тестирования модели.

```python
from sklearn.model_selection import train_test_split

# Создание train/test разбиения
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

train_data = ModelData(features=X_train, target=y_train)
test_data = ModelData(features=X_test, target=y_test)

train_test_split = DataSplit(
    train=train_data,
    test=test_data,
    split_info={
        'test_size': 0.2,
        'random_state': 42,
        'split_type': 'train_test'
    }
)

print(f"Train: {train_test_split.train.n_samples}")
print(f"Test: {train_test_split.test.n_samples}")
print(f"Пропорции: {train_test_split.get_split_ratios()}")
```

### 3. Train/Validation разбиение

Для настройки гиперпараметров без финального тестирования.

```python
# Train/validation разбиение
X_train, X_val, y_train, y_val = train_test_split(
    X, y, test_size=0.25, random_state=42
)

train_data = ModelData(features=X_train, target=y_train)
val_data = ModelData(features=X_val, target=y_val)

train_val_split = DataSplit(
    train=train_data,
    validation=val_data,
    split_info={
        'validation_size': 0.25,
        'split_type': 'train_validation'
    }
)

print(f"Train: {train_val_split.train.n_samples}")
print(f"Validation: {train_val_split.validation.n_samples}")
```

### 4. Train/Validation/Test разбиение

Полное разбиение для комплексной валидации.

```python
# Сначала отделяем тест
X_temp, X_test, y_temp, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Затем train и validation
X_train, X_val, y_train, y_val = train_test_split(
    X_temp, y_temp, test_size=0.25, random_state=42  # 0.25 от 80% = 20% от общего
)

train_data = ModelData(features=X_train, target=y_train)
val_data = ModelData(features=X_val, target=y_val)
test_data = ModelData(features=X_test, target=y_test)

full_split = DataSplit(
    train=train_data,
    validation=val_data,
    test=test_data,
    split_info={
        'test_size': 0.2,
        'validation_size': 0.2,
        'train_size': 0.6,
        'split_type': 'train_validation_test'
    }
)

print("Полное разбиение:")
for name, data in full_split.get_all_data():
    print(f"  {name}: {data.n_samples} объектов")
```

## 🔍 Основные методы и свойства

### Проверка наличия выборок

```python
split = DataSplit(train=train_data, test=test_data)

# Проверки наличия
print(f"Есть обучающие данные: True")  # Всегда True
print(f"Есть тестовые данные: {split.has_test}")
print(f"Есть валидационные данные: {split.has_validation}")

# Доступ к данным
if split.has_test:
    print(f"Размер теста: {split.test.n_samples}")
    
if split.has_validation:
    print(f"Размер валидации: {split.validation.n_samples}")
```

### Получение пропорций

```python
# Расчет пропорций всех выборок
ratios = full_split.get_split_ratios()

print("Пропорции выборок:")
for split_name, ratio in ratios.items():
    print(f"  {split_name}: {ratio:.1%}")

# Проверка, что сумма равна 1
total_ratio = sum(ratios.values())
print(f"Общая сумма: {total_ratio:.3f}")
```

### Получение всех данных

```python
# Итерация по всем доступным выборкам
all_data = full_split.get_all_data()

print("Все доступные выборки:")
for name, data in all_data:
    print(f"  {name}: {data.n_samples} объектов, {data.n_features} признаков")
    
# Можно использовать для обработки
for name, data in all_data:
    print(f"Среднее значение признаков в {name}: {np.mean(data.features):.3f}")
```

### Метаинформация о разбиении

```python
# Автоматически вычисляемая информация
print("Информация о разбиении:")
print(f"  Общий размер: {full_split.split_info['total_size']}")
print(f"  Размер train: {full_split.split_info['train_size']}")

if 'test_size' in full_split.split_info:
    print(f"  Размер test: {full_split.split_info['test_size']}")
    
if 'validation_size' in full_split.split_info:
    print(f"  Размер validation: {full_split.split_info['validation_size']}")

# Дополнительная метаинформация
if 'split_type' in full_split.split_info:
    print(f"  Тип разбиения: {full_split.split_info['split_type']}")
```

## 🎲 Создание разбиений с помощью create_data_split

### Простое train/test

```python
from dmdslab.datasets import create_data_split

# Автоматическое создание train/test
X = np.random.randn(1000, 8)
y = np.random.randint(0, 3, 1000)

simple_split = create_data_split(
    features=X,
    y=y,
    test_size=0.2,
    random_state=42
)

print(f"Создано разбиение: {simple_split.split_info['split_type']}")
print(f"Train: {simple_split.train.n_samples}, Test: {simple_split.test.n_samples}")
```

### С валидацией

```python
# Train/validation/test разбиение
validation_split = create_data_split(
    features=X,
    y=y,
    test_size=0.2,
    validation_size=0.2,
    random_state=42
)

print("Разбиение с валидацией:")
ratios = validation_split.get_split_ratios()
for name, ratio in ratios.items():
    print(f"  {name}: {ratio:.1%}")
```

### Стратифицированное разбиение

```python
# Создание несбалансированных данных
np.random.seed(42)
X_imbalanced = np.random.randn(1000, 5)
y_imbalanced = np.random.choice([0, 1], 1000, p=[0.8, 0.2])  # Дисбаланс 80:20

print(f"Исходное распределение классов:")
unique, counts = np.unique(y_imbalanced, return_counts=True)
for cls, count in zip(unique, counts):
    print(f"  Класс {cls}: {count} ({count/len(y_imbalanced):.1%})")

# Стратифицированное разбиение
stratified_split = create_data_split(
    features=X_imbalanced,
    y=y_imbalanced,
    test_size=0.2,
    stratify=True,
    random_state=42
)

# Проверка сохранения пропорций
print(f"\nПропорции в train:")
train_unique, train_counts = np.unique(stratified_split.train.target, return_counts=True)
for cls, count in zip(train_unique, train_counts):
    print(f"  Класс {cls}: {count/len(stratified_split.train.target):.1%}")

print(f"Пропорции в test:")
test_unique, test_counts = np.unique(stratified_split.test.target, return_counts=True)
for cls, count in zip(test_unique, test_counts):
    print(f"  Класс {cls}: {count/len(stratified_split.test.target):.1%}")
```

## 🔄 K-fold кросс-валидация

### Создание k-fold разбиений

```python
from dmdslab.datasets import create_kfold_data

# Создание 5-fold разбиений
X = np.random.randn(500, 6)
y = np.random.randint(0, 2, 500)

kfold_splits = create_kfold_data(
    features=X,
    y=y,
    n_splits=5,
    shuffle=True,
    random_state=42
)

print(f"Создано {len(kfold_splits)} фолдов")

# Анализ каждого фолда
for i, fold in enumerate(kfold_splits):
    print(f"Фолд {i}:")
    print(f"  Train: {fold.train.n_samples} объектов")
    print(f"  Validation: {fold.validation.n_samples} объектов")
    print(f"  Метаданные: fold={fold.split_info['fold']}, n_splits={fold.split_info['n_splits']}")
```

### Использование k-fold с моделями

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# Кросс-валидация вручную
scores = []
models = []

for i, fold in enumerate(kfold_splits):
    # Обучение на train, валидация на validation
    model = LogisticRegression(random_state=42, max_iter=1000)
    model.fit(fold.train.features, fold.train.target)
    
    # Предсказание на validation
    val_pred = model.predict(fold.validation.features)
    score = accuracy_score(fold.validation.target, val_pred)
    
    scores.append(score)
    models.append(model)
    
    print(f"Фолд {i}: accuracy = {score:.3f}")

print(f"\nСредняя точность: {np.mean(scores):.3f} ± {np.std(scores):.3f}")
```

### Продвинутая k-fold валидация

```python
def advanced_kfold_validation(X, y, model_class, n_splits=5, **model_params):
    """Продвинутая k-fold валидация с детальной статистикой."""
    
    kfold_splits = create_kfold_data(X, y, n_splits=n_splits, random_state=42)
    
    results = {
        'fold_scores': [],
        'fold_predictions': [],
        'fold_models': [],
        'class_distributions': []
    }
    
    for i, fold in enumerate(kfold_splits):
        # Обучение модели
        model = model_class(random_state=42, **model_params)
        model.fit(fold.train.features, fold.train.target)
        
        # Предсказания
        val_pred = model.predict(fold.validation.features)
        val_score = model.score(fold.validation.features, fold.validation.target)
        
        # Распределение классов в валидации
        val_unique, val_counts = np.unique(fold.validation.target, return_counts=True)
        class_dist = dict(zip(val_unique, val_counts / len(fold.validation.target)))
        
        # Сохранение результатов
        results['fold_scores'].append(val_score)
        results['fold_predictions'].append(val_pred)
        results['fold_models'].append(model)
        results['class_distributions'].append(class_dist)
        
        print(f"Фолд {i}: score={val_score:.3f}, classes={class_dist}")
    
    # Итоговая статистика
    mean_score = np.mean(results['fold_scores'])
    std_score = np.std(results['fold_scores'])
    
    print(f"\n📊 Итоговые результаты:")
    print(f"   Средняя точность: {mean_score:.3f} ± {std_score:.3f}")
    print(f"   Минимальная: {min(results['fold_scores']):.3f}")
    print(f"   Максимальная: {max(results['fold_scores']):.3f}")
    
    return results

# Использование
results = advanced_kfold_validation(
    X_imbalanced, y_imbalanced, 
    LogisticRegression, 
    n_splits=3,
    max_iter=1000
)
```

## 🔗 Интеграция с scikit-learn

### Прямое использование с моделями

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

# Создание разбиения
split = create_data_split(X, y, test_size=0.3, random_state=42)

# Обучение модели
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(split.train.features, split.train.target)

# Предсказания
test_predictions = model.predict(split.test.features)

# Оценка качества
print("Отчет по классификации:")
print(classification_report(split.test.target, test_predictions))
```

### Использование с Pipeline

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

# Создание пайплайна
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', LogisticRegression(random_state=42))
])

# Использование с DataSplit
split = create_data_split(X, y, test_size=0.2, validation_size=0.2, random_state=42)

# Обучение на train
pipeline.fit(split.train.features, split.train.target)

# Валидация на validation
val_score = pipeline.score(split.validation.features, split.validation.target)
print(f"Валидационная точность: {val_score:.3f}")

# Финальное тестирование на test
test_score = pipeline.score(split.test.features, split.test.target)
print(f"Тестовая точность: {test_score:.3f}")
```

### Интеграция с GridSearchCV

```python
from sklearn.model_selection import GridSearchCV

# Создание разбиения для внешней валидации
outer_split = create_data_split(X, y, test_size=0.2, random_state=42)

# Параметры для поиска
param_grid = {
    'classifier__C': [0.1, 1.0, 10.0],
    'classifier__penalty': ['l1', 'l2']
}

# GridSearch на обучающих данных
grid_search = GridSearchCV(
    pipeline,
    param_grid,
    cv=5,
    scoring='accuracy',
    random_state=42
)

# Обучение с подбором параметров
grid_search.fit(outer_split.train.features, outer_split.train.target)

print(f"Лучшие параметры: {grid_search.best_params_}")
print(f"Лучший CV score: {grid_search.best_score_:.3f}")

# Оценка на внешнем тесте
final_score = grid_search.score(outer_split.test.features, outer_split.test.target)
print(f"Финальная точность: {final_score:.3f}")
```

## 📊 Анализ разбиений

### Статистический анализ

```python
def analyze_split_statistics(split):
    """Анализ статистических характеристик разбиения."""
    
    print("📊 Статистический анализ разбиения:")
    print("=" * 50)
    
    for name, data in split.get_all_data():
        features = data.features
        target = data.target
        
        print(f"\n{name.upper()} ({data.n_samples} объектов):")
        
        # Статистики признаков
        print(f"  Признаки:")
        print(f"    Среднее: {np.mean(features):.3f}")
        print(f"    Стд. отклонение: {np.std(features):.3f}")
        print(f"    Мин/Макс: {np.min(features):.3f} / {np.max(features):.3f}")
        
        # Статистики целевой переменной
        if target is not None:
            print(f"  Целевая переменная:")
            unique, counts = np.unique(target, return_counts=True)
            for cls, count in zip(unique, counts):
                print(f"    Класс {cls}: {count} ({count/len(target):.1%})")

# Анализ разбиения
split = create_data_split(X_imbalanced, y_imbalanced, test_size=0.2, stratify=True, random_state=42)
analyze_split_statistics(split)
```

### Визуализация разбиений

```python
def visualize_split_distribution(split, feature_idx=0):
    """Визуализация распределения признака по разбиениям."""
    
    try:
        import matplotlib.pyplot as plt
        
        fig, axes = plt.subplots(1, len(split.get_all_data()), figsize=(15, 5))
        if len(split.get_all_data()) == 1:
            axes = [axes]
        
        for i, (name, data) in enumerate(split.get_all_data()):
            ax = axes[i]
            
            # Гистограмма признака
            feature_data = data.features[:, feature_idx]
            ax.hist(feature_data, bins=30, alpha=0.7, edgecolor='black')
            ax.set_title(f'{name}\n({data.n_samples} объектов)')
            ax.set_xlabel(f'Признак {feature_idx}')
            ax.set_ylabel('Частота')
            
            # Статистики
            mean_val = np.mean(feature_data)
            std_val = np.std(feature_data)
            ax.axvline(mean_val, color='red', linestyle='--', 
                      label=f'μ={mean_val:.2f}, σ={std_val:.2f}')
            ax.legend()
        
        plt.tight_layout()
        plt.title(f'Распределение признака {feature_idx} по разбиениям', y=1.02)
        plt.show()
        
    except ImportError:
        print("matplotlib не установлен. Установите для визуализации: pip install matplotlib")

# Визуализация (если доступен matplotlib)
# visualize_split_distribution(split, feature_idx=0)
```

## 🛠️ Продвинутые техники

### Временные разбиения

```python
def create_temporal_split(X, y, time_column, split_date):
    """Создание временного разбиения по дате."""
    
    # Разделение по времени
    train_mask = time_column <= split_date
    test_mask = time_column > split_date
    
    train_data = ModelData(
        features=X[train_mask],
        target=y[train_mask] if y is not None else None
    )
    
    test_data = ModelData(
        features=X[test_mask],
        target=y[test_mask] if y is not None else None
    )
    
    temporal_split = DataSplit(
        train=train_data,
        test=test_data,
        split_info={
            'split_type': 'temporal',
            'split_date': split_date,
            'train_period': f"до {split_date}",
            'test_period': f"после {split_date}"
        }
    )
    
    return temporal_split

# Пример временного разбиения
import pandas as pd

dates = pd.date_range('2023-01-01', periods=1000, freq='D')
X_temporal = np.random.randn(1000, 5)
y_temporal = np.random.randint(0, 2, 1000)

split_date = pd.Timestamp('2023-09-01')
temporal_split = create_temporal_split(X_temporal, y_temporal, dates, split_date)

print(f"Временное разбиение:")
print(f"  Train: {temporal_split.train.n_samples} объектов ({temporal_split.split_info['train_period']})")
print(f"  Test: {temporal_split.test.n_samples} объектов ({temporal_split.split_info['test_period']})")
```

### Групповые разбиения

```python
def create_group_split(X, y, groups, test_groups):
    """Создание разбиения по группам (например, по пользователям)."""
    
    # Маски для групп
    test_mask = np.isin(groups, test_groups)
    train_mask = ~test_mask
    
    train_data = ModelData(
        features=X[train_mask],
        target=y[train_mask] if y is not None else None
    )
    
    test_data = ModelData(
        features=X[test_mask], 
        target=y[test_mask] if y is not None else None
    )
    
    group_split = DataSplit(
        train=train_data,
        test=test_data,
        split_info={
            'split_type': 'group',
            'train_groups': list(set(groups[train_mask])),
            'test_groups': list(test_groups),
            'n_train_groups': len(set(groups[train_mask])),
            'n_test_groups': len(test_groups)
        }
    )
    
    return group_split

# Пример группового разбиения
user_ids = np.random.randint(1, 51, 1000)  # 50 пользователей
X_grouped = np.random.randn(1000, 4)
y_grouped = np.random.randint(0, 2, 1000)

test_users = [1, 5, 10, 15, 20]  # Тестируем на этих пользователях
group_split = create_group_split(X_grouped, y_grouped, user_ids, test_users)

print(f"Групповое разбиение:")
print(f"  Train: {group_split.train.n_samples} объектов от {group_split.split_info['n_train_groups']} пользователей")
print(f"  Test: {group_split.test.n_samples} объектов от {group_split.split_info['n_test_groups']} пользователей")
```

### Пользовательские стратегии разбиения

```python
class CustomSplitter:
    """Пользовательский класс для создания разбиений."""
    
    def __init__(self, strategy='random', **kwargs):
        self.strategy = strategy
        self.params = kwargs
    
    def split(self, X, y=None):
        """Создание разбиения по выбранной стратегии."""
        
        if self.strategy == 'percentile':
            return self._percentile_split(X, y)
        elif self.strategy == 'feature_based':
            return self._feature_based_split(X, y)
        else:
            raise ValueError(f"Неизвестная стратегия: {self.strategy}")
    
    def _percentile_split(self, X, y):
        """Разбиение по процентилям признака."""
        
        feature_idx = self.params.get('feature_idx', 0)
        percentile = self.params.get('percentile', 75)
        
        feature_values = X[:, feature_idx]
        threshold = np.percentile(feature_values, percentile)
        
        train_mask = feature_values <= threshold
        test_mask = feature_values > threshold
        
        train_data = ModelData(features=X[train_mask], target=y[train_mask] if y is not None else None)
        test_data = ModelData(features=X[test_mask], target=y[test_mask] if y is not None else None)
        
        return DataSplit(
            train=train_data,
            test=test_data,
            split_info={
                'strategy': 'percentile',
                'feature_idx': feature_idx,
                'percentile': percentile,
                'threshold': threshold
            }
        )
    
    def _feature_based_split(self, X, y):
        """Разбиение на основе значения признака."""
        
        feature_idx = self.params.get('feature_idx', 0)
        condition = self.params.get('condition', 'positive')
        
        feature_values = X[:, feature_idx]
        
        if condition == 'positive':
            train_mask = feature_values >= 0
        elif condition == 'negative':
            train_mask = feature_values < 0
        else:
            raise ValueError(f"Неизвестное условие: {condition}")
        
        test_mask = ~train_mask
        
        train_data = ModelData(features=X[train_mask], target=y[train_mask] if y is not None else None)
        test_data = ModelData(features=X[test_mask], target=y[test_mask] if y is not None else None)
        
        return DataSplit(
            train=train_data,
            test=test_data,
            split_info={
                'strategy': 'feature_based',
                'feature_idx': feature_idx,
                'condition': condition
            }
        )

# Использование пользовательского сплиттера
custom_splitter = CustomSplitter(strategy='percentile', feature_idx=0, percentile=80)
percentile_split = custom_splitter.split(X, y)

print(f"Разбиение по 80-му процентилю:")
print(f"  Train: {percentile_split.train.n_samples} объектов")
print(f"  Test: {percentile_split.test.n_samples} объектов")
print(f"  Порог: {percentile_split.split_info['threshold']:.3f}")
```

## ⚠️ Частые ошибки и их решения

### 1. Утечка данных (Data Leakage)

```python
# ❌ НЕПРАВИЛЬНО - стандартизация до разбиения
from sklearn.preprocessing import StandardScaler

# Это приводит к утечке информации!
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)  # Используем ВСЕ данные для fit
split = create_data_split(X_scaled, y, test_size=0.2)

# ✅ ПРАВИЛЬНО - стандартизация после разбиения
split = create_data_split(X, y, test_size=0.2, random_state=42)

# Обучаем scaler только на training данных
scaler = StandardScaler()
train_scaled = scaler.fit_transform(split.train.features)
test_scaled = scaler.transform(split.test.features)  # Только transform!

print("Правильная стандартизация выполнена")
```

### 2. Неправильные пропорции при многоуровневом разбиении

```python
# ❌ НЕПРАВИЛЬНО - неправильный расчет пропорций
def wrong_triple_split(X, y):
    # Сначала отделяем 20% на тест
    X_temp, X_test, y_temp, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
    
    # Затем из оставшихся 80% берем 20% на валидацию
    # Но это будет 20% от 80% = 16% от общего объема!
    X_train, X_val, y_train, y_val = train_test_split(X_temp, y_temp, test_size=0.2, random_state=42)
    
    return X_train, X_val, X_test, y_train, y_val, y_test

# ✅ ПРАВИЛЬНО - правильный расчет пропорций
def correct_triple_split(X, y, test_size=0.2, val_size=0.2):
    # Сначала отделяем тест
    X_temp, X_test, y_temp, y_test = train_test_split(X, y, test_size=test_size, random_state=42)
    
    # Вычисляем правильную пропорцию для валидации
    # val_size от общего объема = val_size / (1 - test_size) от temp
    val_ratio = val_size / (1 - test_size)
    X_train, X_val, y_train, y_val = train_test_split(X_temp, y_temp, test_size=val_ratio, random_state=42)
    
    return X_train, X_val, X_test, y_train, y_val, y_test

# Проверка пропорций
X_train, X_val, X_test, y_train, y_val, y_test = correct_triple_split(X, y)

total_size = len(X)
print(f"Пропорции (правильные):")
print(f"  Train: {len(X_train)/total_size:.1%}")  # 60%
print(f"  Validation: {len(X_val)/total_size:.1%}")  # 20%
print(f"  Test: {len(X_test)/total_size:.1%}")  # 20%
```

### 3. Проблемы с воспроизводимостью

```python
# ❌ НЕПРАВИЛЬНО - разные random_state
split1 = create_data_split(X, y, test_size=0.2, random_state=42)
split2 = create_data_split(X, y, test_size=0.2, random_state=123)  # Другой seed!

# ✅ ПРАВИЛЬНО - единый random_state
RANDOM_STATE = 42

split1 = create_data_split(X, y, test_size=0.2, random_state=RANDOM_STATE)
split2 = create_data_split(X, y, test_size=0.2, random_state=RANDOM_STATE)

# Проверка воспроизводимости
are_equal = np.array_equal(split1.train.features, split2.train.features)
print(f"Разбиения идентичны: {are_equal}")
```

## 💡 Лучшие практики

### 1. Всегда сохраняйте метаданные

```python
def create_documented_split(X, y, **split_params):
    """Создание разбиения с подробными метаданными."""
    
    split = create_data_split(X, y, **split_params)
    
    # Добавляем дополнительную информацию
    split.split_info.update({
        'original_size': len(X),
        'n_features': X.shape[1],
        'split_timestamp': pd.Timestamp.now(),
        'split_params': split_params,
        'class_distribution': dict(zip(*np.unique(y, return_counts=True))) if y is not None else None
    })
    
    return split

# Использование
documented_split = create_documented_split(
    X, y, 
    test_size=0.2, 
    validation_size=0.1, 
    stratify=True, 
    random_state=42
)

print("Метаданные разбиения:")
for key, value in documented_split.split_info.items():
    print(f"  {key}: {value}")
```

### 2. Валидация разбиений

```python
def validate_split(split):
    """Валидация корректности разбиения."""
    
    errors = []
    warnings = []
    
    # Проверка размеров
    total_size = split.split_info.get('total_size', 0)
    if total_size == 0:
        errors.append("Не задан общий размер данных")
    
    # Проверка пересечений (если возможно)
    all_data = split.get_all_data()
    if len(all_data) > 1:
        # Можем проверить только при наличии информации об индексах
        pass
    
    # Проверка пропорций
    ratios = split.get_split_ratios()
    total_ratio = sum(ratios.values())
    if abs(total_ratio - 1.0) > 1e-6:
        errors.append(f"Сумма пропорций не равна 1.0: {total_ratio}")
    
    # Проверка наличия данных
    if split.train.n_samples == 0:
        errors.append("Обучающая выборка пуста")
    
    # Предупреждения
    if split.train.n_samples < 100:
        warnings.append("Маленькая обучающая выборка (< 100 объектов)")
    
    if split.has_test and split.test.n_samples < 50:
        warnings.append("Маленькая тестовая выборка (< 50 объектов)")
    
    # Вывод результатов
    if errors:
        print("❌ ОШИБКИ:")
        for error in errors:
            print(f"  - {error}")
    
    if warnings:
        print("⚠️ ПРЕДУПРЕЖДЕНИЯ:")
        for warning in warnings:
            print(f"  - {warning}")
    
    if not errors and not warnings:
        print("✅ Разбиение корректно")
    
    return len(errors) == 0

# Валидация разбиения
split = create_data_split(X, y, test_size=0.2, random_state=42)
is_valid = validate_split(split)
```

### 3. Шаблоны для экспериментов

```python
class ExperimentSplit:
    """Класс для управления разбиениями в экспериментах."""
    
    def __init__(self, name, random_state=42):
        self.name = name
        self.random_state = random_state
        self.splits = {}
    
    def create_standard_split(self, X, y):
        """Стандартное разбиение 60/20/20."""
        self.splits['standard'] = create_data_split(
            X, y, 
            test_size=0.2, 
            validation_size=0.2, 
            stratify=True,
            random_state=self.random_state
        )
    
    def create_kfold_splits(self, X, y, n_splits=5):
        """K-fold разбиения."""
        self.splits['kfold'] = create_kfold_data(
            X, y, 
            n_splits=n_splits, 
            shuffle=True,
            random_state=self.random_state
        )
    
    def create_holdout_split(self, X, y, test_size=0.3):
        """Простое holdout разбиение."""
        self.splits['holdout'] = create_data_split(
            X, y, 
            test_size=test_size,
            stratify=True,
            random_state=self.random_state
        )
    
    def get_split(self, split_type):
        """Получение разбиения по типу."""
        return self.splits.get(split_type)
    
    def summary(self):
        """Сводка по всем разбиениям."""
        print(f"Эксперимент: {self.name}")
        print(f"Random state: {self.random_state}")
        print("\nДоступные разбиения:")
        
        for split_type, split_data in self.splits.items():
            if isinstance(split_data, list):  # k-fold
                print(f"  {split_type}: {len(split_data)} фолдов")
            else:  # обычное разбиение
                ratios = split_data.get_split_ratios()
                ratio_str = "/".join([f"{r:.0%}" for r in ratios.values()])
                print(f"  {split_type}: {ratio_str}")

# Использование
experiment = ExperimentSplit("Binary Classification Experiment", random_state=42)
experiment.create_standard_split(X, y)
experiment.create_kfold_splits(X, y, n_splits=3)
experiment.create_holdout_split(X, y, test_size=0.25)

experiment.summary()

# Использование в эксперименте
standard_split = experiment.get_split('standard')
model = LogisticRegression(random_state=42)
model.fit(standard_split.train.features, standard_split.train.target)
score = model.score(standard_split.test.features, standard_split.test.target)
print(f"\nТочность на стандартном разбиении: {score:.3f}")
```

---

**Следующий шаг**: Изучите [создание разбиений](https://github.com/Dmatryus/DmDSLab/wiki/Data-Splitting) для углубленного понимания техник разбиения данных!