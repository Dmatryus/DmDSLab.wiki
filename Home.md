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
- **[[Установка и настройка](https://github.com/Dmatryus/DmDSLab/wiki/Installation)](https://github.com/Dmatryus/DmDSLab/wiki/Installation)**
- **[[Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)**
- **[[Архитектура библиотеки](https://github.com/Dmatryus/DmDSLab/wiki/Architecture)](https://github.com/Dmatryus/DmDSLab/wiki/Architecture)**

### 📊 Работа с данными
- **[[ModelData - контейнер данных](https://github.com/Dmatryus/DmDSLab/wiki/ModelData)](https://github.com/Dmatryus/DmDSLab/wiki/ModelData)**
- **[[DataSplit - разбиения данных](https://github.com/Dmatryus/DmDSLab/wiki/DataSplit)](https://github.com/Dmatryus/DmDSLab/wiki/DataSplit)**
- **[[Создание разбиений](https://github.com/Dmatryus/DmDSLab/wiki/Data-Splitting)](https://github.com/Dmatryus/DmDSLab/wiki/Data-Splitting)**

### 🗄️ UCI Dataset Manager
- **[[Обзор UCI Manager](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Overview)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Overview)**
- **[[Поиск и фильтрация датасетов](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Filtering)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Filtering)**
- **[[Загрузка данных](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Loading)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Loading)**
- **[[База данных датасетов](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Database)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Database)**

### 🔬 Примеры использования
- **[[Базовые примеры](https://github.com/Dmatryus/DmDSLab/wiki/Basic-Examples)](https://github.com/Dmatryus/DmDSLab/wiki/Basic-Examples)**
- **[[Работа с UCI датасетами](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Examples)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Examples)**
- **[[Кросс-валидация](https://github.com/Dmatryus/DmDSLab/wiki/Cross-Validation-Examples)](https://github.com/Dmatryus/DmDSLab/wiki/Cross-Validation-Examples)**
- **[[Интеграция с scikit-learn](https://github.com/Dmatryus/DmDSLab/wiki/Scikit-Learn-Integration)](https://github.com/Dmatryus/DmDSLab/wiki/Scikit-Learn-Integration)**

### 🛠️ Для разработчиков
- **[[Руководство по разработке](https://github.com/Dmatryus/DmDSLab/wiki/Development-Guide)](https://github.com/Dmatryus/DmDSLab/wiki/Development-Guide)**
- **[[API Reference](https://github.com/Dmatryus/DmDSLab/wiki/API-Reference)](https://github.com/Dmatryus/DmDSLab/wiki/API-Reference)**
- **[[Тестирование](https://github.com/Dmatryus/DmDSLab/wiki/Testing)](https://github.com/Dmatryus/DmDSLab/wiki/Testing)**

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

## 💡 Почему DmDSLab?

- **🎯 Специализация**: Создан специально для Data Science исследований
- **📊 Структурированность**: Единый интерфейс для работы с данными
- **🔄 Воспроизводимость**: Встроенная поддержка random_state
- **📈 Масштабируемость**: От прототипов до больших экспериментов
- **🧠 Удобство**: Минимум кода для максимума функциональности

## 🌟 Что нового в версии 1.0.0

- Полностью переработанная архитектура
- Интеграция с UCI ML Repository
- Расширенные возможности разбиения данных
- Улучшенная типизация и документация
- Поддержка Python 3.8-3.12

## 🤝 Сообщество

- **GitHub**: [[DmDSLab Repository](https://github.com/Dmatryus/DmDSLab)](https://github.com/Dmatryus/DmDSLab)
- **Issues**: [[Сообщить о проблеме](https://github.com/Dmatryus/DmDSLab/issues)](https://github.com/Dmatryus/DmDSLab/issues)
- **Discussions**: [[Обсуждения](https://github.com/Dmatryus/DmDSLab/discussions)](https://github.com/Dmatryus/DmDSLab/discussions)

## 📜 Лицензия

DmDSLab распространяется под лицензией Apache 2.0. Подробности в [[LICENSE](https://github.com/Dmatryus/DmDSLab/blob/main/LICENSE)](https://github.com/Dmatryus/DmDSLab/blob/main/LICENSE).

---

**Готовы начать?** Переходите к [[Установке и настройке](https://github.com/Dmatryus/DmDSLab/wiki/Installation)](https://github.com/Dmatryus/DmDSLab/wiki/Installation) или изучите [[Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)!