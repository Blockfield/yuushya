---
schema_version: 1
repository: Blockfield/yuushya
version: bf5
previous_version: bf4
date: 2026-12-07
kind: mod
backfilled: false
---

# Blockfield/yuushya bf5

## Кратко

Yuushya bf5 исправляет коллизию нижней половины всех 6 высоких дверей (`*_tall_door`): в апстримных `data/yuushya/collision/*_tall_door.json` для пустой модели `half=lower` стоял полный куб `[0..16]^3` даже при `open=true`, из-за чего открытые высокие двери (например, входы здания G на Бахмуте) полностью блокировали проход. Теперь `half=lower` зеркалирует тонкую створку `half=upper` по X/Z на высоте `y=[0..16]`. Апстрим тот же (Yuushya 2.3.0).

## Для игроков

Открытые высокие двери Yuushya (`oak`, `acacia`, `birch`, `dark_oak`, `iron`, `jungle`) больше не упирают игрока в невидимую стену — через открытый проём можно свободно проходить и стрелять, а закрытые створки сохраняют точную толщину двери. Остальные модели, текстуры и поведение идентичны bf4.

## Технические изменения

- `scripts/patch.py`: добавлен шаг `fix_tall_door_lower_collision` для всех 6 `data/yuushya/collision/*_tall_door.json` — проверяет наличие апстримного куба `[0,0,0]..[16,16,16]` на всех 16 состояниях `half=lower` и заменяет его на горизонтальный контур `[x0,0,z0]..[x1,16,z1]` из парного `half=upper` (fail-closed при изменении апстрима или повторном запуске).
- `tests/test_patch.py`: добавлен `TallDoorCollisionChecks` — проверка всех 6 апстримных файлов `*_tall_door.json`, запрет повторного применения и отказ при отсутствии парного `half=upper`.
- Сборка пишет `files/mods/yuushya-1.21.0-fabric-2.3.0-bf5.jar`, каноническая контрольная сумма записана в `BUILD-SHA256SUMS` и `SHA256SUMS`.

## Обновлённые компоненты

Upstream остаётся Yuushya 2.3.0 для Fabric 1.21.1. По сравнению с bf4 изменены только 6 JSON-файлов коллизий `data/yuushya/collision/*_tall_door.json`; ASM-патчи (`Yuushya`, `YuushyaBlockFactory$3`, `YuushyaRegistries`) и починки ресурсов совпадают с bf4.

## Совместимость и необходимые действия

Мод имеет `side = "both"`: после публикации новый URL и SHA-512 должны быть закреплены на клиенте и сервере одновременно; обновление пина — отдельным PR в `Blockfield/blockfield`.

## Известные проблемы

Нет.

## Источники и ограничения полноты

- Проверено локальным `just check`, `just build` и `just verify` (детерминированная контрольная сумма `cd51baf3…`).
- Проверено вживую на Boat-стенде (клиент + выделенный сервер) на карте Бахмут (`yuushya:oak_tall_door` в здании G, проход до/после фикса).
