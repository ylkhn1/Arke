# Порт Arke на Linux

Ветка `linux-port` форка [ylkhn1/Arke](https://github.com/ylkhn1/Arke). Оригинал:
[Koimsurai/Arke](https://github.com/Koimsurai/Arke) (только Windows).

## Сборка и запуск

```bash
cargo build -p arke-app
./target/debug/arke
```

Сейчас на Linux интерфейс работает (GPUI, Wayland и X11), но системный слой — заглушки из
`crates/app/src/platform/unported.rs`: всё, что зависит от ОС, отвечает «не поддерживается».

## Как устроен системный слой

- `crates/platform` — нейтральные типы и модуль `windows` (Win32, COM, WinRT).
- `crates/app/src/platform/` — фасады, которые вызывает приложение: `windows.rs` на Windows,
  `unported.rs` (около 100 функций в `unported/sys.rs` и `unported/shell.rs`) на остальных системах.
- Порт — это `linux.rs` рядом с `windows.rs`, который реализует те же функции.

## План

1. **База**: открыть файл программой по умолчанию (`gio`/`xdg-open`), показать в папке,
   буфер обмена, корзина по стандарту freedesktop, иконки по теме XDG.
2. **Диски и устройства**: список томов и монтирование (udisks2 через D-Bus), извлечение.
3. **Меню «Открыть с помощью»**: `.desktop`-файлы и `mimeapps.list`.
4. **Поиск по диску**: вместо MFT/USN (`crates/indexd`) — первичный обход диска и fanotify
   или inotify для изменений.
5. **Остальное**: трей, глобальные горячие клавиши (порталы), сеть (gvfs/SMB), превью видео и PDF.
6. Пакет для Arch (PKGBUILD) и AppImage.
