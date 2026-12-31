# WaylandCraft native mod for Horizon — status / статус

[English](#english) | [Русский](#русский)

## Русский

**Это не готовый мод.** Каркас нативного мода для Horizon (`wlc_horizon_native`) сгенерирован и **компилируется** (`cargo check`, Rust 1.95, SDK `2b77287`) — см. `cargo-check.log`. Файл `.hmod` не получен: нативные моды Horizon требуют сборки через лаунчер командой `horizon-launcher native-build ... --trust-native-code` с реальным инстансом игры, которого нет. Текущий хук — тестовое приветствие, **это не порт композитора WaylandCraft**.

## English

**Not a finished mod.** The Horizon native mod scaffold (`wlc_horizon_native`) was generated and **compiles** with `cargo check` (Rust 1.95, SDK `2b77287`); log in `cargo-check.log`. No `.hmod` was produced: Horizon native mods require the launcher's `horizon-launcher native-build ... --trust-native-code` with a real game instance, which is unavailable. The current hook is a test greeting, **not the WaylandCraft compositor port**.
