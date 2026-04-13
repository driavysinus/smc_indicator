# Модуль 03 — FVG (Fair Value Gap / Имбаланс)

Ссылка: §2.

## Цель
Детектить бычьи/медвежьи FVG по трёхсвечной модели, отслеживать 50% и 100% fill.

## Inputs
- `fvg_show`, `fvg_bull_color`, `fvg_bear_color`, `fvg_transparency`
- `fvg_show_midline`, `fvg_hide_filled`, `fvg_max_boxes`
- `fvg_min_size_atr` (float, 0.0) — мин. размер в долях ATR (фильтр шума, 0 = off)

## Структура
Использует `Zone` из модуля 00 + доп. поле статуса: `"active" | "half" | "full"`.

## Алгоритм
1. **Детекция (на каждом закрытом баре):**
   ```
   bull = low[0] > high[2]
   bear = high[0] < low[2]
   ```
   При bull:
   ```
   top = low[0]; bot = high[2]
   if (top - bot) >= fvg_min_size_atr * atr
       create Zone{kind="FVG", side="bull", top, bot, start_bar=bar_index-2, end_bar=bar_index}
       push fvgs (с лимитом fvg_max_boxes)
   ```
   Зеркально bear.
2. **Fill tracking** (на каждом баре для всех активных FVG):
   - bull FVG: `mid = (top+bot)/2`
     - если `low <= mid` → status="half"
     - если `low <= bot` → status="full" (цена протестировала high свечи [2])
   - bear FVG зеркально: `high >= mid` → half; `high >= top` → full.
3. **Продление box:** `end_bar = bar_index`, пока статус ≠ "full" (или пока `fvg_hide_filled=false`).
4. **Exports:** `f_active_fvgs(side)` — для модуля 04 (OB требует FVG подтверждения).

## Визуализация
- `box.new(left=start_bar, right=bar_index, top, bottom, bgcolor=color.new(c, transparency))`
- 50%-линия: `line.new` пунктир (если `fvg_show_midline`).
- При full fill: удалить (если `fvg_hide_filled`) или перекрасить серым.

## Критерии приёмки
- [ ] Не создаются FVG размером 0.
- [ ] `fvg_min_size_atr` корректно фильтрует мелочь.
- [ ] Half → Full переход только один раз.
- [ ] Лимит `fvg_max_boxes` соблюдается, старые удаляются вместе с графикой.

## Тест-кейсы
1. Свечи high=10/low=15 [2], high=12/low=14 [1], high=16/low=11 [0] → bull FVG top=11 bot=10.
2. Последующий бар low=10.5 → half. Затем low=9.9 → full.
3. bear симметрично.
