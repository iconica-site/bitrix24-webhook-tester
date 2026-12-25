# Bitrix24 Webhook Tester

**Offline JSON preflight for lead integrations** • локальная предварительная проверка JSON заявки.

Open `index.html` in a browser. No server, dependencies, accounts, telemetry or API calls required. The tool never transmits input. Use synthetic data rather than real customer records, secrets or webhook URLs.

## Русский

Проверяйте структуру JSON перед настройкой передачи заявок в CRM. Инструмент принимает объект полей или объект с ключом `fields`. Тестовый шаблон требует `TITLE` и минимум один корректный телефон или email. Проверяются массивы `PHONE`/`EMAIL`, строки основных полей и совпадения телефонов/email с тестовой историей. Есть примеры корректной заявки, ошибки и возможного дубля.

1. Откройте `index.html` в браузере.
2. Вставьте тестовый JSON. При необходимости добавьте массив тестовых контактов.
3. Нажмите «Проверить JSON».
4. Просмотрите замечания и нормализованные известные поля.

Сверка контактов учитывает цифры телефона и регистр email, но не является полноценной проверкой дублей (например, она не преобразует национальные префиксы в международные). Поля, неизвестные этому инструменту, исключаются из предпросмотра с предупреждением. EMAIL проверяется только упрощённым синтаксическим правилом, без подтверждения доставляемости. Не отправляйте предпросмотр напрямую без согласования полей.

Это независимый локальный тестер, а не официальный сервис Bitrix24. Он не проверяет права, вебхук, доступность CRM, фактические обязательные поля и пользовательские поля конкретного портала. Не создаёт лиды и сделки. Для проверки интеграции нужен отдельный стенд и реальный тест по согласованному сценарию.

[Внедрение Битрикс24 от ICONICA](https://iconica.site/services/bazovoe-vnedrenie-bitriks24/)

## English

The test schema accepts an object of fields or a `{"fields": …}` wrapper. It checks a title, the shape of phone/email arrays, basic contact formats, optional strings and possible contact matches against synthetic history. Select one of the three sample scenarios, edit the JSON or accept the synthetic defaults, and inspect the findings and normalized known fields.

The tool does not contact Bitrix24, validate a live webhook or prove that a portal will accept the payload. Its local template is not a universal Bitrix24 API schema. Exact contact matches are only candidates for duplicate review; phone comparisons ignore punctuation but do not infer country codes. Email syntax check is deliberately simple and cannot validate deliverability. Unknown and custom fields are reported and omitted from the preview.

No network access is needed. For real integration work, confirm field requirements and permissions with your own test portal and official documentation.

## Tests

Run `node test.cjs` with Node.js 18 or newer. There are no package dependencies. The tests use only synthetic data and the same validator embedded in the HTML.

## License

MIT. See LICENSE.
