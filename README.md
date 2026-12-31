# Horizon mods / моды для Horizon

[English](#english) | [Русский](#русский)

## Русский

Моды для [Horizon](https://github.com/horizon-rust/horizon) — Rust-клиента Minecraft 26.3 (`.hmod`, не Fabric). **Это не композитор Waylandcraft**: порт композитора на API Horizon (`horizon-mixins`) не выполнен.

### Что внутри

| Мод | Тип | Что делает | Статус |
|---|---|---|---|
| `glowing_blocks` | контент-мод (`data/` + `assets/`, без кода) | добавляет блок `glowing_amethyst` (лёгкий камень, кирка, рецепт) | ✅ собран `cargo-horizon-mod`, лаунчер не нужен |
| `wlc_wasm` | Rust/wasm-мод (`src/` → `mod.wasm`) | хук `player_logged_in` — приветствует игрока при входе | ✅ собран `cargo-horizon-mod build --wasm` (Rust 1.99.1, SDK `2b77287`); **тестовый мод, не композитор** |
| `wlc_horizon_native` | каркас нативного Rust-мода (`native-mod-wlc/`) | заглушка-приветствие | ⚠️ только `cargo check`; `.hmod` не собран — нужен `horizon-launcher native-build` с инстансом игры |

### Скачать

🎄 **Новогодний релиз 2027** — [оба мода одним релизом](https://github.com/AmazingCoderA/horizon-mods/releases/tag/newyear-2027).

**glowing_blocks 0.1.0 (MC 26.3)** — [![Download .hmod](https://img.shields.io/badge/DOWNLOAD-HMOD-2ea44f)](https://github.com/AmazingCoderA/horizon-mods/releases/download/v0.1.0%2Bmc26.3/glowing_blocks-0.1.0%2Bmc26.3.hmod)

**wlc_wasm 0.1.0 (MC 26.3)** — [![Download .hmod](https://img.shields.io/badge/DOWNLOAD-HMOD-2ea44f)](https://github.com/AmazingCoderA/horizon-mods/releases/download/v0.1.0-wasm-mc26.3/wlc_wasm-0.1.0%2Bmc26.3.hmod)

Установка: положить `.hmod` в папку игры `horizon-mods/` и добавить в `horizon-mods.txt`:
- для `glowing_blocks`: `mod.glowing_blocks:true`;
- для `wlc_wasm`: `mod.wlc_wasm:true`.

Хэши — в [`CHECKSUMS.md`](CHECKSUMS.md). Исходники — `wasm-mod-wlc/`, `native-mod-wlc/`, `assets/`, `data/`.

### Атрибуция

Основано на шаблоне [horizon-rust/horizon-native-mod-template](https://github.com/horizon-rust/horizon-native-mod-template) и генераторе контент-модов Horizon. Авторство — **Horizon Team** (Ludovic Marie и контрибьюторы). Лицензия MIT (`LICENSE`). **Раскрытие LLM:** исходники, сборка и документация подготовлены с помощью LLM (агент OpenCode). Это не официальный продукт Mojang/Microsoft.

## English

Mods for [Horizon](https://github.com/horizon-rust/horizon), the Rust rewrite of Minecraft Java 26.3 (`.hmod`, not Fabric). **This is not the WaylandCraft compositor**: the compositor port to Horizon's `horizon-mixins` API has not been done.

### Contents

| Mod | Type | What it does | Status |
|---|---|---|---|
| `glowing_blocks` | content mod (`data/` + `assets/`, no code) | adds a `glowing_amethyst` block (light source, pickaxe-mineable, recipe) | ✅ built with `cargo-horizon-mod`, no launcher required |
| `wlc_wasm` | Rust/wasm mod (`src/` → `mod.wasm`) | `player_logged_in` hook — greets the player on join | ✅ built with `cargo-horizon-mod build --wasm` (Rust 1.99.1, SDK `2b77287`); **test mod, not the compositor** |
| `wlc_horizon_native` | native Rust mod scaffold (`native-mod-wlc/`) | greeting stub | ⚠️ `cargo check` only; no `.hmod` — needs `horizon-launcher native-build` with a game instance |

### Download

🎄 **New Year 2027 release** — [both mods in one release](https://github.com/AmazingCoderA/horizon-mods/releases/tag/newyear-2027).

**glowing_blocks 0.1.0 (MC 26.3)** — [![Download .hmod](https://img.shields.io/badge/DOWNLOAD-HMOD-2ea44f)](https://github.com/AmazingCoderA/horizon-mods/releases/download/v0.1.0%2Bmc26.3/glowing_blocks-0.1.0%2Bmc26.3.hmod)

**wlc_wasm 0.1.0 (MC 26.3)** — [![Download .hmod](https://img.shields.io/badge/DOWNLOAD-HMOD-2ea44f)](https://github.com/AmazingCoderA/horizon-mods/releases/download/v0.1.0-wasm-mc26.3/wlc_wasm-0.1.0%2Bmc26.3.hmod)

Install: copy the `.hmod` into the game folder's `horizon-mods/` and add to `horizon-mods.txt`:
- `glowing_blocks`: `mod.glowing_blocks:true`;
- `wlc_wasm`: `mod.wlc_wasm:true`.

Hashes: [`CHECKSUMS.md`](CHECKSUMS.md). Sources: `wasm-mod-wlc/`, `native-mod-wlc/`, `assets/`, `data/`.

### Attribution

Based on [horizon-rust/horizon-native-mod-template](https://github.com/horizon-rust/horizon-native-mod-template) and Horizon's content-mod generator. Credit to the **Horizon Team** (Ludovic Marie and contributors). MIT license (`LICENSE`). **LLM disclosure:** sources, build and documentation were prepared with LLM assistance (OpenCode agent). Not an official Mojang/Microsoft product.
