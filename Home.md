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

## 📜 Лицензия

DmDSLab распространяется под лицензией Apache 2.0. Подробности в [LICENSE](https://github.com/Dmatryus/DmDSLab/blob/main/LICENSE)
---

**Готовы начать?** Переходите к [Установке и настройке](https://github.com/Dmatryus/DmDSLab/wiki/Installation) или изучите [Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)

```mermaid
graph TB
    subgraph "1. Подготовка данных"
        A[UCIDatasetManager] --> B[Загрузка датасетов]
        B --> C[Предобработка<br/>CatBoostEncoder<br/>SimpleImputer]
        C --> D[Разделение данных<br/>train/val/test/unlabeled]
    end
    
    subgraph "2. Базовое обучение"
        D --> E[CatBoostClassifier]
        D --> F[RandomForestClassifier]
        D --> G[ExtraTreesClassifier]
        D --> H[Другие модели]
    end
    
    subgraph "3. Методы порогов"
        E --> I[Бинарные методы]
        F --> I
        G --> I
        H --> I
        
        E --> J[Мультиклассовые методы]
        F --> J
        G --> J
        H --> J
        
        E --> K[Универсальные методы]
        F --> K
        G --> K
        H --> K
    end
    
    subgraph "4. Псевдо-разметка"
        I --> L[Отбор уверенных примеров]
        J --> L
        K --> L
        L --> M[Создание псевдо-меток]
        M --> N[Дообучение модели]
    end
    
    subgraph "5. Оценка и отчет"
        N --> O[Метрики качества]
        O --> P[Визуализация]
        P --> Q[HTML отчет]
    end
    
    style A fill:#e1f5fe
    style Q fill:#c8e6c9
```