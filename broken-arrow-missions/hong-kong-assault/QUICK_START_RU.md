# БЫСТРЫЙ СТАРТ — Операция "Тайфун"

> 10-15 минут в редакторе. Делай по порядку.

---

## 1. ОТКРОЙ РЕДАКТОР
- Play → Scenario Editor → выбери карту **Liepaja** → Edit

## 2. НАСТРОЙ КОМАНДЫ (Team Management)
| Параметр | Alpha (Игрок) | Bravo (AI враг) |
|---|---|---|
| Нация | Россия | США |
| Слоты | 1 (Player) | 1 (Mandatory AI) |
| Деньги | 0 | 0 |

## 3. РАССТАВЬ ЮНИТЫ НА КАРТЕ

### Юниты игрока (Alpha) — ставь на ЮЖНОМ берегу у порта:
| Юнит | Кол-во |
|---|---|
| Morskaya Pekhota | 3 |
| BMP-3F | 2 |
| BT-3F | 2 |

### Юниты врага (Bravo) — ставь по всей карте:

**Порт (юг):**
| Юнит | Кол-во |
|---|---|
| Marines | 2 |
| Humvee RWS | 2 |

**Перекрёсток (центр):**
| Юнит | Кол-во |
|---|---|
| M1A1 Abrams | 1 |
| M2A2 Bradley | 2 |
| Mech. Riflemen | 2 |

**Город (центр-север, В ЗДАНИЯХ через вейпоинт):**
| Юнит | Кол-во |
|---|---|
| Marine Raiders | 2 |
| Marines | 2 |
| Javelin Team | 2 |
| Patriot PAC-2 | 1 |

**Штаб (север):**
| Юнит | Кол-во |
|---|---|
| M1A2 SEP | 2 |
| M2A3 Bradley | 2 |
| Airborne (Rangers) | 2 |
| SLAMRAAM | 1 |
| M109A6 Paladin | 1 |

## 4. ПОСТАВЬ ОБЪЕКТИВЫ (цели)

Поставь 4 зоны захвата:
1. **ALPHA** — порт (юг)
2. **BRAVO** — перекрёсток (центр)
3. **CHARLIE** — площадь в городе (центр-север)
4. **DELTA** — здание штаба (север)

## 5. СОЗДАЙ СКРИПТ (Script Editor)

Открой Script Editor (кнопка сверху). Собери цепочку модулей:

### Цепочка 1 — СТАРТ:
```
[Story Dialogue: "Начинаем высадку. Захватить порт!"]
→ [Pause: 3 сек]
→ [Add Objective: ALPHA — "Захватить порт"]
```

### Цепочка 2 — ПОСЛЕ ЗАХВАТА ПОРТА:
```
[Wait: Objective ALPHA completed]
→ [Story Dialogue: "Порт наш! Выдвигаемся к перекрёстку!"]
→ [Spawn Multiple Units: VDV DSh ×2, BMD-4M ×2, Mi-8MTV-5 ×2 (Alpha, юг)]
→ [Spawn Multiple Units: M1A1 ×2, Bradley ×2, Mech Riflemen ×2 (Bravo, восток)] ← КОНТРАТАКА 1
→ [Add Objective: BRAVO — "Захватить перекрёсток"]
```

### Цепочка 3 — ПОСЛЕ ЗАХВАТА ПЕРЕКРЁСТКА:
```
[Wait: Objective BRAVO completed]
→ [Story Dialogue: "Впереди город. Уничтожить ПВО и захватить площадь!"]
→ [Spawn Multiple Units: T-90 ×2, Motostrelki ×3, Ka-52 ×1 (Alpha, юг)]
→ [Spawn Multiple Units: AH-64D ×2, AH-1Z ×1, UH-60 + Airborne (Bravo, север)] ← КОНТРАТАКА 2
→ [Add Objective: CHARLIE — "Уничтожить Patriot и захватить площадь"]
```

### Цепочка 4 — ПОСЛЕ ЗАХВАТА ПЛОЩАДИ:
```
[Wait: Objective CHARLIE completed]
→ [Story Dialogue: "Последний рывок! Захватить штаб!"]
→ [Spawn Multiple Units: T-90M ×2, BMPT Terminator ×1, TOS-1 ×1, Su-34 ×1 (Alpha, юг)]
→ [Spawn Multiple Units: M1A2 SEP ×3, Bradley ×2, F/A-18C ×1 (Bravo, север)] ← КОНТРАТАКА 3
→ [Add Objective: DELTA — "Захватить штаб"]
```

### Цепочка 5 — ФИНАЛ:
```
[Wait: Objective DELTA completed]
→ [Story Dialogue: "Удерживайте позицию! Враг идёт в полную контратаку!"]
→ [Spawn Multiple Units: T-14 Armata ×1, S-300V4 ×1, Su-57 ×1 (Alpha, центр)]
→ [Spawn Multiple Units: M1A2 SEP v3 ×2, Bradley ×3, AH-64D ×2, F-15E ×1 (Bravo, все стороны)] ← КОНТРАТАКА 4
→ [Pause: 300 сек (5 мин)]
→ [Win Condition: Alpha wins]
```

### Цепочка 6 — ПРОИГРЫШ:
```
[Trigger: Все юниты Alpha уничтожены]
→ [Lose Condition: Alpha loses]
```

## 6. ПЕХОТА В ЗДАНИЯХ

Для каждого пехотного юнита врага в городе:
1. Поставь юнит рядом со зданием
2. Поставь **Waypoint** внутрь здания
3. В скрипте: `[Follow Waypoint]` для этого юнита

## 7. ТЕСТИРУЙ

Нажми **Test** (кнопка сверху) → проверь что всё работает → поправь если надо → **Save**

---

**Готово!** Полная версия с деталями: `MISSION_DESIGN_RU.md`
