# Архитектура

Основной поток разработки:

```text
Требования → маршрут → задача и выполнение → независимая проверка
→ пакет для PR → внешний Trust CI → разрешённое решение о merge
→ отдельно разрешённая доставка и наблюдение
```

| Слой | Где находится | Ответственность |
| --- | --- | --- |
| Маршрутизация и инженерный процесс | [`.grok-stack/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/.grok-stack), [`scripts/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/scripts), [`.agents/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/.agents) | Выбор профиля, агентов, единственного исполнителя, проверок и локальных свидетельств. |
| Намерение, архитектура и правила | [`engineering/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/engineering), [`architecture/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/architecture), [`governance/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/governance) | Проверяемые требования, связи компонентов, ограничения и контролируемые изменения правил. |
| M4–M8 | [`factory/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/factory) | Постоянные задачи и запуски, leases/fences, бюджеты, границы выполнения, независимая оценка, shadow-пакеты и рекомендации автономности. |
| M9 | [`delivery/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/delivery) | Модели staged delivery, проверок среды и восстановления; эксплуатационная активация учитывается отдельно. |
| Внешняя merge-проверка | [`trust-ci/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/trust-ci) | Проверка точного SHA, внешнего holdout и подписанных разрешений; аттестация и App-owned Check Run. |
| Ограниченный пилот | [`pilot/`](https://github.com/Dimkox/adaptive-grok-build-pro/tree/64378d28c7b78cace463d96470c1898294b8f196/pilot) | Раздельные фазы подготовки и публикации предложения с постоянным учётом неоднозначных результатов операций. |

Factory использует собственную схему PostgreSQL и ограниченные локальные интерфейсы. Пилот имеет отдельное локальное состояние. Это разные области ответственности; импорт исторического отчёта не изменяет их полномочия. Устройство компонентов описано в [factory README](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/factory/README.md) и [runbook пилота](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/engineering/runbooks/design-partner-pilot-v2.0.15.md).

**Merge разрешает независимый контур Trust CI.** Требуется App-owned проверка `adaptive-trust-ci/verified@<policy-sha12>` для точного PR head и необходимые внешние подписанные scopes. Локальные тесты, отзывы агентов, grants и файлы PR остаются доказательствами процесса. Они не могут изменять развёрнутую политику, holdout, ключи или правила защищённой ветки.

Подробности: [границы доверия](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/trust-ci/README.md), [каноническая модель системы](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/architecture/system.yaml), [полная карта компонентов](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/README.md).
