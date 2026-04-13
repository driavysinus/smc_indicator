# Модуль 02 — Liquidity (SSL/BSL, EQH/EQL)

Ссылка: §5.2.

## Цель
Детектить пулы ликвидности (equal highs/lows) и события снятия (sweep).

## Inputs
- `show_eqhl` (bool, true)
- `show_liquidity` (bool, true)
- `eq_tolerance_atr` (float, 0.1) — допуск равенства в долях ATR(14)
- `liq_lookback` (int, 20) — сколько последних свингов смотреть

## Зависимости
Массив `swings` из модуля 01.

## Алгоритм
1. **EQH/EQL:** для каждого нового свинг-хая пройтись по последним `liq_lookback` свинг-хаям:
   ```
   if abs(new.price - old.price) <= eq_tolerance_atr * atr
       → пометить пару как EQH; сохранить уровень liq в массив liq_levels
   ```
   Зеркально для EQL.
2. **Sweep (снятие):**
   - BSL swept: `high > liq_level.price && close < liq_level.price` (шпилька сверху, закрытие ниже).
   - SSL swept: `low < liq_level.price && close > liq_level.price`.
   - После события — пометить уровень как `swept`, оставить на графике штрихом.
3. **Exports:**
   - `f_last_sweep()` → `"BSL"|"SSL"|""` (только на баре события)
   - `f_liq_levels()` → массив активных уровней

## Структуры
```
type Liq
    float price
    int   bar_from
    int   bar_to
    string side   // "BSL"|"SSL"
    bool  swept
    line  ln
var array<Liq> liq_levels
```

## Визуализация
- Активный EQH/EQL: пунктирная горизонталь между двумя свингами, метка "EQH"/"EQL".
- Swept: меняется стиль (solid → dotted) + метка "× sweep".

## Критерии приёмки
- [ ] EQH определяется на двух хаях в пределах допуска ATR.
- [ ] Swept фиксируется строго по правилу «шпилька + закрытие обратно».
- [ ] Уровень не пересоздаётся на каждом баре.

## Тест-кейсы
1. Два хая 100.00 и 100.05 при ATR=1.0, tol=0.1 → EQH (diff 0.05 ≤ 0.1).
2. Хай 100, next bar high=100.5, close=99.8 → BSL swept.
3. Хай 100, next bar high=100.5, close=100.2 → НЕ swept (не вернулась ниже).
