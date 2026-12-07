# circleci-lab

Простое приложение на Python с тестами и пайплайном CircleCI.

- `app.py` — функция `add`
- `test_app.py` — тесты pytest
- `.circleci/config.yml` — пайплайн (тесты + black параллельно, кэш pip)
- `config_task1.yml` — упрощённый конфиг для Задания 1

Локально: `pip install -r requirements.txt && pytest`
