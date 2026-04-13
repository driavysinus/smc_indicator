# Модуль 04 — Order Block

Ссылка: §3.

## Цель
Находить ОБ — свечу, после которой произошёл импульсный разворот со снятием ликвидности, опционально подтверждённый FVG и/или BOS.

## Inputs
- `ob_show`, `ob_bull_color`, `ob_bear_color`, `ob_transparency`
- `ob_show_50pct`, `ob_max_boxes`, `ob_hide_broken`
- `ob_require_fvg` (bool, false)
- `ob_require_bos` (bool, false)
- `ob_swing_length` (int, 5) — для пивотов SSL/BSL
- `ob_lookback` (int, 20) — сколько свечей назад искать кандидата

## Зависимости
- Модуль 01 (swings, BOS, last_swing_high/low)
- Модуль 02 (sweep events)
- Модуль 03 (`f_active_fvgs`)

## Алгоритм (Бычий ОБ)
1. **Trigger:** событие `SSL swept` из модуля 02 (цена обновила значимый лоу и вернулась).
2. **Поиск кандидата:** двигаясь назад от текущего бара до `ob_lookback`:
   - Найти **последнюю медвежью свечу** (`close < open`) перед серией бычьих, чей максимум перекрыт (`close_current > high_of_candidate`).
3. **Подтверждения (AND, если включены):**
   - `ob_require_fvg`: существует bull FVG с `start_bar > candidate_bar` (в окне `ob_lookback`).
   - `ob_require_bos`: событие `BOS up` произошло после candidate_bar.
4. **Зона:** `top = high[candidate]`, `bot = low[candidate]` (с тенями).
5. Push в `obs` с лимитом `ob_max_boxes`.

## Алгоритм (Медвежий ОБ)
Зеркально: trigger = BSL swept, кандидат = последняя бычья свеча, подтверждения — bear FVG + BOS down.

## Жизненный цикл
- `active` → `tested`, когда цена входит в зону первый раз (bull: `low <= top && high >= bot`).
- `active|tested` → `broken`:
  - bull OB пробит: `close < bot`
  - bear OB пробит: `close > top`
- При `broken` → сигнал модулю 05 (кандидат в Breaker). Удалить box только если `ob_hide_broken`.

## Exports
- `f_active_obs(side)` — для Breaker и InfoTable
- Событие `ob_broken(zone)` → в массив `broken_obs_queue` для модуля 05

## Визуализация
- `box.new(start_bar, bar_index, top, bot, bgcolor)` — продлевается до `broken`.
- Линия 50% (пунктир) если `ob_show_50pct`.
- Метка "OB↑"/"OB↓".

## Критерии приёмки
- [ ] ОБ не создаётся без события sweep.
- [ ] При `ob_require_fvg=true` ОБ без сопутствующего FVG не появляется.
- [ ] `tested` фиксируется один раз, не циклически.
- [ ] Пробитый ОБ корректно передаётся в очередь Breaker.

## Тест-кейсы
1. Downtrend → sweep SSL → медвежья свеча, за ней бычий импульс с FVG и BOS up → bull OB на этой медвежьей свече.
2. Тот же кейс, но `ob_require_bos=true` и BOS не произошёл → ОБ НЕ создаётся.
3. Созданный bull OB, цена закрылась ниже `bot` → статус=broken, событие в очередь.
