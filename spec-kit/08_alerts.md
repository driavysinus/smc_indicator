# Модуль 08 — Alerts

Ссылка: §6.3.

## Цель
Публиковать alertcondition / alert() на ключевых событиях SMC.

## События
| Код            | Триггер                                  | Источник |
|----------------|------------------------------------------|----------|
| FVG_BULL_NEW   | Новый бычий FVG                          | 03 |
| FVG_BEAR_NEW   | Новый медвежий FVG                       | 03 |
| FVG_HALF       | FVG заполнен на 50%                      | 03 |
| FVG_FULL       | FVG полностью заполнен                   | 03 |
| OB_BULL_NEW    | Новый бычий OB                           | 04 |
| OB_BEAR_NEW    | Новый медвежий OB                        | 04 |
| OB_RETEST      | Цена вошла в активный OB                 | 04 |
| OB_BROKEN      | OB пробит (→ Breaker)                    | 04 |
| BRK_NEW        | Сформирован Breaker                      | 05 |
| BRK_RETEST     | Ретест Breaker                           | 05 |
| BOS_UP/DOWN    | Break of Structure                       | 01 |
| SSL_SWEPT      | Снятие sell-side ликвидности             | 02 |
| BSL_SWEPT      | Снятие buy-side ликвидности              | 02 |

## Inputs
- `alert_fvg`, `alert_ob`, `alert_breaker`, `alert_bos`, `alert_liquidity` (bool)
- `alert_msg_suffix` (string, "") — добавлять к сообщению (тикер/ТФ автоматически через `{{ticker}}`/`{{interval}}`)

## Реализация
Предпочтительно `alertcondition(cond, title, message)` для всех событий — пользователь выбирает в диалоге TV.
Дополнительно `alert(msg, alert.freq_once_per_bar_close)` для динамических сообщений с ценами.

Формат сообщения:
```
{{ticker}} {{interval}} | <EVENT> | price={{close}} | zone=<top>..<bot>
```

## Критерии приёмки
- [ ] Каждое событие стреляет **только один раз** за бар (`alert.freq_once_per_bar_close`).
- [ ] Toggle-флаги отключают соответствующие группы.
- [ ] Сообщения содержат границы зоны.

## Тест-кейсы
1. Создание нового FVG → одно срабатывание `FVG_*_NEW`, не повторяется.
2. `alert_fvg=false` → никаких FVG-alert'ов.
