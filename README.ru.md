# Kubek blueprints

[English](README.md) · **Русский**

Типы серверов для [Kubek](https://github.com/KubekPanel) сверх встроенных в панель. Ставятся во вкладке
**Каталог** на странице **Типы серверов**.

Хотите добавить свой? Читайте [CONTRIBUTING.ru.md](CONTRIBUTING.ru.md).

## Индекс

В [`index.json`](https://kubekpanel.github.io/blueprints/index.json) лежит всё из этого репо: версии, ссылки на скачивание и sha256. Это для
панели и других программ. Индекс пересобирается на каждый пуш и раз в 6 часов, пакеты собираются прямо здесь:
официальные из `official/`, от сообщества из коммита, закреплённого в их записи. Если сборка сломалась или GitHub лежит, остаётся прошлая версия. Id из
[`blocklist.json`](blocklist.json) в индекс не попадают, они перечислены в `blocked`, чтобы панель
предупредила тех, у кого они уже стоят.

```sh
bun install
bun run validate            # локальные проверки
bun run validate --remote   # ещё собрать и проверить записи сообщества
bun run build               # dist/index.json, иконки и пакеты
```

## Официальные

От команды Kubek, файлы в [`official/`](official).

- [BeamMP](official/beammp): мультиплеер-сервер для BeamNG.drive, Windows и Linux

## От сообщества

Лежат в репо авторов, `.kbp` собирается здесь из проверенного коммита. Каждый новый коммит проверяется
перед публикацией, но проверка может что-то пропустить, так что смотрите, что ставите.

- [Horizon](https://github.com/limeskat/kubek-blueprint-horizon) - Minecraft 26.3 server rewritten in Rust. Linux, x86_64 and ARM64
