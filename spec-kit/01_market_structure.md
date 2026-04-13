# Модуль 01 — Market Structure

Ссылка на базовую спеку: §5.

## Цель
Определять свинги, классифицировать их как HH/HL/LH/LL, фиксировать BOS и MBOS.

## Inputs
- `swing_length` (int, default 5, min 2, max 50)
- `show_structure` (bool, true)
- `show_bos` (bool, true)
- `internal_swing_length` (int, default 2) — для MBOS

## Структуры
Использует `Swing` и массив `swings` из модуля 00. Доп. состояние:
```
var float last_sh = na, last_sl = na
var float prev_sh = na, prev_sl = na
var string trend = "none"   // "up"|"down"|"none"
```

## Алгоритм
1. **Swing detection** (на каждом баре):
   ```
   ph = ta.pivothigh(high, swing_length, swing_length)
   pl = ta.pivotlow (low , swing_length, swing_length)
   ```
   При `not na(ph)` → push Swing{bar=bar_index-swing_length, price=ph, is_high=true}.
2. **Классификация** относительно предыдущего свинга того же типа:
   - `ph > prev_sh` → "HH", иначе "LH"
   - `pl > prev_sl` → "HL", иначе "LL"
   - Обновить `prev_sh/prev_sl`.
3. **Тренд:**
   - `HH && HL` подряд → `trend = "up"`
   - `LL && LH` подряд → `trend = "down"`
4. **BOS:** `close > last_sh` при `trend=="up"` → BOS up; зеркально вниз.
5. **MBOS:** то же самое, но по внутренним свингам (`internal_swing_length`).
6. **Exports:** `f_last_swing_high()`, `f_last_swing_low()`, `f_trend()`, `f_bos_event()` (возвращает "up"|"down"|"").

## Визуализация (опц., если `show_structure`)
- `line.new` между последними двумя одноимёнными свингами.
- `label.new` с текстом "HH"/"HL"/"LH"/"LL".
- При BOS: горизонтальный `line` на уровне пробитого свинга + метка "BOS".

## Критерии приёмки
- [ ] Свинги появляются с задержкой `swing_length` баров (это норма).
- [ ] HH/HL/LH/LL корректны на эталонном графике (BTCUSDT 1H, последние 500 баров).
- [ ] BOS фиксируется только по `close`, не по `high/low`.
- [ ] Нет дубликатов BOS для одного и того же свинга.

## Тест-кейсы
1. Ряд `1,3,2,4,3,5` highs → HH, HH, HH.
2. Ряд `5,3,4,2,3,1` lows → LL, LL, LL, `trend="down"`.
3. После `trend=up` цена закрывается выше `last_sh` → событие BOS up ровно один раз.
