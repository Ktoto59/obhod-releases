# Обход для OpenWrt

[← Загрузки Обхода](../README.md) · [Полное руководство со скриншотами](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md)

Здесь опубликованы готовые пакеты службы и LuCI. Подробные инструкции,
схемы и исходники находятся в репозитории
[`obhod-source`](https://github.com/Ktoto59/obhod-source/tree/main/openwrt).

## Совместимость

- OpenWrt **24.10** с `opkg` (`.ipk`) или **25.12** с `apk` (`.apk`).
- LuCI, firewall4/nftables, TUN и доступ SSH от `root`.
- Совместимое ядро Обхода доступно для `mipsel_24kc` и `aarch64_cortex-a53`;
  на остальных платформах нужны sing-box 1.12 либо ядро с `kernel-route-set-v1`.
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
[релиза OpenWrt 0.1.21](https://github.com/Ktoto59/obhod-releases/releases/tag/openwrt-v0.1.21)
с ПК. [Инструкция переноса и установки](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#установка).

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

В **Протоколы** доступны набор и версия ядра. Выключите службу, выберите
ядро, нажмите **Установить выбранное ядро** и дождитесь завершения.
Для WireGuard требуется полное ядро; прокси доступны в облегчённом.
Протоколы входят в общую сборку, выбор одного VLESS не уменьшает бинарник дальше.
AmneziaWG в текущем пакете OpenWrt не поддерживается.

[Установка, замена и удаление ядра](https://github.com/Ktoto59/obhod-source/blob/main/openwrt/README.md#установка-и-обновление-ядра).

## Обновление самого Обхода

Откройте **Обзор → Обновления Обхода**, проверьте версию и запустите обновление.
Сначала сохраните черновик. Обновятся служба и LuCI. При переходе на 0.1.19
ядро 1.13 без kernel-route-set-v1 на поддерживаемых ARM64/MIPS обновится до .5
с сохранением полного/облегчённого варианта. Наличие .5 само по себе не перезапускает совместимую работающую службу. Нужны интернет и место для загрузки ядра.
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
