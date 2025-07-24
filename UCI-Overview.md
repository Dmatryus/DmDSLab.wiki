# 🗄️ UCI Dataset Manager - Обзор

UCI Dataset Manager — это мощный инструмент для работы с датасетами из UCI Machine Learning Repository. Он предоставляет удобный доступ к более чем 30 предварительно настроенным датасетам с богатыми метаданными и автоматической интеграцией с контейнерами DmDSLab.

## 🎯 Основные возможности

- **🗃️ Локальная база данных** с метаданными 30+ популярных UCI датасетов
- **🔍 Умная фильтрация** по типу задач, размеру, домену, балансу классов
- **⚡ Автоматическое кэширование** загруженных данных
- **🔄 Гибкие разбиения** данных (train/test, train/val/test, k-fold)
- **📊 Интеграция с ModelData и DataSplit**
- **🏷️ Богатые метаданные** для каждого датасета

## 🏗️ Архитектура

```mermaid
graph TD
    A[UCIDatasetManager] --> B[SQLite Database]
    A --> C[UCI ML Repository]
    A --> D[ModelData]
    A --> E[DataSplit]
    
    B --> F[Dataset Metadata]
    C --> G[Raw Data]
    D --> H[Structured Data]
    E --> I[Train/Val/Test Splits]
```

## 🚀 Быстрый старт

### Инициализация

```python
from dmdslab.datasets.uci_dataset_manager import UCIDatasetManager

# Создание менеджера (автоматически подключается к локальной БД)
manager = UCIDatasetManager()

# Получение статистики доступных датасетов
stats = manager.get_statistics()
print(f"Доступно датасетов: {stats['total_datasets']}")
```

### Первая загрузка

```python
# Загрузка популярного датасета Mushroom
data = manager.load_dataset(73)  # ID 73 = Mushroom

print(f"Датасет: {data.info.name}")
print(f"Размер: {data.shape}")
print(f"Задача: {data.info.metadata['task_type']}")
```

## 📊 Доступные датасеты

### По типам задач

```python
from dmdslab.datasets.uci_dataset_manager import TaskType

stats = manager.get_statistics()
print("Датасеты по типам задач:")
for task_type, count in stats['by_task_type'].items():
    print(f"  {task_type}: {count} датасетов")
```

**Поддерживаемые типы задач:**
- **Binary Classification** - бинарная классификация
- **Multiclass Classification** - многоклассовая классификация  
- **Regression** - регрессия
- **Clustering** - кластеризация

### По доменам

```python
from dmdslab.datasets.uci_dataset_manager import Domain

print("Датасеты по доменам:")
for domain, count in stats['by_domain'].items():
    print(f"  {domain}: {count} датасетов")
```

**Доступные домены:**
- 🏦 **Finance** - финансы (кредитный скоринг, банковский маркетинг)
- 🏥 **Medicine** - медицина (диагностика, предсказание осложнений)
- 🔒 **Cybersecurity** - кибербезопасность (спам, фишинг)
- ⚗️ **Physics** - физика (детекция частиц, астрономия)
- 🏭 **Manufacturing** - производство (контроль качества)
- ⚡ **Energy** - энергетика (стабильность сетей)
- 🧬 **Biology** - биология (классификация видов)

## 🔍 Поиск и фильтрация

### Базовая фильтрация

```python
# Поиск датасетов бинарной классификации среднего размера
binary_datasets = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    min_instances=1000,
    max_instances=10000
)

print(f"Найдено {len(binary_datasets)} датасетов:")
for dataset in binary_datasets:
    print(f"  - {dataset.name}: {dataset.n_instances} объектов")
```

### Фильтрация по домену

```python
# Финансовые датасеты
finance_datasets = manager.filter_datasets(
    domain=Domain.FINANCE,
    task_type=TaskType.BINARY_CLASSIFICATION
)

print("Финансовые датасеты:")
for ds in finance_datasets:
    imbalance = f"(imbalance: {ds.imbalance_ratio:.2f})" if ds.is_imbalanced else "(balanced)"
    print(f"  - {ds.name}: {ds.n_instances} объектов {imbalance}")
```

### Фильтрация по балансу классов

```python
# Сбалансированные датасеты
balanced_datasets = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    is_imbalanced=False  # Только сбалансированные
)

# Сильно несбалансированные датасеты
highly_imbalanced = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    is_imbalanced=True,
    max_imbalance_ratio=10.0  # Максимальное соотношение 10:1
)

print(f"Сбалансированных: {len(balanced_datasets)}")
print(f"Сильно несбалансированных: {len(highly_imbalanced)}")
```

### Комплексная фильтрация

```python
# Поиск идеальных датасетов для PU learning исследований
pu_suitable = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    min_instances=5000,     # Достаточно данных
    max_instances=50000,    # Не слишком большие
    is_imbalanced=True,     # Несбалансированные
    max_imbalance_ratio=15, # Не критично несбалансированные
    has_missing_values=False # Без пропусков
)

print(f"Подходящих для PU learning: {len(pu_suitable)} датасетов")
```

## 📥 Загрузка данных

### Простая загрузка

```python
# Загрузка как ModelData
data = manager.load_dataset(73)

print(f"Тип: {type(data)}")  # ModelData
print(f"Признаки: {data.feature_names[:3]}...")
print(f"Метаданные: {data.info.metadata['domain']}")
```

### Загрузка с разбиением

```python
# Автоматическое создание train/test разбиения
split = manager.load_dataset_split(
    dataset_id=73,
    test_size=0.2,
    random_state=42
)

print(f"Train: {split.train.n_samples}")
print(f"Test: {split.test.n_samples}")
print(f"Стратификация: {split.split_info.get('stratified', 'auto')}")
```

### Полное разбиение

```python
# Train/validation/test разбиение
full_split = manager.load_dataset_split(
    dataset_id=2,  # Adult dataset
    test_size=0.2,
    validation_size=0.2,
    random_state=42
)

print("Полное разбиение Adult dataset:")
for name, data in full_split.get_all_data():
    print(f"  {name}: {data.n_samples} объектов")
```

### K-fold кросс-валидация

```python
# Создание k-fold разбиений
kfold_splits = manager.load_dataset_kfold(
    dataset_id=94,  # Spambase
    n_splits=5,
    shuffle=True,
    random_state=42
)

print(f"Создано {len(kfold_splits)} фолдов")
print(f"Каждый фолд: train={kfold_splits[0].train.n_samples}, val={kfold_splits[0].validation.n_samples}")
```

## 📋 Информация о датасетах

### Детальная информация

```python
# Получение информации о конкретном датасете
info = manager.get_dataset_info(73)  # Mushroom

print(f"Название: {info.name}")
print(f"Описание: {info.description}")
print(f"URL: {info.url}")
print(f"Размер: {info.n_instances} x {info.n_features}")
print(f"Задача: {info.task_type.value}")
print(f"Домен: {info.domain.value}")

if info.class_balance:
    print("Распределение классов:")
    for class_name, ratio in info.class_balance.items():
        print(f"  {class_name}: {ratio:.1%}")
```

### Просмотр всех доступных датасетов

```python
from dmdslab.datasets.uci_dataset_manager import print_dataset_summary

# Получить все датасеты и вывести красивую сводку
all_datasets = manager.filter_datasets()  # Без фильтров = все датасеты
print_dataset_summary(all_datasets)
```

**Пример вывода:**
```
Found 32 datasets:
--------------------------------------------------------------------------------
Name                           Instances   Features Domain               Imbalanced
--------------------------------------------------------------------------------
Mushroom                            8,124         22 biology             No        
Adult                              48,842         14 social              Yes       
Spambase                            4,601         57 cybersecurity       No        
German Credit (Statlog)             1,000         20 finance             Yes       
...
```

## 🎯 Популярные датасеты

### Для бинарной классификации

```python
# Самые популярные датасеты бинарной классификации
popular_binary = [
    (73, "Mushroom - классика ML"),
    (2, "Adult - предсказание доходов"),
    (94, "Spambase - детекция спама"),
    (144, "German Credit - кредитный риск"),
    (350, "Credit Card Default - дефолты по картам")
]

for dataset_id, description in popular_binary:
    info = manager.get_dataset_info(dataset_id)
    if info:
        print(f"ID {dataset_id}: {description}")
        print(f"  Размер: {info.n_instances:,} x {info.n_features}")
        print(f"  Домен: {info.domain.value}")
        print()
```

### Для несбалансированной классификации

```python
# Датасеты с разными уровнями дисбаланса
imbalanced_examples = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    is_imbalanced=True
)

# Сортируем по уровню дисбаланса
sorted_by_imbalance = sorted(
    [ds for ds in imbalanced_examples if ds.imbalance_ratio],
    key=lambda x: x.imbalance_ratio,
    reverse=True
)

print("Датасеты по уровню дисбаланса:")
for ds in sorted_by_imbalance[:5]:  # Топ-5 самых несбалансированных
    print(f"  {ds.name}: {ds.imbalance_ratio:.1f}:1 ({ds.n_instances:,} объектов)")
```

## 🔧 Продвинутые возможности

### Кастомная база данных

```python
from pathlib import Path

# Использование собственной базы данных
custom_manager = UCIDatasetManager(db_path="my_custom_datasets.db")

# Добавление собственного датасета
from dmdslab.datasets.uci_dataset_manager import DatasetInfo, TaskType, Domain

custom_dataset = DatasetInfo(
    id=99999,
    name="My Research Dataset",
    url="https://my-university.edu/dataset",
    n_instances=5000,
    n_features=20,
    task_type=TaskType.BINARY_CLASSIFICATION,
    domain=Domain.MEDICINE,
    description="Custom medical dataset for our research"
)

custom_manager.add_dataset(custom_dataset)
print("Кастомный датасет добавлен!")
```

### Работа с метаданными

```python
# Анализ метаданных всех датасетов
stats = manager.get_statistics()

print("📊 Общая статистика:")
print(f"  Всего датасетов: {stats['total_datasets']}")
print(f"  Средний размер: {stats['avg_instances']:,} объектов")
print(f"  Средний признаков: {stats['avg_features']}")
print(f"  Несбалансированных: {stats['imbalanced_datasets']}")

# Детальная статистика по доменам
print("\n🏷️ По доменам:")
domain_stats = sorted(stats['by_domain'].items(), key=lambda x: x[1], reverse=True)
for domain, count in domain_stats:
    print(f"  {domain}: {count}")
```

### Автоматическая стратификация

```python
# Автоматическое определение стратификации
classification_data = manager.load_dataset_split(
    dataset_id=2,  # Adult dataset  
    test_size=0.3,
    random_state=42
    # stratify автоматически устанавливается в True для классификации
)

print(f"Автостратификация: {classification_data.split_info.get('stratified')}")

# Для регрессии стратификация отключается автоматически
regression_datasets = manager.filter_datasets(task_type=TaskType.REGRESSION)
if regression_datasets:
    reg_data = manager.load_dataset_split(
        dataset_id=regression_datasets[0].id,
        test_size=0.3,
        random_state=42
    )
    print(f"Регрессия - стратификация: {reg_data.split_info.get('stratified', False)}")
```

## 📈 Интеграция с ML пайплайнами

### Быстрый эксперимент

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report
import numpy as np

def quick_experiment(dataset_id, model=None):
    """Быстрый эксперимент с любым UCI датасетом."""
    
    # Загрузка с разбиением
    split = manager.load_dataset_split(
        dataset_id=dataset_id,
        test_size=0.2,
        validation_size=0.1,
        random_state=42
    )
    
    # Модель по умолчанию
    if model is None:
        model = RandomForestClassifier(n_estimators=100, random_state=42)
    
    # Обучение
    model.fit(split.train.features, split.train.target)
    
    # Валидация
    val_score = model.score(split.validation.features, split.validation.target)
    
    # Тестирование
    test_predictions = model.predict(split.test.features)
    
    print(f"📊 Датасет: {split.split_info['dataset_name']}")
    print(f"🎯 Точность на валидации: {val_score:.3f}")
    print(f"📋 Размеры: train={split.train.n_samples}, val={split.validation.n_samples}, test={split.test.n_samples}")
    
    return model, split, test_predictions

# Тестируем на нескольких датасетах
for dataset_id in [73, 94, 144]:  # Mushroom, Spambase, German Credit
    print("=" * 60)
    model, split, predictions = quick_experiment(dataset_id)
```

### Сравнение датасетов

```python
def compare_datasets(dataset_ids, model_class=RandomForestClassifier):
    """Сравнение нескольких датасетов на одной модели."""
    
    results = []
    
    for dataset_id in dataset_ids:
        try:
            # Загрузка
            split = manager.load_dataset_split(dataset_id, test_size=0.2, random_state=42)
            
            # Обучение
            model = model_class(random_state=42, n_estimators=50)
            model.fit(split.train.features, split.train.target)
            
            # Оценка
            score = model.score(split.test.features, split.test.target)
            
            results.append({
                'dataset_id': dataset_id,
                'name': split.split_info['dataset_name'],
                'n_samples': split.train.n_samples + split.test.n_samples,
                'n_features': split.train.n_features,
                'accuracy': score
            })
            
        except Exception as e:
            print(f"Ошибка с датасетом {dataset_id}: {e}")
    
    # Вывод результатов
    print(f"\n📊 Сравнение {len(results)} датасетов:")
    print("-" * 80)
    print(f"{'Name':<25} {'Size':<12} {'Features':<10} {'Accuracy':<10}")
    print("-" * 80)
    
    for result in sorted(results, key=lambda x: x['accuracy'], reverse=True):
        print(f"{result['name']:<25} {result['n_samples']:<12,} {result['n_features']:<10} {result['accuracy']:<10.3f}")

# Сравниваем финансовые датасеты
finance_ids = [ds.id for ds in manager.filter_datasets(domain=Domain.FINANCE)[:5]]
compare_datasets(finance_ids)
```

### Пакетная обработка

```python
def batch_process_domain(domain, operation_func):
    """Пакетная обработка всех датасетов домена."""
    
    datasets = manager.filter_datasets(
        domain=domain,
        task_type=TaskType.BINARY_CLASSIFICATION
    )
    
    print(f"🏗️ Обработка {len(datasets)} датасетов домена {domain.value}")
    
    results = {}
    for dataset in datasets:
        try:
            data = manager.load_dataset(dataset.id)
            result = operation_func(data)
            results[dataset.name] = result
            print(f"  ✅ {dataset.name}: обработан")
        except Exception as e:
            print(f"  ❌ {dataset.name}: ошибка - {e}")
    
    return results

# Пример: анализ корреляций признаков
def analyze_correlations(data):
    """Анализ корреляций между признаками."""
    import pandas as pd
    
    df = pd.DataFrame(data.features, columns=data.feature_names)
    corr_matrix = df.corr()
    
    # Находим сильные корреляции
    strong_corr = []
    for i in range(len(corr_matrix.columns)):
        for j in range(i+1, len(corr_matrix.columns)):
            corr_val = abs(corr_matrix.iloc[i, j])
            if corr_val > 0.8:  # Сильная корреляция
                strong_corr.append((
                    corr_matrix.columns[i], 
                    corr_matrix.columns[j], 
                    corr_val
                ))
    
    return {
        'strong_correlations': len(strong_corr),
        'max_correlation': corr_matrix.abs().max().max(),
        'correlations': strong_corr[:5]  # Топ-5
    }

# Анализ всех финансовых датасетов
finance_analysis = batch_process_domain(Domain.FINANCE, analyze_correlations)

print("\n📈 Результаты анализа корреляций:")
for dataset_name, analysis in finance_analysis.items():
    print(f"  {dataset_name}: {analysis['strong_correlations']} сильных корреляций")
```

## 🛠️ Управление базой данных

### Инициализация базы данных

```python
# Если база данных пуста или повреждена
from dmdslab.datasets.uci_dataset_manager import UCIDatasetManager

# Создание менеджера
manager = UCIDatasetManager()

# Проверка состояния
stats = manager.get_statistics()
if stats['total_datasets'] == 0:
    print("❌ База данных пуста!")
    print("🔧 Запустите: python scripts/initialize_uci_database.py")
else:
    print(f"✅ База данных содержит {stats['total_datasets']} датасетов")
```

### Обновление базы данных

```python
# Добавление нового датасета
new_dataset = DatasetInfo(
    id=1001,
    name="My Custom Dataset",
    url="https://example.com/dataset",
    n_instances=1000,
    n_features=10,
    task_type=TaskType.BINARY_CLASSIFICATION,
    domain=Domain.ARTIFICIAL,
    description="Custom dataset for testing"
)

manager.add_dataset(new_dataset)
print("Датасет добавлен в базу!")

# Удаление датасета
success = manager.delete_dataset(1001)
print(f"Датасет удален: {success}")
```

### Резервное копирование

```python
import shutil
from pathlib import Path

# Создание резервной копии
db_path = manager.db_path
backup_path = Path("backup_uci_datasets.db")

shutil.copy2(db_path, backup_path)
print(f"Резервная копия создана: {backup_path}")

# Восстановление из копии
# manager = UCIDatasetManager(db_path=backup_path)
```

## ⚠️ Обработка ошибок

### Типичные ошибки и решения

```python
# 1. Датасет не найден
try:
    data = manager.load_dataset(99999)  # Несуществующий ID
except ValueError as e:
    print(f"Ошибка: {e}")
    # Решение: проверить доступные ID
    available = manager.filter_datasets()
    print(f"Доступные ID: {[ds.id for ds in available]}")

# 2. Проблемы с сетью
try:
    data = manager.load_dataset(73)
except Exception as e:
    print(f"Сетевая ошибка: {e}")
    # Решение: проверить интернет-соединение или повторить позже

# 3. Проблемы с базой данных
try:
    stats = manager.get_statistics()
except Exception as e:
    print(f"Ошибка БД: {e}")
    # Решение: переинициализировать базу данных
```

### Диагностика проблем

```python
def diagnose_manager():
    """Диагностика состояния UCI Manager."""
    
    print("🔍 Диагностика UCI Dataset Manager:")
    
    try:
        # Проверка базы данных
        stats = manager.get_statistics()
        print(f"  ✅ База данных: {stats['total_datasets']} датасетов")
    except Exception as e:
        print(f"  ❌ База данных: {e}")
    
    try:
        # Проверка сетевого соединения (попытка загрузки)
        test_data = manager.load_dataset(73)  # Mushroom - надежный тест
        print(f"  ✅ Сетевое соединение: загружен {test_data.info.name}")
    except Exception as e:
        print(f"  ❌ Сетевое соединение: {e}")
    
    try:
        # Проверка создания разбиений
        test_split = manager.load_dataset_split(73, test_size=0.1)
        print(f"  ✅ Разбиения данных: train={test_split.train.n_samples}")
    except Exception as e:
        print(f"  ❌ Разбиения данных: {e}")

diagnose_manager()
```

## 💡 Лучшие практики

### 1. Выбор подходящих датасетов

```python
def find_suitable_datasets(min_size=1000, max_size=50000, domain=None):
    """Поиск подходящих датасетов для исследования."""
    
    criteria = {
        'task_type': TaskType.BINARY_CLASSIFICATION,
        'min_instances': min_size,
        'max_instances': max_size,
        'has_missing_values': False  # Избегаем пропусков для простоты
    }
    
    if domain:
        criteria['domain'] = domain
    
    datasets = manager.filter_datasets(**criteria)
    
    # Сортируем по популярности (условно - по ID, меньше = популярнее)
    return sorted(datasets, key=lambda x: x.id)

# Поиск хороших датасетов для экспериментов
good_datasets = find_suitable_datasets(domain=Domain.FINANCE)
print(f"Рекомендуемые финансовые датасеты: {len(good_datasets)}")
```

### 2. Кэширование результатов

```python
import pickle
from pathlib import Path

def cached_dataset_load(dataset_id, cache_dir="cache"):
    """Загрузка с кэшированием на диск."""
    
    cache_path = Path(cache_dir)
    cache_path.mkdir(exist_ok=True)
    
    cache_file = cache_path / f"dataset_{dataset_id}.pkl"
    
    if cache_file.exists():
        print(f"📦 Загрузка из кэша: {dataset_id}")
        with open(cache_file, 'rb') as f:
            return pickle.load(f)
    else:
        print(f"🌐 Загрузка из UCI: {dataset_id}")
        data = manager.load_dataset(dataset_id)
        
        # Сохраняем в кэш
        with open(cache_file, 'wb') as f:
            pickle.dump(data, f)
        
        return data

# Использование
cached_data = cached_dataset_load(73)
```

### 3. Воспроизводимость экспериментов

```python
def reproducible_experiment(dataset_id, random_state=42):
    """Воспроизводимый эксперимент."""
    
    # Всегда используем фиксированный random_state
    split = manager.load_dataset_split(
        dataset_id=dataset_id,
        test_size=0.2,
        validation_size=0.1,
        random_state=random_state
    )
    
    # Сохраняем параметры эксперимента
    experiment_info = {
        'dataset_id': dataset_id,
        'dataset_name': split.split_info['dataset_name'],
        'random_state': random_state,
        'split_sizes': split.get_split_ratios(),
        'n_features': split.train.n_features
    }
    
    return split, experiment_info

# Воспроизводимый эксперимент
split, info = reproducible_experiment(73, random_state=42)
print(f"Эксперимент: {info}")
```

---

**Далее**: Изучите [фильтрацию датасетов](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Filtering) для более продвинутого поиска или [загрузку данных](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Loading) для детального понимания процесса загрузки!