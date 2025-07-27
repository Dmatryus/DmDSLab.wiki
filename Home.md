# 🧪 DmDSLab Wiki

**Добро пожаловать в документацию DmDSLab!**

DmDSLab (Data Science Laboratory Toolkit) — это библиотека инструментов для автоматизации рутинных задач в Data Science проектах, с фокусом на удобную работу с датасетами и структурированное управление данными.

## 🚀 Быстрый старт

```bash
# Установка базовой версии
pip install DmDSLab

# Установка с поддержкой UCI датасетов
pip install DmDSLab[uci]

# Установка всех компонентов
pip install DmDSLab[all]
```

## 📖 Содержание документации

### 🏗️ Основы
- **[Установка и настройка](https://github.com/Dmatryus/DmDSLab/wiki/Installation)**
- **[Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)**

### 📊 Работа с данными
- **[ModelData - контейнер данных](https://github.com/Dmatryus/DmDSLab/wiki/ModelData)**
- **[DataSplit - разбиения данных](https://github.com/Dmatryus/DmDSLab/wiki/DataSplit)**

### 🗄️ UCI Dataset Manager
- **[Обзор UCI Manager](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Overview)**

## 🎯 Ключевые возможности

### 📦 Контейнеры данных
- **ModelData**: Типизированное хранение признаков и целевой переменной
- **DataSplit**: Организация train/validation/test разбиений
- **DataInfo**: Метаданные датасетов

### 🗃️ UCI Dataset Manager
- Доступ к 30+ предварительно настроенным датасетам UCI ML Repository
- Фильтрация по типу задач, размеру, домену
- Интеграция с контейнерами данных

### ⚡ Автоматизация
- Создание стратифицированных разбиений
- K-fold кросс-валидация
- Преобразование между pandas и numpy
- Метаданные экспериментов

## 🔥 Примеры кода

### Базовый пример

```python
from dmdslab.datasets import ModelData, create_data_split
import numpy as np

# Создание данных
X = np.random.randn(1000, 10)
y = np.random.randint(0, 2, 1000)

# Контейнер для данных
data = ModelData(features=X, target=y)
print(f"Dataset shape: {data.shape}")

# Разбиение данных
split = create_data_split(X, y, test_size=0.2, validation_size=0.1)
print(f"Train: {split.train.n_samples}, Val: {split.validation.n_samples}")
```

### UCI датасеты

```python
from dmdslab.datasets.uci_dataset_manager import UCIDatasetManager, TaskType

# Менеджер датасетов
manager = UCIDatasetManager()

# Поиск датасетов
datasets = manager.filter_datasets(
    task_type=TaskType.BINARY_CLASSIFICATION,
    min_instances=1000,
    max_instances=10000
)

# Загрузка датасета
data = manager.load_dataset(73)  # Mushroom dataset
split = manager.load_dataset_split(73, test_size=0.2, random_state=42)
```

## 🤝 Сообщество

- **GitHub**: [DmDSLab Repository](https://github.com/Dmatryus/DmDSLab)
- **Issues**: [Сообщить о проблеме](https://github.com/Dmatryus/DmDSLab/issues)
- **Discussions**: [Обсуждения](https://github.com/Dmatryus/DmDSLab/discussions)

## Схема работы
 ### Архитектура классов
```mermaid
classDiagram
    %% Основные классы модуля
    class UCIDatasetManager {
        -Path db_path
        -__init__(db_path)
        -_init_db()
        -_get_db_path()
        +add_dataset(DatasetInfo)
        +get_dataset_info(int) DatasetInfo
        +filter_datasets(**kwargs) List~DatasetInfo~
        +load_dataset(int) ModelData
        +load_dataset_split(int, **kwargs) DataSplit
        +load_dataset_kfold(int, **kwargs) List~DataSplit~
        +get_statistics() Dict
        +delete_dataset(int) bool
        +delete_all_datasets() int
        +close()
    }

    class DatasetInfo {
        +int id
        +str name
        +str url
        +int n_instances
        +int n_features
        +TaskType task_type
        +Domain domain
        +Dict class_balance
        +str description
        +int year
        +bool has_missing_values
        +bool is_imbalanced
        +float imbalance_ratio
        +List feature_names
        +str target_name
        +to_dict() Dict
        +from_dict(Dict) DatasetInfo
        +to_data_info() DataInfo
    }

    class TaskType {
        <<enumeration>>
        BINARY_CLASSIFICATION
        MULTICLASS_CLASSIFICATION
        REGRESSION
        CLUSTERING
    }

    class Domain {
        <<enumeration>>
        BIOLOGY
        FINANCE
        MEDICINE
        PHYSICS
        SOCIAL
        CYBERSECURITY
        ...
    }

    %% Внешние классы из ml_data_container
    class ModelData {
        +features: ndarray
        +target: ndarray
        +feature_names: List
        +info: DataInfo
    }

    class DataSplit {
        +train: ModelData
        +test: ModelData
        +validation: ModelData
        +split_info: Dict
    }

    class DataInfo {
        +name: str
        +description: str
        +source: str
        +metadata: Dict
    }

    %% Внешние зависимости
    class ucimlrepo {
        <<external>>
        +fetch_ucirepo(id) Dataset
    }

    class SQLite {
        <<database>>
        datasets table
    }

    %% Связи
    UCIDatasetManager --> DatasetInfo : manages
    UCIDatasetManager --> SQLite : uses
    UCIDatasetManager --> ModelData : creates
    UCIDatasetManager --> DataSplit : creates
    UCIDatasetManager --> ucimlrepo : fetches data
    DatasetInfo --> TaskType : has
    DatasetInfo --> Domain : has
    DatasetInfo --> DataInfo : converts to
    DataSplit --> ModelData : contains
    ModelData --> DataInfo : has
```

## 📜 Лицензия

DmDSLab распространяется под лицензией Apache 2.0. Подробности в [LICENSE](https://github.com/Dmatryus/DmDSLab/blob/main/LICENSE)
---

**Готовы начать?** Переходите к [Установке и настройке](https://github.com/Dmatryus/DmDSLab/wiki/Installation) или изучите [Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)