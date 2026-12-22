# README-practice

Учебный репозиторий для тренировки оформления README.

## Структура репозитория

```text
README-practice/
├── README.md         # описание проекта
├── requirements.txt  # зависимости проекта
└── LICENSE           # лицензия
```

## 🚀 Как работать с этим репозиторием

### 📦 Установка

1. Клонируйте репозиторий:

```bash
git clone https://github.com/qwheel/README-practice.git
cd README-practice
```

2. (Рекомендуется) создайте виртуальное окружение:

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

3. Установите зависимости:

```bash
pip install -r requirements.txt
```

### 🧪 Запуск тестов (если есть)

```bash
pytest
```

### 📚 Генерация документации (Sphinx)

```bash
cd docs
make html
```

## 🛠 Основные команды разработки

| Цель | Команда |
| ---- | ------- |
| Установка зависимостей | `pip install -r requirements.txt` |
| Запуск тестов | `pytest` |
| Сборка документации | `cd docs && make html` |
