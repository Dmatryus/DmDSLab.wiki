# Техническое руководство по модулю UCI Dataset Loader

## Оглавление
1. [Введение](#введение)
2. [Архитектура модуля](#архитектура-модуля)
3. [Основные компоненты](#основные-компоненты)
4. [Как работает модуль](#как-работает-модуль)
5. [Практическое использование](#практическое-использование)
6. [Система кеширования](#система-кеширования)
7. [Обработка метаданных](#обработка-метаданных)
8. [Обработка ошибок](#обработка-ошибок)
9. [Расширение функциональности](#расширение-функциональности)
10. [Примеры использования](#примеры-использования)

## Введение

### Что делает модуль?

Модуль UCI Dataset Loader предоставляет удобный интерфейс для загрузки датасетов из репозитория UCI Machine Learning Repository. Основные возможности:

- **Автоматическая загрузка датасетов** по их ID
- **Интеллектуальное кеширование** для ускорения повторных загрузок
- **Автоматическое определение типов признаков** (числовые/категориальные)
- **Определение типа задачи** (классификация/регрессия/кластеризация)
- **Интеграция с ModelData** - стандартным контейнером данных DmDSLab
- **Обработка метаданных** и статистики датасетов
- **Progress bars** для отслеживания процесса загрузки
- **Гибкая система логирования** и обработки ошибок

### Основные преимущества

1. **Простота использования** - загрузка датасета одной командой
2. **Производительность** - кеширование избавляет от повторных загрузок
3. **Надежность** - обработка сетевых ошибок и валидация данных
4. **Информативность** - подробные метаданные и статистика
5. **Расширяемость** - легко добавлять новую функциональность

## Архитектура модуля

### Общая структура

```mermaid
graph TB
    subgraph "Публичный API"
        A[UCIDatasetManager]
        B[load_dataset]
        C[load_datasets]
        D[load_by_name]
    end
    
    subgraph "Внутренние компоненты"
        E[CacheManager]
        F[MetadataExtractor]
        G[DatasetInfo]
        H[Exceptions]
        I[Utils]
        J[Types]
    end
    
    subgraph "Внешние зависимости"
        K[ucimlrepo]
        L[ModelData]
        M[numpy/pandas]
    end
    
    A --> E
    A --> F
    A --> K
    A --> L
    B --> A
    C --> A
    D --> A
    F --> G
    A --> H
    A --> I
    E --> J
    F --> J
    K --> M
    L --> M
```

### Файловая структура

```
dmdslab/datasets/uci/
├── __init__.py          # Публичный API модуля
├── uci_manager.py       # Основной класс UCIDatasetManager
├── uci_cache.py         # Система кеширования CacheManager
├── uci_metadata.py      # Обработка метаданных
├── uci_types.py         # Определения типов и перечислений
├── uci_exceptions.py    # Специализированные исключения
└── uci_utils.py         # Вспомогательные функции
```

## Основные компоненты

### 1. UCIDatasetManager

Главный класс для управления загрузкой датасетов:

```mermaid
classDiagram
    class UCIDatasetManager {
        -cache_dir: Path
        -metadata_extractor: MetadataExtractor
        -logger: Logger
        -show_progress: bool
        -use_cache: bool
        
        +__init__(cache_dir, raise_on_missing, log_level, show_progress, use_cache)
        +load_dataset(dataset_id, force_reload): ModelData
        +load_datasets(dataset_ids, force_reload, stop_on_error): List[ModelData]
        +clear_cache(dataset_id): bool
        +get_cache_info(): Dict
        
        -_fetch_from_uci(dataset_id): Any
        -_analyze_structure(raw_data): Tuple
        -_create_model_data(features, target, feature_names, metadata): ModelData
        -_save_to_cache(dataset_id, data, metadata): bool
        -_load_from_cache(dataset_id): ModelData
    }
```

### 2. CacheManager

Управляет кешированием датасетов:

```mermaid
classDiagram
    class CacheManager {
        -cache_dir: Path
        -index: Dict
        -index_path: Path
        -protocol_version: int
        -max_cache_size: int
        
        +__init__(cache_dir, protocol_version, max_cache_size, logger)
        +exists(dataset_id): bool
        +save_dataset(dataset_id, data, metadata): None
        +load_dataset(dataset_id): Tuple[Any, Dict]
        +invalidate(dataset_id): None
        +clear_all(): None
        +get_cached_datasets(): List[DatasetID]
        +get_cache_info(dataset_id): Dict
        +validate_cache(): Dict
        +repair_cache(remove_corrupted): int
        +export_cache(export_path): None
        +import_cache(import_path, merge): int
        
        -_check_cache_size(): None
        -_calculate_file_hash(file_path): str
    }
```

### 3. MetadataExtractor

Извлекает и анализирует метаданные:

```mermaid
classDiagram
    class MetadataExtractor {
        -categorical_threshold: float
        -max_unique_for_categorical: int
        
        +extract_from_uci(raw_data): MetadataDict
        +infer_feature_types(features): List[str]
        +detect_categorical(features, feature_names): List[int]
        +calculate_statistics(features, target): Dict
        +determine_task_type(features, target, metadata): TaskType
        
        -_is_categorical_column(series): bool
        -_is_categorical_array(array): bool
    }
```

### 4. DatasetInfo

Хранит информацию о датасете:

```mermaid
classDiagram
    class DatasetInfo {
        +dataset_id: DatasetID
        +name: str
        +description: str
        +task_type: TaskType
        +domain: Domain
        +n_instances: int
        +n_features: int
        +feature_types: List[str]
        +has_missing_values: bool
        +additional_info: Dict
        +cached_at: datetime
        +cache_version: str
        
        +from_uci_data(dataset_id, uci_data, features, target): DatasetInfo
        +to_dict(): Dict
        +from_dict(data): DatasetInfo
    }
```

## Как работает модуль

### Процесс загрузки датасета

```mermaid
sequenceDiagram
    participant User
    participant Manager as UCIDatasetManager
    participant Cache as CacheManager
    participant UCI as ucimlrepo
    participant Meta as MetadataExtractor
    participant Model as ModelData
    
    User->>Manager: load_dataset(dataset_id)
    
    alt Кеш включен
        Manager->>Cache: _check_cache(dataset_id)
        alt Датасет в кеше
            Cache-->>Manager: CacheStatus.HIT
            Manager->>Cache: _load_from_cache(dataset_id)
            Cache-->>Manager: cached_data
            Manager->>Model: _create_model_data()
            Model-->>User: ModelData
        else Датасет не в кеше
            Cache-->>Manager: CacheStatus.MISS
            Manager->>UCI: _fetch_from_uci(dataset_id)
            UCI-->>Manager: raw_data
            Manager->>Manager: _analyze_structure(raw_data)
            Manager->>Meta: extract_from_uci(raw_data)
            Meta-->>Manager: metadata
            Manager->>Meta: detect_categorical(features)
            Meta-->>Manager: categorical_indices
            Manager->>Cache: _save_to_cache(dataset_id, data, metadata)
            Manager->>Model: _create_model_data()
            Model-->>User: ModelData
        end
    else Кеш отключен
        Manager->>UCI: _fetch_from_uci(dataset_id)
        UCI-->>Manager: raw_data
        Manager->>Manager: _analyze_structure(raw_data)
        Manager->>Meta: extract_from_uci(raw_data)
        Meta-->>Manager: metadata
        Manager->>Model: _create_model_data()
        Model-->>User: ModelData
    end
```

### Алгоритм определения типа задачи

```mermaid
flowchart TD
    A[Начало] --> B{Есть целевая переменная?}
    B -->|Нет| C[TaskType.CLUSTERING]
    B -->|Да| D{Количество уникальных значений}
    D -->|<= 20| E[TaskType.CLASSIFICATION]
    D -->|> 20| F{Тип данных}
    F -->|Объектный| E
    F -->|Числовой| G{Все значения целые?}
    G -->|Да и <= 50 уникальных| E
    G -->|Нет| H[TaskType.REGRESSION]
    C --> I[Конец]
    E --> I
    H --> I
```

### Алгоритм определения категориальных признаков

```mermaid
flowchart TD
    A[Начало] --> B[Для каждого признака]
    B --> C{Тип данных}
    C -->|Объектный/Строковый| D[Категориальный]
    C -->|Булевый| D
    C -->|Числовой| E{Количество уникальных значений}
    E -->|<= max_unique_for_categorical| D
    E -->|> max_unique_for_categorical| F{Соотношение уникальных/всего}
    F -->|<= categorical_threshold| G{Все значения целые?}
    F -->|> categorical_threshold| H[Числовой]
    G -->|Да| D
    G -->|Нет| H
    D --> I[Добавить в список категориальных]
    H --> I
    I --> J{Есть еще признаки?}
    J -->|Да| B
    J -->|Нет| K[Конец]
```

## Практическое использование

### Быстрый старт

```python
# Импорт модуля
from dmdslab.datasets.uci import UCIDatasetManager, load_dataset, load_by_name

# Способ 1: Использование менеджера
manager = UCIDatasetManager()
iris = manager.load_dataset(53)  # Загрузка по ID

# Способ 2: Быстрая функция
wine = load_dataset(19)  # Загрузка без создания менеджера

# Способ 3: Загрузка по имени
breast_cancer = load_by_name('breast_cancer')  # Популярные датасеты
```

### Настройка параметров

```python
# Полная настройка менеджера
manager = UCIDatasetManager(
    cache_dir="~/my_datasets",      # Своя директория для кеша
    raise_on_missing=True,          # Исключение при отсутствии датасета
    log_level="DEBUG",              # Уровень логирования
    show_progress=True,             # Показывать progress bar
    use_cache=True                  # Использовать кеширование
)

# Отключение кеша для экономии места
manager_no_cache = UCIDatasetManager(use_cache=False)

# Принудительная перезагрузка
fresh_data = manager.load_dataset(53, force_reload=True)
```

### Массовая загрузка

```python
# Загрузка нескольких датасетов
dataset_ids = [53, 17, 19, 45]  # Iris, Breast Cancer, Wine, Heart Disease
results = manager.load_datasets(dataset_ids)

# Обработка результатов
for i, result in enumerate(results):
    if isinstance(result, Exception):
        print(f"Ошибка загрузки {dataset_ids[i]}: {result}")
    else:
        print(f"Успешно загружен {dataset_ids[i]}: {result.shape}")

# Остановка при первой ошибке
try:
    results = manager.load_datasets(dataset_ids, stop_on_error=True)
except Exception as e:
    print(f"Загрузка прервана: {e}")
```

### Работа с популярными датасетами

```python
from dmdslab.datasets.uci import POPULAR_DATASETS

# Просмотр доступных популярных датасетов
print("Популярные датасеты:")
for name, dataset_id in POPULAR_DATASETS.items():
    print(f"  {name}: ID={dataset_id}")

# Загрузка популярных датасетов
iris = load_by_name('iris')
wine = load_by_name('wine')
adult = load_by_name('adult')
```

## Система кеширования

### Структура кеша

```
~/.uci_datasets/
├── cache_index.json                           # Индекс всех кешированных датасетов
├── dataset_53_2024-01-15_10-30-45.pkl       # Датасет Iris
├── dataset_17_2024-01-15_10-35-12.pkl       # Датасет Breast Cancer
└── dataset_19_2024-01-15_10-40-33.pkl       # Датасет Wine
```

### Формат индекса кеша

```json
{
  "_version": "1.0",
  "_updated_at": "2024-01-15 10:40:33",
  "53": {
    "filename": "dataset_53_2024-01-15_10-30-45.pkl",
    "dataset_id": 53,
    "cached_at": "2024-01-15 10:30:45",
    "size_bytes": 15234,
    "size_human": "14.88 КБ",
    "metadata": {
      "name": "Iris",
      "task_type": "classification",
      "n_instances": 150,
      "n_features": 4
    }
  }
}
```

### Управление кешем

```python
# Получение информации о кеше
cache_info = manager.get_cache_info()
print(f"Всего датасетов в кеше: {cache_info['total_datasets']}")
print(f"Размер кеша: {cache_info['total_size']}")

# Очистка конкретного датасета
manager.clear_cache(dataset_id=53)

# Полная очистка кеша
manager.clear_cache()

# Прямая работа с CacheManager
from dmdslab.datasets.uci import CacheManager

cache = CacheManager("~/.uci_datasets")

# Валидация кеша
validation_results = cache.validate_cache()
print(f"Валидных: {len(validation_results['valid'])}")
print(f"Поврежденных: {len(validation_results['corrupted'])}")

# Восстановление кеша
repaired = cache.repair_cache(remove_corrupted=True)
print(f"Исправлено записей: {repaired}")

# Экспорт/импорт кеша
cache.export_cache(Path("cache_backup.zip"))
cache.import_cache(Path("cache_backup.zip"), merge=True)
```

## Обработка метаданных

### Извлечение метаданных

```python
# Получение полной информации о датасете
iris = manager.load_dataset(53)

# Метаданные доступны через атрибуты
print(f"Тип задачи: {iris.task_type}")
print(f"Метаданные: {iris.metadata}")

# Создание DatasetInfo
from dmdslab.datasets.uci import DatasetInfo

info = DatasetInfo.from_uci_data(
    dataset_id=53,
    uci_data=raw_data,
    features=features,
    target=target
)

# Сериализация для сохранения
info_dict = info.to_dict()
restored_info = DatasetInfo.from_dict(info_dict)
```

### Автоматическое определение типов

```python
from dmdslab.datasets.uci import MetadataExtractor

extractor = MetadataExtractor(
    categorical_threshold=0.05,      # 5% от общего числа
    max_unique_for_categorical=20    # Макс. уникальных значений
)

# Определение категориальных признаков
categorical_indices = extractor.detect_categorical(features, feature_names)

# Определение типа задачи
task_type = extractor.determine_task_type(features, target, metadata)

# Вычисление статистики
stats = extractor.calculate_statistics(features, target)
```

## Обработка ошибок

### Иерархия исключений

```mermaid
graph TD
    A[UCIDatasetError] --> B[CacheError]
    A --> C[DatasetNotFoundError]
    A --> D[NetworkError]
    A --> E[DataFormatError]
    A --> F[ValidationError]
    A --> G[ConfigurationError]
```

### Обработка различных типов ошибок

```python
from dmdslab.datasets.uci import (
    UCIDatasetError,
    DatasetNotFoundError,
    NetworkError,
    CacheError
)

try:
    data = manager.load_dataset(999999)
except DatasetNotFoundError as e:
    print(f"Датасет не найден: {e.dataset_id}")
    print(f"Искали в: {e.searched_locations}")
except NetworkError as e:
    print(f"Сетевая ошибка: {e.message}")
    print(f"URL: {e.url}")
    print(f"Попыток: {e.retry_count}")
except CacheError as e:
    print(f"Ошибка кеша: {e.message}")
    print(f"Путь: {e.cache_path}")
    print(f"Статус: {e.cache_status}")
except UCIDatasetError as e:
    print(f"Общая ошибка UCI: {e.message}")
    print(f"Детали: {e.details}")
```

### Создание собственных исключений

```python
from dmdslab.datasets.uci import UCIDatasetError

class CustomDatasetError(UCIDatasetError):
    """Пользовательское исключение для специфичных случаев."""
    
    def __init__(self, message: str, custom_field: str):
        super().__init__(
            message=message,
            error_type="CustomError",
            details={"custom_field": custom_field}
        )
        self.custom_field = custom_field
```

## Расширение функциональности

### Добавление нового источника данных

```python
class ExtendedUCIManager(UCIDatasetManager):
    """Расширенный менеджер с поддержкой дополнительных источников."""
    
    def load_from_kaggle(self, dataset_name: str) -> ModelData:
        """Загрузка датасета из Kaggle."""
        # Проверяем кеш
        cache_status, _ = self._check_cache(f"kaggle_{dataset_name}")
        
        if cache_status == CacheStatus.HIT:
            return self._load_from_cache(f"kaggle_{dataset_name}")
        
        # Загружаем из Kaggle
        raw_data = self._fetch_from_kaggle(dataset_name)
        
        # Используем существующую логику обработки
        features, target, feature_names = self._analyze_structure(raw_data)
        metadata = self.metadata_extractor.extract_from_uci(raw_data)
        
        # Создаем ModelData
        model_data = self._create_model_data(
            features, target, feature_names, metadata
        )
        
        # Сохраняем в кеш
        self._save_to_cache(f"kaggle_{dataset_name}", {...}, metadata)
        
        return model_data
```

### Добавление пользовательского экстрактора метаданных

```python
class CustomMetadataExtractor(MetadataExtractor):
    """Расширенный экстрактор с дополнительными метриками."""
    
    def extract_advanced_statistics(
        self, 
        features: FeatureMatrix
    ) -> Dict[str, Any]:
        """Извлечение расширенной статистики."""
        stats = self.calculate_statistics(features)
        
        # Добавляем корреляционную матрицу
        if isinstance(features, pd.DataFrame):
            numeric_features = features.select_dtypes(include=[np.number])
            stats['correlation_matrix'] = numeric_features.corr().to_dict()
        
        # Добавляем информацию о выбросах
        stats['outliers'] = self._detect_outliers(features)
        
        # Добавляем информацию о балансе классов для категориальных
        categorical_indices = self.detect_categorical(features)
        stats['class_balance'] = self._analyze_class_balance(
            features, categorical_indices
        )
        
        return stats
    
    def _detect_outliers(self, features: FeatureMatrix) -> Dict:
        """Определение выбросов методом IQR."""
        # Реализация метода IQR
        pass
    
    def _analyze_class_balance(
        self, 
        features: FeatureMatrix, 
        categorical_indices: List[int]
    ) -> Dict:
        """Анализ баланса классов."""
        # Реализация анализа
        pass
```

### Добавление кастомной валидации

```python
from dmdslab.datasets.uci import ValidationError

class ValidatingUCIManager(UCIDatasetManager):
    """Менеджер с дополнительной валидацией данных."""
    
    def _validate_dataset(
        self, 
        features: FeatureMatrix, 
        target: Optional[TargetVector]
    ) -> None:
        """Дополнительная валидация загруженных данных."""
        # Проверка на пустые данные
        if features.shape[0] == 0:
            raise ValidationError(
                "Датасет не содержит примеров",
                field_name="features",
                expected_type="non-empty array"
            )
        
        # Проверка на константные признаки
        if isinstance(features, pd.DataFrame):
            constant_features = [
                col for col in features.columns
                if features[col].nunique() == 1
            ]
            if constant_features:
                self.logger.warning(
                    f"Обнаружены константные признаки: {constant_features}"
                )
        
        # Проверка соответствия размерностей
        if target is not None and len(features) != len(target):
            raise ValidationError(
                "Размерности features и target не совпадают",
                field_name="dimensions",
                invalid_value=f"features: {len(features)}, target: {len(target)}"
            )
    
    def load_dataset(
        self, 
        dataset_id: DatasetID, 
        force_reload: bool = False
    ) -> ModelData:
        """Загрузка с валидацией."""
        # Вызываем родительский метод
        model_data = super().load_dataset(dataset_id, force_reload)
        
        # Выполняем дополнительную валидацию
        self._validate_dataset(model_data.features, model_data.target)
        
        return model_data
```

### Интеграция с системой мониторинга

```python
import time
from typing import Dict, Any

class MonitoredUCIManager(UCIDatasetManager):
    """Менеджер с мониторингом производительности."""
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.metrics: Dict[str, Any] = {
            'total_downloads': 0,
            'cache_hits': 0,
            'cache_misses': 0,
            'total_download_time': 0.0,
            'errors': []
        }
    
    def load_dataset(
        self, 
        dataset_id: DatasetID, 
        force_reload: bool = False
    ) -> ModelData:
        """Загрузка с мониторингом."""
        start_time = time.time()
        
        try:
            # Проверяем кеш для метрик
            if not force_reload and self.use_cache:
                cache_status, _ = self._check_cache(dataset_id)
                if cache_status == CacheStatus.HIT:
                    self.metrics['cache_hits'] += 1
                else:
                    self.metrics['cache_misses'] += 1
            
            # Загружаем датасет
            result = super().load_dataset(dataset_id, force_reload)
            
            # Обновляем метрики
            self.metrics['total_downloads'] += 1
            self.metrics['total_download_time'] += time.time() - start_time
            
            return result
            
        except Exception as e:
            # Логируем ошибки
            self.metrics['errors'].append({
                'dataset_id': dataset_id,
                'error': str(e),
                'timestamp': time.time()
            })
            raise
    
    def get_metrics_report(self) -> str:
        """Получение отчета о метриках."""
        avg_time = (
            self.metrics['total_download_time'] / self.metrics['total_downloads']
            if self.metrics['total_downloads'] > 0 else 0
        )
        
        cache_rate = (
            self.metrics['cache_hits'] / 
            (self.metrics['cache_hits'] + self.metrics['cache_misses'])
            if (self.metrics['cache_hits'] + self.metrics['cache_misses']) > 0 
            else 0
        )
        
        return f"""
        Отчет о производительности UCI Dataset Manager:
        ===============================================
        Всего загрузок: {self.metrics['total_downloads']}
        Попаданий в кеш: {self.metrics['cache_hits']}
        Промахов кеша: {self.metrics['cache_misses']}
        Коэффициент попаданий: {cache_rate:.2%}
        Среднее время загрузки: {avg_time:.2f} сек
        Количество ошибок: {len(self.metrics['errors'])}
        """
```

## Примеры использования

### Пример 1: Базовая загрузка и анализ

```python
from dmdslab.datasets.uci import UCIDatasetManager
import pandas as pd

# Создаем менеджер
manager = UCIDatasetManager(show_progress=True)

# Загружаем датасет Iris
iris = manager.load_dataset(53)

# Анализируем данные
print(f"Форма данных: {iris.shape}")
print(f"Тип задачи: {iris.task_type}")
print(f"Имена признаков: {iris.feature_names}")

# Преобразуем в pandas для удобства
X_df, y_series = iris.to_pandas()
print("\nПервые 5 строк:")
print(X_df.head())
print("\nРаспределение классов:")
print(y_series.value_counts())
```

### Пример 2: Работа с категориальными признаками

```python
# Загружаем датасет с категориальными признаками
adult = manager.load_dataset(2)  # Adult Income dataset

# Получаем информацию о категориальных признаках
categorical_mask = [
    i for i, name in enumerate(adult.feature_names)
    if i in adult.metadata.get('categorical_indices', [])
]

print(f"Категориальные признаки:")
for idx in categorical_mask:
    print(f"  - {adult.feature_names[idx]} (индекс {idx})")
```

### Пример 3: Пакетная загрузка для экспериментов

```python
# Список датасетов для экспериментов с классификацией
classification_datasets = {
    'iris': 53,
    'wine': 19,
    'breast_cancer': 17,
    'digits': 80,
    'glass': 42
}

# Загружаем все датасеты
datasets = {}
for name, dataset_id in classification_datasets.items():
    try:
        datasets[name] = manager.load_dataset(dataset_id)
        print(f"✓ {name}: {datasets[name].shape}")
    except Exception as e:
        print(f"✗ {name}: Ошибка - {e}")

# Создаем сводную таблицу
summary = pd.DataFrame([
    {
        'name': name,
        'n_samples': data.n_samples,
        'n_features': data.n_features,
        'n_classes': len(np.unique(data.target)) if data.target is not None else 0
    }
    for name, data in datasets.items()
])

print("\nСводка по датасетам:")
print(summary)
```

### Пример 4: Кеширование и производительность

```python
import time

# Первая загрузка (из интернета)
start = time.time()
data1 = manager.load_dataset(697)  # Большой датасет Dry Bean
time1 = time.time() - start
print(f"Первая загрузка: {time1:.2f} сек")

# Вторая загрузка (из кеша)
start = time.time()
data2 = manager.load_dataset(697)
time2 = time.time() - start
print(f"Загрузка из кеша: {time2:.2f} сек")
print(f"Ускорение: {time1/time2:.1f}x")

# Информация о кеше
info = manager.get_cache_info()
print(f"\nИнформация о кеше:")
print(f"Датасетов в кеше: {info['total_datasets']}")
print(f"Размер кеша: {info['total_size']}")
```

### Пример 5: Обработка ошибок и логирование

```python
import logging

# Создаем менеджер с подробным логированием
manager = UCIDatasetManager(
    log_level="DEBUG",
    raise_on_missing=False  # Не вызывать исключения
)

# Пытаемся загрузить несуществующий датасет
result = manager.load_dataset(99999)
if result is None:
    print("Датасет не найден")

# Массовая загрузка с обработкой ошибок
dataset_ids = [53, 99999, 17, -1, 19]
results = manager.load_datasets(dataset_ids, stop_on_error=False)

# Анализируем результаты
for i, (dataset_id, result) in enumerate(zip(dataset_ids, results)):
    if isinstance(result, Exception):
        print(f"ID {dataset_id}: Ошибка - {type(result).__name__}")
    else:
        print(f"ID {dataset_id}: Успешно - {result.shape}")
```

### Пример 6: Экспорт и резервное копирование

```python
from pathlib import Path

# Создаем резервную копию кеша
cache = CacheManager("~/.uci_datasets")

# Экспортируем весь кеш
backup_path = Path("uci_cache_backup.zip")
cache.export_cache(backup_path)
print(f"Кеш экспортирован в {backup_path}")
print(f"Размер архива: {backup_path.stat().st_size / 1024 / 1024:.2f} МБ")

# Импорт на другой машине
new_cache = CacheManager("~/restored_cache")
imported = new_cache.import_cache(backup_path, merge=False)
print(f"Импортировано датасетов: {imported}")
```

## Заключение

Модуль UCI Dataset Loader предоставляет мощный и гибкий инструмент для работы с датасетами из репозитория UCI. Основные преимущества:

1. **Простота использования** - загрузка датасета одной командой
2. **Эффективность** - интеллектуальное кеширование экономит время и трафик
3. **Надежность** - обработка ошибок и валидация данных
4. **Информативность** - автоматическое извлечение метаданных

Модуль интегрирован с экосистемой DmDSLab и использует стандартный контейнер ModelData, что обеспечивает совместимость с другими компонентами библиотеки.