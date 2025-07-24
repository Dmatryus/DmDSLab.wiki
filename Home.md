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
- **[[Установка и настройка](https://claude.ai/chat/Installation)](Installation)**
- **[[Быстрый старт](https://claude.ai/chat/Quick-Start)](Quick-Start)**
- **[[Архитектура библиотеки](https://claude.ai/chat/Architecture)](Architecture)**

### 📊 Работа с данными
- **[[ModelData - контейнер данных](https://claude.ai/chat/ModelData)](ModelData)**
- **[[DataSplit - разбиения данных](https://claude.ai/chat/DataSplit)](DataSplit)**
- **[[Создание разбиений](https://claude.ai/chat/Data-Splitting)](Data-Splitting)**

### 🗄️ UCI Dataset Manager
- **[[Обзор UCI Manager](https://claude.ai/chat/UCI-Overview)](UCI-Overview)**
- **[[Поиск и фильтрация датасетов](https://claude.ai/chat/UCI-Filtering)](UCI-Filtering)**
- **[[Загрузка данных](https://claude.ai/chat/UCI-Loading)](UCI-Loading)**
- **[[База данных датасетов](https://claude.ai/chat/UCI-Database)](UCI-Database)**

### 🔬 Примеры использования
- **[[Базовые примеры](https://claude.ai/chat/Basic-Examples)](Basic-Examples)**
- **[[Работа с UCI датасетами](https://claude.ai/chat/UCI-Examples)](UCI-Examples)**
- **[[Кросс-валидация](https://claude.ai/chat/Cross-Validation-Examples)](Cross-Validation-Examples)**
- **[[Интеграция с scikit-learn](https://claude.ai/chat/Scikit-Learn-Integration)](Scikit-Learn-Integration)**



## 🎯 Ключевые возможности

### 📦 Контейнеры данных
- **ModelData**: Типизированное хранение признаков и целевой переменной
- **DataSplit**: Организация train/validation/test разбиений
- **DataInfo**: Метаданные датасетов

### 🗃️ UCI Dataset Manager
- Доступ к 30+ предварительно настроенным датасетам UCI ML Repository
- Фильтрация по типу задач, размеру, домену
- Автоматическое кэширование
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

- **GitHub**: [[DmDSLab Repository](https://github.com/Dmatryus/DmDSLab)](https://github.com/Dmatryus/DmDSLab)
- **Issues**: [[Сообщить о проблеме](https://github.com/Dmatryus/DmDSLab/issues)](https://github.com/Dmatryus/DmDSLab/issues)
- **Discussions**: [[Обсуждения](https://github.com/Dmatryus/DmDSLab/discussions)](https://github.com/Dmatryus/DmDSLab/discussions)

## 📜 Лицензия

DmDSLab распространяется под лицензией Apache 2.0. Подробности в [[LICENSE](https://github.com/Dmatryus/DmDSLab/blob/main/LICENSE)](https://github.com/Dmatryus/DmDSLab/blob/main/LICENSE).
