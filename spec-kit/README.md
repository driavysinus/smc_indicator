# SMC Indicator — Spec Kit

Пошаговая реализация индикатора Smart Money Concepts на Pine Script v5.
Каждый файл — самостоятельная спецификация модуля: цель, входы/выходы, структуры данных, алгоритм, зависимости, критерии приёмки, тест-кейсы.

## Порядок реализации

Строго снизу вверх — последующие модули используют API предыдущих.

| # | Модуль | Файл | Зависит от |
|---|--------|------|------------|
| 0 | Каркас индикатора, типы, утилиты | [00_core.md](00_core.md) | — |
| 1 | Market Structure (swings, HH/HL/LH/LL, BOS/MBOS) | [01_market_structure.md](01_market_structure.md) | 00 |
| 2 | Liquidity (SSL/BSL, EQH/EQL) | [02_liquidity.md](02_liquidity.md) | 01 |
| 3 | FVG (Fair Value Gap) | [03_fvg.md](03_fvg.md) | 00 |
| 4 | Order Block | [04_order_block.md](04_order_block.md) | 01, 02, 03 |
| 5 | Breaker Block | [05_breaker_block.md](05_breaker_block.md) | 04 |
| 6 | Zone Manager (жизненный цикл box/line) | [06_zone_manager.md](06_zone_manager.md) | 03–05 |
| 7 | Visualization | [07_visualization.md](07_visualization.md) | 06 |
| 8 | Alerts | [08_alerts.md](08_alerts.md) | 01–05 |
| 9 | Settings / Inputs UI | [09_settings.md](09_settings.md) | все |
| 10 | MTF (request.security) | [10_mtf.md](10_mtf.md) | 03–05 |
| 11 | Info Table | [11_info_table.md](11_info_table.md) | 01–05 |

## Definition of Done (для каждого модуля)

- [ ] Алгоритм реализован по псевдокоду спеки
- [ ] Inputs вынесены в UI-группу
- [ ] Зоны корректно создаются/удаляются (лимиты соблюдены)
- [ ] Компиляция Pine v5 без ошибок
- [ ] Проверено на тест-кейсах из спеки модуля
- [ ] Alerts (если применимо) срабатывают

Источник: [`../SMC_PineScript_Indicator_Spec.md`](../SMC_PineScript_Indicator_Spec.md).
