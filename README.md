# CI Lab - Continuous Integration Pipeline

Лабораторная работа по созданию CI-пайплайна с использованием GitHub Actions.

## Описание проекта

Простой калькулятор на Python с автоматическим тестированием через CI/CD.

## Структура проекта

```
ci-lab/
├── app/
│   └── calculator.py
├── tests/
│   └── test_calculator.py
├── requirements.txt
└── README.md
```

## Установка зависимостей

```bash
pip install -r requirements.txt
```

## Запуск тестов

```bash
pytest
```

## CI/CD

Проект использует GitHub Actions для автоматической сборки и тестирования при каждом push в репозиторий.
