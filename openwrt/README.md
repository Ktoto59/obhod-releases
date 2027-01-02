# Обход для OpenWrt

[← Загрузки Обхода](../README.md) · [Полное руководство со скриншотами](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md)

Здесь опубликованы готовые пакеты службы и LuCI. Подробные инструкции,
схемы и исходники находятся в репозитории
[`obhod-source`](https://github.com/Ktoto59/obhod-source/tree/main/openwrt).

## Совместимость

- OpenWrt **24.10** с `opkg` (`.ipk`) или **25.12** с `apk` (`.apk`).
- LuCI, firewall4/nftables, TUN и доступ SSH от `root`.
- Обход Native 0.2.0-exp.8 доступен для `aarch64_cortex-a53`, `aarch64_generic`,
  `x86_64` и `mipsel_24kc`. На MIPSLE доступна только полная сборка r28.
  Для остальных трёх архитектур есть и облегчённая сборка r27.
- Если пакета Native для вашего процессора нет, выберите совместимый
  sing-box явно. Сохранена поддержка sing-box 1.13.21-obhod.5.
- Обычная заводская прошивка роутера не подходит.

Установщик показывает доступную ОЗУ, flash и `/tmp`. Размер ядра зависит от
архитектуры и версии. На слабом устройстве начните с облегчённого ядра и
небольшого числа списков и резервных серверов.
[Подробные требования и расчёт места](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#совместимость-и-требования).

## Установка

Подключитесь к своему роутеру по SSH. Адрес в примере замените своим:

```sh
ssh root@192.168.1.1
```

В терминале роутера выполните:

```sh
wget -O /tmp/obhod-install.sh https://raw.githubusercontent.com/Ktoto59/obhod-releases/main/openwrt/install.sh && sh /tmp/obhod-install.sh
```

Установщик определит `apk`/`opkg`, проверит свободное место, подготовит
зависимости и предложит ядро и начальные списки. Готовых подключений в пакете
нет; после чистой установки служба выключена.

Если роутер не может скачать комплект, перенесите архив из
[релиза OpenWrt 0.1.23](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.23)
с ПК. [Инструкция переноса и установки](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#установка).

При первой установке по умолчанию выбран **Obhod Native**. Для явного выбора
передайте установщику `--backend native` или `--backend sing-box`.
Если роутер не может скачать пакет Native, перенесите его с компьютера
и положите рядом с распакованным `install.sh`. Имя файла менять нельзя.
Установщик сверит размер и SHA-256. Для установки системных зависимостей
нужен доступ к репозиториям OpenWrt.

## Первая настройка

1. Откройте **LuCI → Службы → Обход**; при необходимости обновите страницу.
2. Во вкладке **Протоколы** убедитесь, что ядро установлено.
3. В **Подключения → Добавить подключения** вставьте свои параметры сервера,
   V2Ray-подписку или текст WireGuard `.conf`.
4. Выберите основной сервер. Для резерва включите автовыбор и отметьте минимум два.
5. В **Правила** добавьте домены/подсети или готовые наборы.
6. В **Сеть** проверьте LAN-устройство, обычно `br-lan`, и управление DNS.
7. Нажмите **Сохранить и включить**, затем **Диагностика → Проверить работоспособность**.

![Подключения и общие правила группы, демонстрационные данные](https://raw.githubusercontent.com/Ktoto59/obhod-source/main/docs/images/openwrt-connections.png)

Все туннели используют один набор правил. На ПК/телефоне шлюз и DNS должны
указывать на этот роутер. Работающий VPN или собственный DNS клиента могут
изменить результат проверки.

## Выбор протоколов после установки

Отключите службу на вкладке **Обзор**. Откройте **Протоколы → Сетевое ядро**,
выберите Obhod Native или sing-box. Установите недостающее ядро, сохраните
изменения и включите службу. Проверьте маршрут на вкладке **Диагностика**.
Для WireGuard требуется полное ядро; прокси доступны в облегчённом.
Протоколы входят в общую сборку, выбор одного VLESS не уменьшает бинарник дальше.
AmneziaWG в текущем пакете OpenWrt не поддерживается.

[Установка, замена и удаление ядра](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#установка-и-обновление-ядра).

## Обновление самого Обхода

Откройте **Обзор → Обновления Обхода**, проверьте версию и запустите обновление.
Предварительно сохраните изменения и резервную копию. Обновление службы
и LuCI сохраняет выбор ядра. Старые профили без переключателя остаются
на sing-box. Установка пакета Native сама по себе не меняет выбор.
Для версий до 0.1.5 один раз используйте установщик.
[Подробности обновления](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#обновление-обхода).

## Полное руководство

- [Домены, подсети и форматы списков](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#домены-подсети-и-списки).
- [LAN, шлюз и DNS устройств](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#локальная-сеть).
- [DNS-группы, bootstrap и FakeIP](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#dns-и-fakeip).
- [Кнопки сохранения и управления службой](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#сохранение-и-управление-службой).
- [Диагностика, журнал и решение проблем](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#диагностика-и-журнал).
- [Схемы работы службы и DNS](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#как-устроена-работа-службы).
- [Резервная копия](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#резервная-копия).
- [Удаление](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#удаление).
- [Разработка и сборка](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/docs/DEVELOPMENT.md).

## Изменения 0.1.23

На вкладке **Протоколы** один список для Native, sing-box и доступных сборок.
На вкладке **Обзор** кнопка **Обновить состояние** при включённой службе
запускает проверку DNS, перехвата трафика и подключения.
После обновления перезагрузите страницу LuCI.

[Релиз 0.1.23](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.23)
и [результаты проверки](https://github.com/Ktoto59/obhod-releases/releases/download/openwrt-v0.1.23/VALIDATION.md).

## Изменения 0.1.22

Новые профили используют экспериментальное ядро Native. В обзоре LuCI
отображается выбранное ядро. Вариант r27 для MIPSLE исключён после
пропуска первого ответа DNS на стенде.
[Релиз 0.1.22](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.22)
и [результаты проверки](https://github.com/Ktoto59/obhod-releases/releases/download/openwrt-v0.1.22/VALIDATION.md).

## Изменения 0.1.21

Подписки V2Ray по расписанию, постоянная база FakeIP, диагностика автовыбора
и Bootstrap DoH. [Релиз 0.1.21](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.21).

## Изменения 0.1.20

Фильтрация выбранных доменов перед FakeIP, основной DNS с резервными,
перезапуск без возврата публичного DNS и исправления гонок службы.
[Релиз 0.1.20](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.20).
Ядро остаётся 1.13.21-obhod.5.

## Изменения 0.1.19

Стабильные приложение 0.1.19 и ядро 1.13.21-obhod.5: обновлённый LuCI,
редактор доменов, DNS recovery, operation locking, FakeIP persistence и телеметрия.
[Приложение](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.19),
[ядро](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-core-v1.13.21-obhod.5).
Для отката opkg на бинарник .4 используйте отдельную revision 1.13.21-401 через
помощник core-opkg.uc; оригинальный 400 и прежние релизы не изменены.
Проверки WSL/chroot/QEMU не заменяют проверку физического оборудования.

## Изменения 0.1.18

Отбор FakeIP и подсетей в nftables до NFQUEUE, сохранение без лишнего перезапуска,
восстановление по сетевым событиям и IP-маршруты без ожидания sniffing.
[Полный список изменений](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.18).

В 0.1.18 исправлены собственные запросы роутера к выбранным FakeIP, включая
получение обновлений. [Список исправлений](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.18).
