# Модуль 07 — Visualization

## Цель
Единые правила отрисовки всех элементов индикатора. Получает данные от Zone Manager и Market Structure.

## Элементы
| Объект | Источник | Pine API |
|--------|----------|----------|
| Зона FVG/OB/BRK | Zone Manager | `box.new` |
| 50%-линия зоны | Zone Manager | `line.new` (пунктир) |
| Метка зоны ("OB↑", "BRK", …) | Zone Manager | `label.new` |
| Свинги HH/HL/LH/LL | Module 01 | `label.new` small |
| BOS/MBOS | Module 01 | `line.new` + label "BOS" |
| EQH/EQL, sweep | Module 02 | `line.new` + label |

## Цветовая схема (по умолчанию)
| Элемент          | Цвет         |
|------------------|--------------|
| Bull FVG         | #00E676 85%  |
| Bear FVG         | #FF5252 85%  |
| Bull OB          | #2196F3 80%  |
| Bear OB          | #F44336 80%  |
| Bull Breaker     | #00BCD4 80%  |
| Bear Breaker     | #9C27B0 80%  |
| Structure lines  | #B0BEC5      |
| BOS              | #FFC107      |
| Liquidity        | #E0E0E0 dash |

## Z-order (порядок создания = порядок слоёв)
1. Structure lines
2. Liquidity
3. FVG
4. OB
5. Breaker
6. Labels

## Правила лейблов
- Лейбл привязан к `start_bar + 1`, `style=label.style_label_left`, `size=size.tiny`.
- При превышении лимита 500 label'ов — удалять самый старый.

## Критерии приёмки
- [ ] Цвета и прозрачности берутся из settings (09), не захардкожены.
- [ ] При `*_show=false` модуль не создаёт графику соответствующего типа.
- [ ] Labels не дублируются при перерисовке (idempotent per zone.id).

## Тест-кейсы
1. Toggle `fvg_show=false` → на графике ни одного FVG box'а.
2. Смена `ob_bull_color` сразу применяется к активным зонам (пересоздать стиль при смене цвета либо использовать `box.set_bgcolor`).
