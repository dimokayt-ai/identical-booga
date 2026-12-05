# Identical v2.0 — Booga Booga

Меню для Booga Booga: плавная загрузка, экранный HUD с биндами, фарм Bloodfruit, авто-хил.

## Запуск

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/dimokayt-ai/identical-booga/main/identical.lua"))()
```

Или скачай `identical.lua` и запусти локально через экзекутор (**Open → Execute**).

## Управление по умолчанию

| Клавиша | Действие |
|---|---|
| `Left CTRL` | Открыть / закрыть меню |
| `End` | Аварийная остановка |

Обе клавиши переназначаются: **Misc → Keybinds & On-Screen HUD**.

## Бинды и HUD

- В меню для каждого действия есть две строки:
  - `<действие> - key` — нажми, потом нажми нужную клавишу (Esc — отмена);
  - `<действие> - on screen` — показывать ли кнопку на экране.
- На экране (слева сверху, под иконкой) появляются кнопки вида `Kill Aura [F1] ON`.
- Клик по кнопке на экране — мгновенно включает/выключает действие.
- Доступные действия: `Kill Aura`, `Auto Farm`, `Player ESP`, `Speed`, `Noclip`, `Fullbright`.
- Бинды и видимость сохраняются в конфиг.

## Фарм Bloodfruit

**Farm → Resource Focus → Bloodfruit.**

Фильтр ловит объекты с именами, содержащими `bloodfruit`, `blood fruit`, либо `blood` + (`fruit` / `tree` / `bush`).
Работает вместе с `Auto Farm`, `Auto Equip Best Tool` и `Auto Pickup`.

## Авто-хил

**Combat → Survival, Heal & Threat Retreat:**

- `Auto Heal` — включить;
- `Health Threshold` — порог HP в % (10–90, по умолчанию 60);
- `Food Preference` — что есть: `Cooked Meat`, `Raw Meat`, `Berries`, `Mushroom`, `Apple`, **`Bloodfruit`**, `Sunfruit`.

Логика: раз в 0.4 с, если HP% ≤ порога → `RemoteConsume:FireServer(food)`.

## Что нового в этой сборке

1. **Smooth loading** — оверлей + `task.wait()` каждые 4 элемента UI, без фриза клиента.
2. **Keybind HUD** — экранные кнопки с клавишами и состоянием ON/OFF.
3. **Переназначение клавиш** — прямо в меню, сохраняется в конфиг.
4. **Bloodfruit** — отдельный фильтр автофарма.
5. Страховка: оверлей загрузки удаляется сам через 20 секунд, если что-то упадёт.

## Примечание

Скрипт не содержит сетевой эксфильтрации, вебхуков и загрузки стороннего кода.
Единственные HTTP-запросы — публичный API Roblox (список серверов для server hop)
и сохранение настроек в локальный файл `Identical/default.json`.
