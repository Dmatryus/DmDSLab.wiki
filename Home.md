# DmDSLab Wiki

Добро пожаловать в документацию DmDSLab - инструментария для эффективных исследований в области Data Science.

## 🚀 Быстрый старт

```python
from dmdslab.datasets import load_uci_by_name

# Загрузка датасета
iris = load_uci_by_name('iris')
print(f"Загружен {iris.metadata['name']}: {iris.shape}")
```

## 📚 Модули библиотеки

### [[ML Data Container](https://github.com/Dmatryus/DmDSLab/wiki/ML-Data-Container)](https://github.com/Dmatryus/DmDSLab/wiki/ML-Data-Container)
Универсальные контейнеры для хранения и манипулирования данными машинного обучения.
- `ModelData` - основной контейнер данных
- `DataSplit` - управление разбиениями данных
- Функции для создания train/validation/test выборок

### [[UCI Dataset Loader](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Dataset-Loader)](https://github.com/Dmatryus/DmDSLab/wiki/UCI-Dataset-Loader) 
Загрузка датасетов из UCI Machine Learning Repository с кешированием.
- Автоматическое кеширование
- Определение типов задач
- Progress bar для загрузки
- Поддержка 30+ популярных датасетов

## 📋 Информация

- **Версия**: 2.0.0
- **Лицензия**: Apache 2.0
- **Python**: 3.8+
- **Репозиторий**: [[GitHub](https://github.com/Dmatryus/DmDSLab)](https://github.com/Dmatryus/DmDSLab)

## 🔗 Полезные ссылки

- [[Установка](https://github.com/Dmatryus/DmDSLab/wiki/Installation)](https://github.com/Dmatryus/DmDSLab/wiki/Installation)
- [[Примеры использования](https://github.com/Dmatryus/DmDSLab/wiki/Examples)](https://github.com/Dmatryus/DmDSLab/wiki/Examples)
- [[История изменений](https://github.com/Dmatryus/DmDSLab/blob/main/CHANGELOG.md)](https://github.com/Dmatryus/DmDSLab/blob/main/CHANGELOG.md)
- [[Сообщить о проблеме](https://github.com/Dmatryus/DmDSLab/issues)](https://github.com/Dmatryus/DmDSLab/issues)