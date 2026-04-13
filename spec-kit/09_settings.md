# Модуль 09 — Settings / Inputs UI

Ссылка: §7.

## Цель
Собрать все `input.*` в один блок в начале скрипта, сгруппированные через `group=` и `inline=`.

## Группы (в порядке отображения)
1. **General** — `overlay` уже в `indicator()`, вспомогательные общие опции.
2. **Market Structure** — swing_length, show_structure, show_bos, show_eqhl, internal_swing_length.
3. **Liquidity** — show_liquidity, eq_tolerance_atr, liq_lookback.
4. **FVG** — fvg_show, colors, transparency, midline, hide_filled, max, min_size_atr.
5. **Order Block** — ob_show, colors, transparency, show_50pct, require_fvg, require_bos, swing_length, lookback, max, hide_broken.
6. **Breaker Block** — brk_show, colors, transparency, show_retest, max, hide_retested.
7. **MTF** — enabled, timeframes (см. модуль 10).
8. **Info Table** — enabled, position, text size.
9. **Alerts** — все `alert_*` флаги.

## Правила
- Каждый input — с `group=GRP_XXX` константой (объявить в модуле 00 или здесь).
- Связанные опции через `inline=` для экономии места (цвет + прозрачность в одной строке).
- `tooltip=` для неочевидных параметров (require_fvg, eq_tolerance_atr, min_size_atr).
- Диапазоны через `minval`/`maxval`.

## Пример структуры
```pine
GRP_FVG = "FVG (Imbalance)"
fvg_show       = input.bool (true,   "Show FVG", group=GRP_FVG)
fvg_bull_color = input.color(#00E676, "Bull", inline="fvg1", group=GRP_FVG)
fvg_bear_color = input.color(#FF5252, "Bear", inline="fvg1", group=GRP_FVG)
fvg_transparency = input.int(85, "Transparency", 0, 100, group=GRP_FVG)
...
```

## Критерии приёмки
- [ ] Все inputs собраны вверху файла, ни один модуль не объявляет input напрямую.
- [ ] Порядок групп = порядок в UI настроек.
- [ ] Все boolean-флаги имеют tooltip там, где поведение неочевидно.
- [ ] Файл компилируется, input'ов ≤ лимита Pine (≈ нет жёсткого лимита, но держать < 60).
