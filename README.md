# Лабораторная работа № 9 — GitHub Actions

Проект демонстрирует автоматический запуск модульных тестов Python при отправке изменений в GitHub.

## Состав проекта

- `calculator.py` — тестируемый класс калькулятора.
- `test_calculator.py` — автоматизированные тесты на pytest.
- `requirements.txt` — зависимости проекта.
- `.github/workflows/run-tests.yml` — конфигурация GitHub Actions.

## Локальный запуск

```bash
python -m pip install -r requirements.txt
pytest -v
```

## Автоматический запуск

Workflow запускается при `push` в ветку `main`, а также при создании Pull Request в `main`.

В GitHub откройте вкладку **Actions**, выберите workflow **Python tests** и проверьте результат выполнения.
