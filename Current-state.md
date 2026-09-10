# Текущее состояние

Срез: **10 сентября 2026 года**, публичный `main` на [64378d2](https://github.com/Dimkox/adaptive-grok-build-pro/commit/64378d28c7b78cace463d96470c1898294b8f196).

| Область | Подтверждённое состояние |
| --- | --- |
| Базовая реализация M0–M9 | Поставлена в репозиторий; [milestone №1 закрыт](https://github.com/Dimkox/adaptive-grok-build-pro/milestone/1). Это учёт поставленного кода. |
| Последний опубликованный релиз | [v2.0.15 — pre-pilot technical preview](https://github.com/Dimkox/adaptive-grok-build-pro/releases/tag/v2.0.15), опубликован 5 сентября 2026 года. |
| Исторический учёт результатов | [PR №32](https://github.com/Dimkox/adaptive-grok-build-pro/pull/32) слит 10 сентября: локальная обработка снимков истории с раздельным учётом PR, задач, приёмки и измерений. |
| M7.1 | Дизайн согласован, реализация в работе. [Milestone №2 открыт](https://github.com/Dimkox/adaptive-grok-build-pro/milestone/2); в указанный срез `main` изменение ещё не вошло. |
| M7.2, M8.1, M9.1, L3–L4, L5 | [Milestones №3–7 открыты](https://github.com/Dimkox/adaptive-grok-build-pro/milestones). Требуются отдельные результаты и доказательства. |

M7.1 добавляет постоянное хранение и lookup доказательств, предварительную проверку идентичности и актуальности, обработку повторов и восстановление после перезапуска. В согласованном объёме живые источники остаются недоступными; существующие блокировки V1 и потолок L2 сохраняются.

В поставленном [мосте M7 → M8](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/factory/src/adaptive_factory/m7_autonomy_bridge.py#L168) доступность приёмки и актуальности возвращает `false`. [Контракт автономности](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/factory/src/adaptive_factory/autonomy.py#L122) допускает уровни не выше L2. Наличие кода M8 или названия «L5 landing» само по себе не означает автоматическую приёмку, выкладку или эксплуатационную L5.

Исторические поля релиза и текущей работы в [PROJECT_STATE.json](https://github.com/Dimkox/adaptive-grok-build-pro/blob/64378d28c7b78cace463d96470c1898294b8f196/PROJECT_STATE.json) относятся к более раннему наблюдению. Для опубликованного релиза выше использованы GitHub Releases, для PR — его фактический merge. При следующем обновлении wiki нужно заново сверить эти ссылки и записать новый срез.

Дальше: [путь к L5](https://github.com/Dimkox/adaptive-grok-build-pro/wiki/Roadmap-to-L5), [как оценивать доказательства](https://github.com/Dimkox/adaptive-grok-build-pro/wiki/Evidence-and-case-studies).
