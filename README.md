# TriniStack

Публичный установщик TriniStack для Windows 10/11 x64.

## Установка

1. Скачайте [TriniStackSetup.exe](https://github.com/djjddjjxnxnd/TriniStack/releases/latest/download/TriniStackSetup.exe).
2. Запустите файл и выберите папку для Android-диска и установочных файлов.
3. Установщик сам скачает официальную базу BlueStacks 5.22.102.1003 Pie64.
4. Дождитесь автоматической настройки TriniStack, Kitsune Mask и Zygisk.
5. Установите Standoff 2 на открывшейся официальной странице Google Play.

Установщик проверяет SHA-256 загружаемого пакета, исходного `HD-Player.exe`
и результата патча интерфейса. Kitsune устанавливается через логический `/system`
Android и не зависит от физического хеша динамического `Root.vhd`.

## Состав релиза

- `TriniStackSetup.exe` — компактный сетевой установщик.
- `TriniStack-1.0.3.zip` — проверяемый пакет интерфейса и Kitsune Mask.

Пользовательские Android-диски, Google-аккаунты, Android ID и игровые профили
в релиз не входят.

Поддерживаемая основа — BlueStacks 5.22.102.1003 Pie 64-bit.

Kitsune Mask распространяется по GPL-3.0-or-later. Исходный проект:
[KitsuneMagisk/magisk](https://github.com/KitsuneMagisk/magisk).
