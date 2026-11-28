# Seat Monitor

Рабочий мониторинг мест через GitHub Actions, Node.js 22, Playwright 1.58.2 и защищённый PHP API с MySQL. Не публиковать ключи, закрытые адреса, реквизиты БД и списки целей.

## Эксплуатация
Администратор сайта открывает «Импорт месячной афиши», выбирает все будущие месяцы или нужный период и нажимает «Загрузить афишу QuickTickets». Модуль уже существует; повторно не разрабатывать. Опубликованные будущие сеансы с подходящими ссылками автоматически получаются через GET API. Monitor All проверяет места и отправляет результаты POST. Настройки GitHub при добавлении афиши менять не нужно. Отображение мест на сайте реализовано по подтверждению владельца.

## Запуски
Actions: Diagnostics, Check API, Test Write, Monitor All. Последний работает по расписанию и вручную. Test Write и Monitor All записывают данные. Секреты MONITOR_API_URL, MONITOR_API_KEY, MONITOR_TARGETS_JSON. Локальная диагностика: npm install; npx playwright install chromium; npm run diagnose (цели через окружение).

## Документы
- [Контекст](PROJECT_CONTEXT.md)
- [База данных](DATABASE.md)
- [API](API_ROUTES.md)
- [Функционал](FEATURES.md)
- [Расписание](SCHEDULE.md)
- [История](CHANGELOG.md)
