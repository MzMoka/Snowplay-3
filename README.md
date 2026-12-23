# Snow Simulator Festive (Fabric 1.21.1) — v5 Fixed

Готовый к сборке проект мода для Minecraft **1.21.1 (Fabric)**.
В версии **v5** исправлены критические ошибки компиляции, которые ломали сборку в v4:
1. `networking.v2` → `networking.v1` и `keybinding.v2` → `keybinding.v1` (актуальные пакеты Fabric API 1.21.1).
2. `fabric.mod.json` перенесён в `src/main/resources/fabric.mod.json`.
3. `Blocks.PACKED_SNOW` заменён на существующий `Blocks.PACKED_ICE`.
4. Включены все 7 PNG-текстур в `src/main/resources/assets/snowsim/textures/item/`.
5. Клавиша `U` реально открывает `UpgradesHudScreen`, а сервер сохраняет состояние игрока и списывает баланс.
