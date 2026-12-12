# AGENTS.md — roscomvpn-geoip (fork rock3tup)

## Что это

Персональный форк `hydraponique/roscomvpn-geoip`. Собирает `geoip.dat` (категории `DIRECT`, `WHITELIST`, `PRIVATE`) из публичных списков РФ/РБ и кастомных файлов. Используется в личном VPN для того, чтобы российские сайты шли напрямую, а остальное — через туннель.

Это **не публичный сервис**. Не менять имена репозиториев и формат тегов без согласования с владельцем.

## Что изменено по сравнению с upstream

1. `CUSTOM-FIX-ADD.txt` — добавлен `84.252.149.206/32` (основной сайт Сбербанка). Этот файл подключается в `config.json` **последним**, после всех `remove`-фильтров, поэтому адрес не вычитается.
2. `CUSTOM-WHITELIST.txt` — тот же `84.252.149.206/32` для категории `WHITELIST` (профиль WHITELIST использует `geoip:whitelist`, а не `direct`).
3. `.github/workflows/build.yml`:
   - тег создаётся **после** сборки и пуша `release/`, а не до неё;
   - удалён шаг `Trigger routing update` (он требовал чужой `PAT_FOR_ROUTING` и падал в форке).

Остальное — upstream.

## Как работает сборка

- Триггеры: `workflow_dispatch`, push в `master`/`test`, ежедневный cron `10 3 * * *` (UTC).
- Скачиваются публичные списки (Re:filter, antifilter, GeoLite2, IPinfo, DB-IP, CDN), накладывается `config.json` и `CUSTOM-*.txt`, собирается `geoip.dat`, затем tag + GitHub Release.
- **Важно:** push в форк может не запускать workflow. Запускать вручную:
  ```bash
  gh workflow run build.yml -R rock3tup/roscomvpn-geoip --ref master
  gh run list -R rock3tup/roscomvpn-geoip -L 3
  ```
- Тег имеет формат `YYYYMMDDHHMM` (12 цифр). Не менять формат: routing-репозиторий ищет именно 12-значные теги.

## Проверка артефакта (обязательно после сборки)

```bash
TAG=<tag>
curl -fsSL -o /tmp/geoip.dat \
  "https://github.com/rock3tup/roscomvpn-geoip/releases/download/${TAG}/geoip.dat"
curl -fsSL \
  "https://github.com/rock3tup/roscomvpn-geoip/releases/download/${TAG}/geoip.dat.sha256"
shasum -a 256 /tmp/geoip.dat
```

Проверить, что в `DIRECT` и `WHITELIST` есть `84.252.149.206/32`. Можно использовать protobuf-парсер (см. `scripts/` в routing-репозитории, если появится) или `strings`.

## URL для клиентов

- Предпочтительно: `https://cdn.jsdelivr.net/gh/rock3tup/roscomvpn-geoip@<tag>/release/geoip.dat`
  - Работает только если тег создан **после** сборки (сейчас так).
  - Проверить, что jsDelivr отдаёт именно новый файл, сравнив sha256 с release asset.
- Если jsDelivr отдаёт старое: `https://github.com/rock3tup/roscomvpn-geoip/releases/download/<tag>/geoip.dat`.
- `@release` branch через jsDelivr не использовать — отдаёт 404.
- `@master/release/...` — рабочий, но mutable (кэш до 7 суток).

## Обновление

- Данные обновляются автоматически ежедневно (cron). Это нормально.
- Workflow-код **заморожен**: не синкать `.github/` из upstream без чтения диффа.
- Раз в месяц: проверить upstream-изменения `CUSTOM-*.txt`/`config.json`, при необходимости перенести вручную.
- Раз в квартал: обновить версии actions (пиннинг по SHA) и SHA сборщика `Loyalsoldier/geoip`.

## Откат

- Не удалять старые теги и релизы: это точки отката.
- Вернуть предыдущий тег в routing-репозитории (`HAPP/*.JSON`, поле `Geoipurl`).
- Перезапустить сборку не нужно, если откат только на стороне routing.

## Запрещено

- Добавлять `PAT`, SSH-ключи, deploy-job, `chmod 777`, `StrictHostKeyChecking=no`.
- Менять имя репозитория/владельца без обновления routing.
- Пушить в `master` force-push (кроме ветки `release`, так устроен upstream).
- Печатать токены/секреты в чат или файлы.
- Трогать инфраструктуру владельца (серверы, панель, VPN) из этого репозитория.

## Полезное

- Upstream: https://github.com/hydraponique/roscomvpn-geoip
- Сестринские форки: `rock3tup/roscomvpn-geosite`, `rock3tup/roscomvpn-routing`.
