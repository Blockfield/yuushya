---
schema_version: 1
repository: Blockfield/yuushya
version: bf6
previous_version: bf5
date: 2026-12-11
kind: mod
backfilled: false
---

# Blockfield/yuushya bf6

## Кратко

Yuushya bf6 убирает обходной ASM-патч `ride_entity` (`EntityType.Builder.build(String)` ->
`build()` без id): пропуском ванильного DataFixer-поиска для модовых id теперь
занимается общий миксин Blockfield (`EntityTypeBuilderMixin`, `blockfield#646`),
поэтому класс `com/yuushya/registries/YuushyaRegistries.class` в кандидате
идентичен апстриму. Апстрим тот же (Yuushya 2.3.0).

## Для игроков

Ничего не меняется: сущность `ride_entity` регистрируется реестром с тем же id,
строки `ERROR "No data fixer registered"` в логе сервера пропадают за счёт
общего миксина пака. Остальные модели, текстуры и поведение идентичны bf5.

## Технические изменения

- `scripts/PatchYuushya.java`, `scripts/patch.py`, `tests/YuushyaPatchChecks.java`,
  `tests/test_patch.py`, `README.md`: удалён шаг `fixEntityDataFixers` и его
  фикстуры/документация — `YuushyaRegistries` больше не трансформируется
  (fail-closed контроль дрейфа апстрима для этого класса снят, остальные шаги
  без изменений).
- Сборка пишет `files/mods/yuushya-1.21.0-fabric-2.3.0-bf6.jar`, каноническая
  контрольная сумма записана в `BUILD-SHA256SUMS` и `SHA256SUMS`.

## Обновлённые компоненты

Upstream остаётся Yuushya 2.3.0 для Fabric 1.21.1. По сравнению с bf5 из сборки
исключён только ASM-шаг `ride_entity`; ASM-патчи (`Yuushya`,
`YuushyaBlockFactory$3`), починки ресурсов и коллизии высоких дверей совпадают
с bf5.

## Совместимость и необходимые действия

Мод имеет `side = "both"`: после публикации новый URL и SHA-512 должны быть закреплены на клиенте и сервере одновременно; обновление пина — отдельным PR в `Blockfield/blockfield`.

## Известные проблемы

Нет.

## Источники и ограничения полноты

- Проверено `just check`, `just build` и `just verify` (детерминированная сборка).
