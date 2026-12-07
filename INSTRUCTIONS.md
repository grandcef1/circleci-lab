# Что сделать, чтобы сдать лабу

1. Распаковать архив, зайти в папку `circleci-lab`.
2. Создать на GitHub ПУБЛИЧНЫЙ репозиторий `circleci-lab` (без README).
3. В папке проекта выполнить (git уже инициализирован, ветка main):
       git remote add origin https://github.com/ВАШ-ЛОГИН/circleci-lab.git
       git push -u origin main
4. Зайти на https://circleci.com через GitHub -> Projects -> circleci-lab ->
   Set Up Project -> "Use existing config" / добавить файл вручную -> Let's go.
5. Пайплайн запустится сам (config.yml уже в репозитории). Должно быть
   два зелёных job: test и lint (идут параллельно).
6. Сделать скриншоты: workflow Success, лог "Install dependencies",
   лог "Run tests" (1 passed), лог "black --check".
7. Для Задания 1 отдельно: можно временно подставить config_task1.yml
   в .circleci/config.yml и сделать скриншот с одним job.

# Ответы на контрольные вопросы

1. CI/CD — практики и инструменты автоматизации сборки, тестирования и
   доставки ПО. Нужен, чтобы сокращать время до релиза, рано находить
   ошибки и делать процессы воспроизводимыми.
2. YAML (файл .circleci/config.yml).
3. jobs — описание отдельных заданий: у каждого есть имя, executor
   (например, Docker-образ) и список steps.
4. Раздельные шаги дают понятные логи (видно, что упало — установка или
   тесты), позволяют кэшировать зависимости и не гонять установку заново.
5. Через OAuth-приложение/GitHub App: при входе через GitHub вы даёте
   CircleCI права; для чекаута он использует deploy key или токен
   пользователя, а webhooks сообщают о push.
6. Да: через CircleCI CLI (`circleci local execute`) можно запускать
   отдельные job локально в Docker; workflows целиком локально не
   запускаются.
