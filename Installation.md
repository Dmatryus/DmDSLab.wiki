# 📦 Установка и настройка

Эта страница содержит подробные инструкции по установке DmDSLab в различных окружениях.

## 🚀 Быстрая установка

### Базовая установка

```bash
pip install DmDSLab
```

Базовая установка включает:
- Контейнеры данных (ModelData, DataSplit)
- Функции разбиения данных
- Основные утилиты

### Установка с UCI поддержкой

```bash
pip install DmDSLab[uci]
```

Добавляет:
- UCI Dataset Manager
- Доступ к предварительно настроенным датасетам
- Интеграция с UCI ML Repository

### Полная установка

```bash
pip install DmDSLab[all]
```

Включает все возможности + инструменты разработки.

## 🐍 Требования к системе

### Поддерживаемые версии Python

- **Python 3.8** или выше
- Протестировано на Python 3.8, 3.9, 3.10, 3.11, 3.12

### Операционные системы

- ✅ **Linux** (Ubuntu, CentOS, Debian)
- ✅ **macOS** (Intel и Apple Silicon)
- ✅ **Windows** (10, 11)

### Зависимости

Автоматически устанавливаются:

```
pandas >= 1.5.0
numpy >= 1.21.0
scikit-learn >= 1.0.0
```

Опциональные зависимости:
- `ucimlrepo >= 0.0.7` (для UCI функциональности)

## 🛠️ Различные способы установки

### Через pip (рекомендуется)

```bash
# Последняя стабильная версия
pip install DmDSLab

# Конкретная версия
pip install DmDSLab==1.0.0

# Обновление до последней версии
pip install --upgrade DmDSLab
```

### Через conda

```bash
# Пока не доступно, но планируется
# conda install -c conda-forge dmdslab
```

### Из исходного кода (для разработчиков)

```bash
# Клонирование репозитория
git clone https://github.com/Dmatryus/DmDSLab.git
cd DmDSLab

# Установка в режиме разработки
pip install -e .

# С зависимостями для разработки
pip install -e .[dev]
```

## 🔧 Настройка окружения

### Виртуальное окружение (рекомендуется)

```bash
# Создание виртуального окружения
python -m venv dmdslab_env

# Активация (Linux/macOS)
source dmdslab_env/bin/activate

# Активация (Windows)
dmdslab_env\Scripts\activate

# Установка DmDSLab
pip install DmDSLab[all]
```

### Использование с conda

```bash
# Создание conda окружения
conda create -n dmdslab python=3.11

# Активация
conda activate dmdslab

# Установка через pip (conda пакет пока недоступен)
pip install DmDSLab[all]
```

### Jupyter Notebook/Lab

```bash
# Установка с поддержкой notebook
pip install DmDSLab[all]
pip install jupyter matplotlib seaborn

# Запуск Jupyter
jupyter lab
```

## ✅ Проверка установки

### Базовая проверка

```python
import dmdslab
print(f"DmDSLab version: {dmdslab.__version__}")

# Проверка основных компонентов
from dmdslab.datasets import ModelData, DataSplit
print("✅ Основные компоненты доступны")
```

### Проверка UCI функциональности

```python
# Проверка доступности UCI
if dmdslab.has_uci_support():
    from dmdslab.datasets.uci_dataset_manager import UCIDatasetManager
    manager = UCIDatasetManager()
    stats = manager.get_statistics()
    print(f"✅ UCI Manager: {stats['total_datasets']} датасетов доступно")
else:
    print("❌ UCI функциональность недоступна")
```

### Полная проверка установки

```python
import numpy as np
from dmdslab.datasets import ModelData, create_data_split

# Тест основного функционала
X = np.random.randn(100, 5)
y = np.random.randint(0, 2, 100)

data = ModelData(features=X, target=y)
split = create_data_split(X, y, test_size=0.2)

print(f"✅ ModelData: shape {data.shape}")
print(f"✅ DataSplit: train {split.train.n_samples}, test {split.test.n_samples}")
print("🎉 Установка успешна!")
```

## 🐛 Решение проблем

### Проблема с ucimlrepo

**Ошибка**: `ImportError: ucimlrepo package is required`

**Решение**:
```bash
pip install ucimlrepo
# или
pip install DmDSLab[uci]
```

### Конфликты зависимостей

**Ошибка**: Конфликты версий pandas/numpy/scikit-learn

**Решение**:
```bash
# Создать чистое окружение
python -m venv clean_env
source clean_env/bin/activate  # Linux/macOS
# clean_env\Scripts\activate    # Windows

pip install DmDSLab[all]
```

### Проблемы с правами доступа

**Ошибка**: Permission denied при установке

**Решение**:
```bash
# Установка в пользовательскую директорию
pip install --user DmDSLab

# Или использование виртуального окружения
python -m venv venv
source venv/bin/activate
pip install DmDSLab
```

### Windows-специфичные проблемы

**Проблема**: Ошибки компиляции

**Решение**:
```bash
# Обновить pip и setuptools
python -m pip install --upgrade pip setuptools wheel

# Установить Microsoft C++ Build Tools если нужно
# Затем установить DmDSLab
pip install DmDSLab[all]
```

## 🔄 Обновление

### Проверка текущей версии

```python
import dmdslab
print(dmdslab.__version__)
```

### Обновление до последней версии

```bash
pip install --upgrade DmDSLab
```

### Откат к предыдущей версии

```bash
pip install DmDSLab==0.0.0  # замените на нужную версию
```

## 🏗️ Установка для разработки

Если вы планируете вносить изменения в DmDSLab:

```bash
# Форк и клонирование
git clone https://github.com/YOUR_USERNAME/DmDSLab.git
cd DmDSLab

# Установка в режиме разработки
pip install -e .[dev]

# Установка pre-commit хуков
pre-commit install

# Инициализация базы данных UCI
python scripts/initialize_uci_database.py

# Запуск тестов
pytest tests/ -v
```

## 📊 Производительность и оптимизация

### Рекомендации по производительности

1. **Используйте NumPy arrays** для больших датасетов
2. **Кэшируйте загруженные датасеты** из UCI
3. **Используйте random_state** для воспроизводимости

### Настройка для больших данных

```python
# Для работы с большими датасетами
import numpy as np
np.seterr(all='warn')  # Предупреждения о переполнении

# Контроль использования памяти
from dmdslab.datasets import ModelData

# Использование memory mapping для очень больших файлов
data = ModelData(features=large_array, target=large_target)
sample = data.sample(frac=0.1)  # Работа с выборкой
```

## 🔍 Диагностика

### Получение информации о системе

```python
import sys
import platform
import dmdslab
import pandas as pd
import numpy as np
import sklearn

print("=== Системная информация ===")
print(f"Python: {sys.version}")
print(f"Платформа: {platform.platform()}")
print()
print("=== Версии библиотек ===")
print(f"DmDSLab: {dmdslab.__version__}")
print(f"Pandas: {pd.__version__}")
print(f"NumPy: {np.__version__}")
print(f"Scikit-learn: {sklearn.__version__}")
print()
print("=== UCI поддержка ===")
print(f"UCI доступен: {dmdslab.has_uci_support()}")
```

---

**Следующий шаг**: [[Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start)](https://github.com/Dmatryus/DmDSLab/wiki/Quick-Start) - изучите основы работы с DmDSLab!