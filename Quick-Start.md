# 🚀 Быстрый старт

Эта страница поможет вам быстро освоить основы работы с DmDSLab и создать ваш первый проект.

## 📋 Предварительные требования

Убедитесь, что у вас установлен DmDSLab:

```bash
pip install DmDSLab[uci]  # Установка с UCI поддержкой
```

## 🎯 Основные концепции

DmDSLab построен вокруг трех ключевых концепций:

1. **ModelData** - контейнер для хранения данных
2. **DataSplit** - организация разбиений данных
3. **UCIDatasetManager** - работа с готовыми датасетами

## 📊 Первый пример: Работа с синтетическими данными

```python
import numpy as np
from dmdslab.datasets import ModelData, create_data_split

# Создаем синтетические данные
np.random.seed(42)
X = np.random.randn(1000, 10)  # 1000 объектов, 10 признаков
y = (X[:, 0] + X[:, 1] > 0).astype(int)  # Простая логика для целевой переменной

# Создаем контейнер данных
data = ModelData(features=X, target=y)

print(f"📊 Размер датасета: {data.shape}")
print(f"🎯 Есть целевая переменная: {data.has_target}")
print(f"📝 Имена признаков: {data.feature_names[:3]}...")  # Первые 3
```

**Вывод:**
```
📊 Размер датасета: (1000, 10)
🎯 Есть целевая переменная: True
📝 Имена признаков: ['feature_0', 'feature_1', 'feature_2']...
```

## 🔄 Разбиение данных

### Простое train/test разбиение

```python
# Создаем train/test разбиение
split = create_data_split(
    features=X, 
    y=y, 
    test_size=0.2,  # 20% для тестирования
    random_state=42
)

print(f"🏋️ Размер обучающей выборки: {split.train.n_samples}")
print(f"🧪 Размер тестовой выборки: {split.test.n_samples}")
print(f"📊 Пропорции: {split.get_split_ratios()}")
```

### Train/Validation/Test разбиение

```python
# Полное разбиение с валидацией
full_split = create_data_split(
    features=X,
    y=y,
    test_size=0.2,      # 20% тест
    validation_size=0.2, # 20% валидация
    stratify=True,       # Сохраняем пропорции классов
    random_state=42
)

print("📊 Размеры выборок:")
for name, data in full_split.get_all_data():
    print(f"  {name}: {data.n_samples} объектов")
```

## 🗄️ Работа с UCI датасетами

### Инициализация менеджера

```python
from dmdslab.datasets.uci_dataset_manager import UCIDatasetManager, TaskType, Domain

# Создаем менеджер датасетов
manager = UCIDatasetManager()

# Получаем статистику доступных датасетов
stats = manager.get_statistics()
print(f"🗄️ Доступно датасетов: {stats['total_datasets']}")
print(f"📋 По типам задач: {stats['by_task_type']}")
```

### Поиск подходящих датасетов

```python
# Ищем датасеты для бинарной классификации
binary_datasets = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    min_instances=1000,  # Минимум 1000 объектов
    max_instances=10000, # Максимум 10000 объектов
    domain=Domain.FINANCE  # Финансовая область
)

print(f"🔍 Найдено {len(binary_datasets)} датасетов:")
for dataset in binary_datasets[:3]:  # Показываем первые 3
    print(f"  - {dataset.name}: {dataset.n_instances} объектов, {dataset.n_features} признаков")
```

### Загрузка и использование датасета

```python
# Загружаем популярный датасет Mushroom
mushroom_data = manager.load_dataset(73)  # ID 73 = Mushroom dataset

print(f"🍄 Датасет: {mushroom_data.info.name}")
print(f"📊 Размер: {mushroom_data.shape}")
print(f"🎯 Задача: {mushroom_data.info.metadata['task_type']}")

# Создаем разбиение автоматически
mushroom_split = manager.load_dataset_split(
    dataset_id=73,
    test_size=0.2,
    random_state=42
    # stratify автоматически включается для классификации
)

print(f"🏋️ Train: {mushroom_split.train.n_samples}")
print(f"🧪 Test: {mushroom_split.test.n_samples}")
```

## 🔬 Интеграция с scikit-learn

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report

# Используем наше разбиение с scikit-learn
X_train, y_train = mushroom_split.train.features, mushroom_split.train.target
X_test, y_test = mushroom_split.test.features, mushroom_split.test.target

# Обучаем модель
model = LogisticRegression(random_state=42, max_iter=1000)
model.fit(X_train, y_train)

# Делаем предсказания
y_pred = model.predict(X_test)

# Оцениваем качество
accuracy = accuracy_score(y_test, y_pred)
print(f"🎯 Точность модели: {accuracy:.3f}")
```

## 🔄 Кросс-валидация

```python
from sklearn.model_selection import cross_val_score

# Создаем k-fold разбиения
kfold_splits = manager.load_dataset_kfold(
    dataset_id=73,
    n_splits=5,
    random_state=42
)

print(f"📊 Создано {len(kfold_splits)} фолдов для кросс-валидации")

# Используем первый фолд для примера
first_fold = kfold_splits[0]
print(f"  Фолд 0: Train={first_fold.train.n_samples}, Val={first_fold.validation.n_samples}")

# Можно использовать с scikit-learn cross_val_score
# Или вручную проходить по фолдам:
scores = []
for i, fold in enumerate(kfold_splits):
    # Обучаем на train, тестируем на validation
    model = LogisticRegression(random_state=42, max_iter=1000)
    model.fit(fold.train.features, fold.train.target)
    score = model.score(fold.validation.features, fold.validation.target)
    scores.append(score)
    print(f"  Фолд {i}: {score:.3f}")

print(f"🎯 Средняя точность: {np.mean(scores):.3f} ± {np.std(scores):.3f}")
```

## 📈 Работа с pandas

```python
import pandas as pd

# Создаем данные в pandas
df = pd.DataFrame({
    'age': np.random.randint(18, 80, 1000),
    'income': np.random.normal(50000, 15000, 1000),
    'score': np.random.normal(0.5, 0.2, 1000)
})
target = (df['income'] > df['income'].median()).astype(int)

# ModelData автоматически преобразует pandas в numpy
pandas_data = ModelData(features=df, target=target)

print(f"📊 Имена признаков: {pandas_data.feature_names}")
print(f"🔢 Тип данных features: {type(pandas_data.features)}")

# Можно преобразовать обратно в pandas
features_df, target_series = pandas_data.to_pandas()
print(f"🐼 Обратно в pandas: {type(features_df)}")
```

## 🎲 Выборка данных

```python
# Случайная выборка объектов
sample_data = pandas_data.sample(n=100, random_state=42)
print(f"🎲 Выборка: {sample_data.n_samples} из {pandas_data.n_samples}")

# Выборка по доле
fraction_sample = pandas_data.sample(frac=0.1, random_state=42)
print(f"📊 10% выборка: {fraction_sample.n_samples} объектов")

# Копирование данных
data_copy = pandas_data.copy()
print(f"📋 Копия создана: независимые объекты = {data_copy is not pandas_data}")
```

## 🎯 Полный рабочий пример

Давайте объединим все в полноценный пример анализа данных:

```python
import numpy as np
from dmdslab.datasets.uci_dataset_manager import UCIDatasetManager, TaskType
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

# 1. Инициализация
manager = UCIDatasetManager()

# 2. Поиск подходящего датасета
datasets = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    min_instances=5000,
    is_imbalanced=False  # Сбалансированные датасеты
)

if not datasets:
    print("❌ Подходящие датасеты не найдены")
else:
    # 3. Загрузка данных
    dataset = datasets[0]  # Берем первый подходящий
    print(f"🔬 Используем датасет: {dataset.name}")
    
    # 4. Создание разбиения
    split = manager.load_dataset_split(
        dataset.id,
        test_size=0.2,
        validation_size=0.1,
        random_state=42
    )
    
    # 5. Обучение модели
    model = RandomForestClassifier(n_estimators=100, random_state=42)
    model.fit(split.train.features, split.train.target)
    
    # 6. Валидация
    val_score = model.score(split.validation.features, split.validation.target)
    print(f"🎯 Точность на валидации: {val_score:.3f}")
    
    # 7. Финальное тестирование
    test_predictions = model.predict(split.test.features)
    print("📊 Отчет по тестовой выборке:")
    print(classification_report(split.test.target, test_predictions))
    
    print(f"✅ Эксперимент завершен с датасетом {dataset.name}")
```

## 🎉 Что дальше?

Теперь вы знаете основы работы с DmDSLab! Вот что можно изучить дальше:

### 📚 Углубленное изучение
- **[[ModelData](https://github.com/Dmatryus/DmDSLab/wiki/ModelData)](https://github.com/Dmatryus/DmDSLab/wiki/ModelData)** - подробности работы с контейнерами данных
- **[[UCI Dataset Manager](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Overview)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Overview)** - полные возможности работы с датасетами
- **[[Data Splitting](https://github.com/Dmatryus/DmDSLab/wiki/Data-Splitting)](https://github.com/Dmatryus/DmDSLab/wiki/Data-Splitting)** - расширенные возможности разбиения

### 🔬 Примеры применения
- **[[Базовые примеры](https://github.com/Dmatryus/DmDSLab/wiki/Basic-Examples)](https://github.com/Dmatryus/DmDSLab/wiki/Basic-Examples)** - больше практических примеров
- **[[Кросс-валидация](https://github.com/Dmatryus/DmDSLab/wiki/Cross-Validation-Examples)](https://github.com/Dmatryus/DmDSLab/wiki/Cross-Validation-Examples)** - продвинутые техники валидации
- **[[Интеграция с scikit-learn](https://github.com/Dmatryus/DmDSLab/wiki/Scikit-Learn-Integration)](https://github.com/Dmatryus/DmDSLab/wiki/Scikit-Learn-Integration)** - глубокая интеграция

### 🛠️ Разработка
- **[[API Reference](https://github.com/Dmatryus/DmDSLab/wiki/API-Reference)](https://github.com/Dmatryus/DmDSLab/wiki/API-Reference)** - полная документация API
- **[[Development Guide](https://github.com/Dmatryus/DmDSLab/wiki/Development-Guide)](https://github.com/Dmatryus/DmDSLab/wiki/Development-Guide)** - если хотите внести вклад

## 💡 Полезные советы

1. **Используйте random_state** для воспроизводимости результатов
2. **Сохраняйте метаданные** экспериментов через DataInfo
3. **Комбинируйте** различные способы разбиения для более надежной валидации
4. **Кэшируйте** загруженные UCI датасеты для экономии времени

---

**Готовы к более сложным задачам?** Переходите к изучению [Архитектуры библиотеки](https://github.com/Dmatryus/DmDSLab/wiki/Architecture)!