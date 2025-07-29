# Установка

## Требования

- Python 3.8 или выше
- pip (менеджер пакетов Python)

## Установка из PyPI

### Базовая установка
```bash
pip install DmDSLab
```

### С поддержкой UCI (рекомендуется)
```bash
pip install DmDSLab[uci]
```

### Полная установка
```bash
pip install DmDSLab[all]
```

## Установка из исходного кода

### Клонирование репозитория
```bash
git clone https://github.com/Dmatryus/DmDSLab.git
cd DmDSLab
```

### Установка в режиме разработки
```bash
pip install -e .
```

### Установка с дополнительными зависимостями
```bash
pip install -e .[uci]    # С поддержкой UCI
pip install -e .[dev]    # Для разработки
pip install -e .[all]    # Все зависимости
```

## Проверка установки

```python
import dmdslab
print(dmdslab.__version__)  # Должно вывести: 2.0.0

# Проверка основных компонентов
from dmdslab.datasets import ModelData, create_data_split
print("✓ ML Data Container установлен")

# Проверка UCI loader (если установлен)
try:
    from dmdslab.datasets import load_uci_by_name
    iris = load_uci_by_name('iris')
    print("✓ UCI Dataset Loader установлен и работает")
except ImportError:
    print("✗ UCI Dataset Loader не установлен")
    print("  Установите с помощью: pip install DmDSLab[uci]")
```

## Зависимости

### Основные зависимости
- `pandas>=1.5.0` - работа с табличными данными
- `numpy>=1.21.0` - численные вычисления
- `scikit-learn>=1.0.0` - алгоритмы машинного обучения

### Опциональные зависимости

**UCI поддержка** (`pip install DmDSLab[uci]`):
- `ucimlrepo>=0.0.7` - доступ к UCI ML Repository
- `tqdm` - progress bar для загрузки

**Разработка** (`pip install DmDSLab[dev]`):
- `pytest>=7.0.0` - тестирование
- `pytest-cov>=4.0.0` - покрытие кода
- `black>=22.0.0` - форматирование кода
- `ruff>=0.1.0` - линтер
- `mypy>=1.0.0` - проверка типов

## Возможные проблемы

### ImportError при импорте UCI функций
```python
# Ошибка:
from dmdslab.datasets import load_uci_by_name
# ImportError: cannot import name 'load_uci_by_name'

# Решение:
pip install DmDSLab[uci]
```

### Ошибка при загрузке датасетов
```python
# Ошибка: Network connection error

# Решения:
# 1. Проверьте подключение к интернету
# 2. Используйте прокси если необходимо:
import os
os.environ['HTTP_PROXY'] = 'http://proxy.example.com:8080'
os.environ['HTTPS_PROXY'] = 'http://proxy.example.com:8080'
```

### Проблемы с кешем
```python
# Ошибка: Permission denied при сохранении в кеш

# Решение - использовать другую директорию:
from dmdslab.datasets.uci import UCIDatasetManager
manager = UCIDatasetManager(cache_dir="./my_cache")
```

## Обновление

### Обновление до последней версии
```bash
pip install --upgrade DmDSLab
```

### Обновление с дополнительными зависимостями
```bash
pip install --upgrade DmDSLab[uci]
```

## Удаление

```bash
pip uninstall DmDSLab
```

### Очистка кеша (опционально)
```bash
# Linux/Mac
rm -rf ~/.uci_datasets

# Windows
rmdir /s %USERPROFILE%\.uci_datasets
```

## См. также
- [[Быстрый старт](https://github.com/Dmatryus/DmDSLab/wiki)](https://github.com/Dmatryus/DmDSLab/wiki) - начало работы с библиотекой
- [[Примеры использования](https://github.com/Dmatryus/DmDSLab/wiki/Examples)](https://github.com/Dmatryus/DmDSLab/wiki/Examples) - примеры кода