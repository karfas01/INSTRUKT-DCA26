# Инструкция по настройке сетевой инфраструктуры (Модуль 1, ГИА ДЭ 2026)

Порядок настройки выстроен **строго сверху вниз по топологии**: от пограничного узла провайдера **`ISP`** к устройствам центрального офиса (**крыло HQ**: `HQ-RTR` -> `HQ-SW` -> `HQ-SRV` -> `HQ-CLI`), затем к устройствам филиала (**крыло BR**: `BR-RTR` -> `BR-FW` -> `BR-SRV` -> `BR-CLI`). При этом **все команды и настройки для каждого устройства полностью сгруппированы в одном его разделе**, чтобы настройку любого узла можно было выполнить за один проход без возврата к нему позже.

Все конфигурационные файлы на Linux-узлах редактируются с помощью текстового редактора **`vim`**.

---

## 1. Краткий анализ задания и топологии

### 1.1. Состав оборудования и интерфейсов (по `map.png` и Таблице 1)

| Устройство | ОС / Платформа | Интерфейсы по `map.png` | Назначение в топологии |
| :--- | :--- | :--- | :--- |
| **ISP** | Альт Сервер 10.4 | `ens3` (Net), `ens4` (к HQ-RTR), `ens5` (к BR-RTR) | Имитация провайдера, DHCP-клиент на аплинке, PAT/MASQUERADE для HQ-RTR и BR-RTR |
| **HQ-RTR** | ОС EcoRouter | `ge0` (к ISP `ens4`), `ge1` (к HQ-SW `ens3`), `tunnel.0` | Пограничный маршрутизатор HQ, Router-on-a-Stick (VLAN 100/200/999), DHCP-сервер, GRE, OSPF, NAT |
| **HQ-SW** | Виртуальный коммутатор (OVS / Альт Сервер) | `ens3` (trunk к HQ-RTR), `ens4` (к HQ-SRV), `ens5` (к HQ-CLI) | Коммутатор доступа офиса HQ, разделение трафика по VLAN 100, 200, 999 |
| **HQ-SRV** | Альт Сервер 10.4 | `ens3` (к HQ-SW `ens4`) | Сервер офиса HQ, основной DNS-сервер (`dnsmasq`), доступ по SSH (`sshuser`, порт `2026`) |
| **HQ-CLI** | Альт Рабочая станция 10.4 | `ens3` (к HQ-SW `ens5`) | Клиентская станция HQ, получает IP по DHCP от HQ-RTR |
| **BR-RTR** | ОС EcoRouter | `ge0` (к ISP `ens5`), `ge1` (к BR-FW `oif0`), `tunnel.0` | Пограничный маршрутизатор BR, GRE-туннель к HQ-RTR, OSPF, NAT |
| **BR-FW** | Ideco NGFW | `oif0` (к BR-RTR `ge1`), `iif0` (к BR-SRV), `iif1` (к BR-CLI) | Межсетевой экран филиала BR, маршрутизация OSPF и фильтрация трафика |
| **BR-SRV** | Альт Сервер 10.4 | `ens3` (к BR-FW `iif0`) | Сервер филиала BR, доступ по SSH (`sshuser`) |
| **BR-CLI** | Альт Рабочая станция 10.4 | `ens3` (к BR-FW `iif1`) | Клиентская станция филиала BR |

### 1.2. Сводная таблица адресации

| Имя устройства | IP-адрес (и маска) | Шлюз по умолчанию | Примечание / Интерфейс |
| :--- | :--- | :--- | :--- |
| **ISP** | `ens3`: DHCP<br>`ens4`: `172.16.1.1/28`<br>`ens5`: `172.16.2.1/28` | По DHCP на `ens3` | Дополнительно к Таблице 2 |
| **HQ-RTR** | `ge0 (isp)`: `172.16.1.2/28`<br>`vl100`: `10.10.100.1/27`<br>`vl200`: `10.10.200.1/28`<br>`vl999`: `10.10.30.1/29`<br>`tunnel.0`: `10.10.10.1/30` | `172.16.1.1` | Основной LAN-интерфейс в DNS: `10.10.100.1` |
| **HQ-SW** | `mgmt` (VLAN 999): `10.10.30.2/29` | `10.10.30.1` | Мост `br0`: `ens3` trunk, `ens4` tag 100, `ens5` tag 200 |
| **HQ-SRV** | `10.10.100.2/27` | `10.10.100.1` | Интерфейс `ens3` (VLAN 100) |
| **HQ-CLI** | `10.10.200.2/28` (DHCP) | `10.10.200.1` | Интерфейс `ens3` (VLAN 200, диапазон `.2`–`.14`) |
| **BR-RTR** | `ge0 (isp)`: `172.16.2.2/28`<br>`ge1 (fw)`: `10.20.10.1/30`<br>`tunnel.0`: `10.10.10.2/30` | `172.16.2.1` | Интерфейс в сторону BR-FW: `10.20.10.1` |
| **BR-FW** | `oif0`: `10.20.10.2/30`<br>`iif0`: `10.20.20.1/28`<br>`iif1`: `10.20.30.1/29` | `10.20.10.1` | Транзитная сеть `10.20.10.0/30` |
| **BR-SRV** | `10.20.20.2/28` | `10.20.20.1` | Интерфейс `ens3` (`iif0` BR-FW) |
| **BR-CLI** | `10.20.30.2/29` | `10.20.30.1` | Интерфейс `ens3` (`iif1` BR-FW) |

### 1.3. План DNS-записей (Таблица 3 из PDF)

| Устройство | Запись (FQDN) | Тип | Целевой IP-адрес |
| :--- | :--- | :--- | :--- |
| **BR-FW** | `br-fw.au-team.irpo` | `A` | `10.20.10.2` |
| **HQ-RTR** | `hq-rtr.au-team.irpo` | `A, PTR` | `10.10.100.1` |
| **BR-RTR** | `br-rtr.au-team.irpo` | `A` | `10.20.10.1` |
| **HQ-SRV** | `hq-srv.au-team.irpo` | `A, PTR` | `10.10.100.2` |
| **HQ-CLI** | `hq-cli.au-team.irpo` | `A, PTR` | `10.10.200.2` (актуализировать после выдачи DHCP) |
| **BR-SRV** | `br-srv.au-team.irpo` | `A` | `10.20.20.2` |
| **BR-CLI** | `br-cli.au-team.irpo` | `A` | `10.20.30.2` |
| **ISP** (в сторону HQ-RTR) | `docker.au-team.irpo` | `A` | `172.16.1.1` |
| **ISP** (в сторону BR-RTR) | `web.au-team.irpo` | `A` | `172.16.2.1` |

---

## 2. Краткая инструкция по работе в редакторе `vim`

В Альт Сервер для правки файлов используется `vim` (если команда `vim` не найдена, установите пакет `apt-get install -y vim-console` или используйте встроенный `vi`).

### Основные режимы работы
1. **Обычный режим (Normal mode)** — включается сразу при открытии файла и по нажатию клавиши **`Esc`**. Служит для навигации, удаления, копирования, поиска и ввода команд сохранения/выхода.
2. **Режим вставки (Insert mode)** — включается клавишей **`i`** (вставка перед курсором) или **`a`** (после курсора) или **`o`** (новая строка ниже) или клавишей **`Insert`**. Внизу экрана появляется `-- INSERT --`. Выход обратно в обычный режим — **`Esc`**.
3. **Режим командной строки** — из обычного режима нажмите **`:`** и введите команду, затем **`Enter`**.

### Шпаргалка по клавишам и командам `vim`

| Действие | Клавиша / Команда (после `Esc`) | Пояснение |
| :--- | :--- | :--- |
| Открыть или создать файл | `vim /путь/к/файлу` | Запуск редактора из терминала |
| Включить ввод текста | `i` | Переход в режим вставки (`-- INSERT --`) |
| Выйти из режима вставки | `Esc` | Возврат в обычный режим |
| Включить нумерацию строк | `:set number` | Удобно при поиске строк в длинных конфигах |
| Перейти к строке по номеру | `:42` или `42G` | Переход на 42-ю строку |
| Найти текст в файле | `/текст` + `Enter` | Поиск вперёд; **`n`** — следующее совпадение, **`N`** — предыдущее |
| Удалить символ под курсором | `x` | Работает в обычном режиме |
| Удалить строку целиком | `dd` | Удалить текущую строку (`dG` — удалить всё от курсора до конца файла) |
| Очистить весь файл | `ggdG` | `gg` — в начало файла, `dG` — удалить до конца |
| Отменить последнее действие | `u` | Шаг назад (Undo) |
| Сохранить без выхода | `:w` + `Enter` | Записать изменения на диск |
| Сохранить и выйти | `:wq` + `Enter` (или `ZZ`) | Основной способ завершения правки файла |
| Выйти без сохранения | `:q!` + `Enter` | Если допустили ошибку и хотите отменить все правки |
| Безопасная вставка из буфера | `:set paste` -> `i` -> вставка -> `Esc` -> `:set nopaste` | Предотвращает сдвиг отступов и лишние `#` при вставке через терминал |

---

## 3. Пошаговая настройка по устройствам (ISP -> крыло HQ -> крыло BR)

---

### Устройство 1: `ISP` (Альт Сервер 10.4)

На узле `ISP` выполняются все настройки верхнего уровня: FQDN, часовой пояс, адресация интерфейсов `ens3`/`ens4`/`ens5`, пересылка пакетов и маскарадинг (`MASQUERADE`) для сетей `HQ-RTR` и `BR-RTR`.

*Документация:* `docs.altlinux.org/ru-RU/index.html` и `www.basealt.ru/documentation` (разделы `hostnamectl`, `timedatectl`, «Настройка сети через `etcnet`», «Настройка `iptables`»).

#### Шаг 1.1. Имя узла и часовой пояс

Задаём полное доменное имя `isp.au-team.irpo`.

```bash
[ISP]
hostnamectl set-hostname isp.au-team.irpo
```

Устанавливаем часовой пояс Москва (`Europe/Moscow`).

```bash
[ISP]
timedatectl set-timezone Europe/Moscow
```

#### Шаг 1.2. Настройка интерфейсов в `etcnet` через `vim`

Открываем файл параметров интерфейса `ens3` (в сторону магистрального провайдера `Net`).

```bash
[ISP]
vim /etc/net/ifaces/ens3/options
```

В `vim` нажимаем `i`, приводим файл к следующему виду (получение IP, шлюза и DNS по DHCP), затем `Esc` -> `:wq`.

```ini
TYPE=eth
BOOTPROTO=dhcp
DISABLED=no
```

Открываем файл параметров интерфейса `ens4` (в сторону `HQ-RTR`). *(Если каталог `/etc/net/ifaces/ens4` отсутствует, предварительно выполните `mkdir -p /etc/net/ifaces/ens4`.)*

```bash
[ISP]
vim /etc/net/ifaces/ens4/options
```

Задаём статический режим для `ens4` (`i` -> ввод -> `Esc` -> `:wq`).

```ini
TYPE=eth
BOOTPROTO=static
DISABLED=no
```

Открываем файл IPv4-адреса для `ens4`.

```bash
[ISP]
vim /etc/net/ifaces/ens4/ipv4address
```

Вписываем адрес `172.16.1.1/28` (`i` -> ввод -> `Esc` -> `:wq`).

```text
172.16.1.1/28
```

Открываем файл параметров интерфейса `ens5` (в сторону `BR-RTR`). *(При отсутствии каталога предварительно выполните `mkdir -p /etc/net/ifaces/ens5`.)*

```bash
[ISP]
vim /etc/net/ifaces/ens5/options
```

Задаём статический режим для `ens5` (`i` -> ввод -> `Esc` -> `:wq`).

```ini
TYPE=eth
BOOTPROTO=static
DISABLED=no
```

Открываем файл IPv4-адреса для `ens5`.

```bash
[ISP]
vim /etc/net/ifaces/ens5/ipv4address
```

Вписываем адрес `172.16.2.1/28` (`i` -> ввод -> `Esc` -> `:wq`).

```text
172.16.2.1/28
```

Перезапускаем сетевую службу на `ISP` для применения настроек интерфейсов.

```bash
[ISP]
systemctl restart network
```

#### Шаг 1.3. Включение маршрутизации (`ip_forward`) и настройка NAT (`MASQUERADE`)

Открываем `/etc/net/sysctl.conf` в `vim`, чтобы включить пересылку пакетов между интерфейсами.

```bash
[ISP]
vim /etc/net/sysctl.conf
```

Находим строку `net.ipv4.ip_forward = 0` (командой `/ip_forward`), меняем `0` на `1` (либо добавляем строку, если её нет), сохраняем (`Esc` -> `:wq`).

```ini
net.ipv4.ip_forward = 1
```

Применяем параметры ядра без перезагрузки.

```bash
[ISP]
sysctl --system
```

Настраиваем динамическую трансляцию адресов (`MASQUERADE`) для подсетей `172.16.1.0/28` (HQ) и `172.16.2.0/28` (BR), выходящих в Интернет через `ens3`.

```bash
[ISP]
iptables -t nat -A POSTROUTING -s 172.16.1.0/28 -o ens3 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 172.16.2.0/28 -o ens3 -j MASQUERADE
```

Сохраняем правила `iptables` в `/etc/sysconfig/iptables` и включаем службу `iptables` в автозапуск.

```bash
[ISP]
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

> **Проверка `[ISP]`:**
> - `hostnamectl` — `Static hostname: isp.au-team.irpo`.
> - `timedatectl status` — `Time zone: Europe/Moscow (MSK, +0300)`.
> - `ip -c -br a` — `ens3` в `UP` (DHCP), `ens4` в `UP` (`172.16.1.1/28`), `ens5` в `UP` (`172.16.2.1/28`).
> - `ip r` и `cat /etc/resolv.conf` — маршрут по умолчанию через `ens3`, `nameserver` определён.
> - `cat /proc/sys/net/ipv4/ip_forward` — выводит `1`.
> - `iptables -t nat -L -v -n` — правила `MASQUERADE` для `172.16.1.0/28` и `172.16.2.0/28` на `out: ens3`.
> - `ping -c 3 77.88.8.7` — успешная связь с Интернетом.

---

### Устройство 2 (крыло HQ): `HQ-RTR` (ОС EcoRouter)

На маршрутизаторе `HQ-RTR` выполняются **все** его настройки целиком: идентификация, часовой пояс, пользователь `net_admin`, внешний интерфейс `isp`, VLAN-интерфейсы (100, 200, 999) на `ge1`, DHCP-сервер для `HQ-CLI`, пулы NAT с `overload`, а также GRE-туннель `tunnel.0` и процесс OSPF с MD5-аутентификацией.

*Документация:* `docs.ecorouter.ru` (разделы «Базовая конфигурация CLI», «L3-интерфейсы и `service-instance`», «DHCP-сервер», «Динамический NAT и `ip nat pool`», «GRE-туннели», «OSPF и MD5»).

#### Шаг 2.1. Идентификация, часовой пояс и учётная запись `net_admin`

Переходим в привилегированный режим (`#`) и далее в режим глобальной конфигурации `(config)#`, где задаём имя хоста `hq-rtr` и домен `au-team.irpo`.

```text
[HQ-RTR]
router> enable
router# configure terminal
router(config)# hostname hq-rtr
hq-rtr(config)# ip domain-name au-team.irpo
```

На уровне глобальной конфигурации `(config)#` устанавливаем часовой пояс UTC+3 (Москва).

```text
[HQ-RTR]
hq-rtr(config)# ntp timezone utc+3
```

Переходим на уровень настройки пользователя `(config-user)#` и создаём локального администратора `net_admin` с паролем `P@ssw0rd` и ролью `admin`, после чего возвращаемся в `(config)#`.

```text
[HQ-RTR]
hq-rtr(config)# username net_admin
hq-rtr(config-user)# password P@ssw0rd
hq-rtr(config-user)# role admin
hq-rtr(config-user)# exit
```

#### Шаг 2.2. Внешний интерфейс `isp` (`ge0`) и маршрут по умолчанию

Из `(config)#` переходим на уровень настройки интерфейса `(config-if)#` для `isp`, назначаем IP `172.16.1.2/28`, помечаем `ip nat outside` и выходим обратно в `(config)#`.

```text
[HQ-RTR]
hq-rtr(config)# interface isp
hq-rtr(config-if)# ip address 172.16.1.2/28
hq-rtr(config-if)# ip nat outside
hq-rtr(config-if)# exit
```

Переходим на уровень физического порта `(config-port)#` для `ge0` (в сторону `ISP ens4`), затем внутрь уровня `(config-service-instance)#` для `isp-link` и привязываем нетегированный порт к L3-интерфейсу `isp`.

```text
[HQ-RTR]
hq-rtr(config)# port ge0
hq-rtr(config-port)# service-instance isp-link
hq-rtr(config-service-instance)# encapsulation untagged
hq-rtr(config-service-instance)# connect ip interface isp
hq-rtr(config-service-instance)# exit
hq-rtr(config-port)# exit
```

На уровне глобальной конфигурации `(config)#` прописываем маршрут по умолчанию на шлюз провайдера `172.16.1.1`.

```text
[HQ-RTR]
hq-rtr(config)# ip route 0.0.0.0/0 172.16.1.1
```

#### Шаг 2.3. VLAN-интерфейсы (100, 200, 999) и привязка к порту `ge1`

На уровне интерфейса `(config-if)#` создаём L3-интерфейс `vl100` (сегмент `HQ-SRV`, `10.10.100.1/27`) с флагом `ip nat inside`.

```text
[HQ-RTR]
hq-rtr(config)# interface vl100
hq-rtr(config-if)# ip address 10.10.100.1/27
hq-rtr(config-if)# ip nat inside
hq-rtr(config-if)# exit
```

На уровне интерфейса `(config-if)#` создаём L3-интерфейс `vl200` (сегмент `HQ-CLI`, `10.10.200.1/28`) с флагом `ip nat inside`.

```text
[HQ-RTR]
hq-rtr(config)# interface vl200
hq-rtr(config-if)# ip address 10.10.200.1/28
hq-rtr(config-if)# ip nat inside
hq-rtr(config-if)# exit
```

На уровне интерфейса `(config-if)#` создаём L3-интерфейс `vl999` (сеть управления, `10.10.30.1/29`) с флагом `ip nat inside`.

```text
[HQ-RTR]
hq-rtr(config)# interface vl999
hq-rtr(config-if)# ip address 10.10.30.1/29
hq-rtr(config-if)# ip nat inside
hq-rtr(config-if)# exit
```

Переходим на уровень физического порта `(config-port)#` для `ge1` (в сторону `HQ-SW ens3`) и поочерёдно на уровне `(config-service-instance)#` настраиваем три экземпляра `service-instance` с `encapsulation dot1q <VID>` (без `exact`), снятием тега `rewrite pop 1` и привязкой к соответствующим L3-интерфейсам.

```text
[HQ-RTR]
hq-rtr(config)# port ge1
hq-rtr(config-port)# service-instance vl100
hq-rtr(config-service-instance)# encapsulation dot1q 100
hq-rtr(config-service-instance)# rewrite pop 1
hq-rtr(config-service-instance)# connect ip interface vl100
hq-rtr(config-service-instance)# exit
hq-rtr(config-port)# service-instance vl200
hq-rtr(config-service-instance)# encapsulation dot1q 200
hq-rtr(config-service-instance)# rewrite pop 1
hq-rtr(config-service-instance)# connect ip interface vl200
hq-rtr(config-service-instance)# exit
hq-rtr(config-port)# service-instance vl999
hq-rtr(config-service-instance)# encapsulation dot1q 999
hq-rtr(config-service-instance)# rewrite pop 1
hq-rtr(config-service-instance)# connect ip interface vl999
hq-rtr(config-service-instance)# exit
hq-rtr(config-port)# exit
```

#### Шаг 2.4. Настройка DHCP-сервера для VLAN 200 (`HQ-CLI`)

На уровне глобальной конфигурации `(config)#` создаём пул IP-адресов `HQ-CLI-POOL` из диапазона `10.10.200.2-10.10.200.14` (адрес маршрутизатора `10.10.200.1` исключён).

```text
[HQ-RTR]
hq-rtr(config)# ip pool HQ-CLI-POOL 10.10.200.2-10.10.200.14
```

Переходим на уровень DHCP-сервера `(config-dhcp)#`, затем на уровень параметров пула `(config-dhcp-pool)#`, где задаём маску `/28`, шлюз (`10.10.200.1`), DNS (`10.10.100.2`) и доменный суффикс `au-team.irpo`.

```text
[HQ-RTR]
hq-rtr(config)# dhcp-server 1
hq-rtr(config-dhcp)# pool HQ-CLI-POOL 1
hq-rtr(config-dhcp-pool)# mask 28
hq-rtr(config-dhcp-pool)# gateway 10.10.200.1
hq-rtr(config-dhcp-pool)# dns 10.10.100.2
hq-rtr(config-dhcp-pool)# domain-name au-team.irpo
hq-rtr(config-dhcp-pool)# exit
hq-rtr(config-dhcp)# exit
```

Переходим на уровень интерфейса `(config-if)#` для `vl200` и активируем `dhcp-server 1`.

```text
[HQ-RTR]
hq-rtr(config)# interface vl200
hq-rtr(config-if)# dhcp-server 1
hq-rtr(config-if)# exit
```

#### Шаг 2.5. Пулы NAT и динамическая трансляция (PAT)

На уровне глобальной конфигурации `(config)#` создаём пулы `ip nat pool` для всех внутренних сетей офиса HQ (VLAN 100, VLAN 200, VLAN 999).

```text
[HQ-RTR]
hq-rtr(config)# ip nat pool NAT-VL100 10.10.100.1-10.10.100.30
hq-rtr(config)# ip nat pool NAT-VL200 10.10.200.1-10.10.200.14
hq-rtr(config)# ip nat pool NAT-VL999 10.10.30.1-10.10.30.6
```

На том же уровне `(config)#` привязываем созданные пулы к правилам динамического NAT с перегрузкой (`overload`) на внешнем интерфейсе `isp`.

```text
[HQ-RTR]
hq-rtr(config)# ip nat source dynamic inside-to-outside pool NAT-VL100 overload interface isp
hq-rtr(config)# ip nat source dynamic inside-to-outside pool NAT-VL200 overload interface isp
hq-rtr(config)# ip nat source dynamic inside-to-outside pool NAT-VL999 overload interface isp
```

#### Шаг 2.6. GRE-туннель `tunnel.0` и динамическая маршрутизация OSPF с MD5

Переходим на уровень туннельного интерфейса `(config-if)#` для `tunnel.0`: задаём IP `10.10.10.1/30`, указываем в `ip tunnel` **локальный IP** (`172.16.1.2`), затем **удалённый IP** (`172.16.2.2`), и включаем MD5-аутентификацию OSPF.

```text
[HQ-RTR]
hq-rtr(config)# interface tunnel.0
hq-rtr(config-if)# ip address 10.10.10.1/30
hq-rtr(config-if)# ip tunnel 172.16.1.2 172.16.2.2 mode gre
hq-rtr(config-if)# ip ospf authentication message-digest
hq-rtr(config-if)# ip ospf message-digest-key 1 md5 P@ssw0rd
hq-rtr(config-if)# exit
```

Переходим на уровень настройки OSPF `(config-router)#`: задаём `ospf router-id 10.10.10.1`, переводим все интерфейсы в пассивный режим, разрешаем обмен только на `tunnel.0`, анонсируем сети туннеля и офиса HQ в `area 0` (WAN-сеть `172.16.1.0/28` не анонсируется), выходим в привилегированный режим `#` и сохраняем конфигурацию.

```text
[HQ-RTR]
hq-rtr(config)# router ospf 1
hq-rtr(config-router)# ospf router-id 10.10.10.1
hq-rtr(config-router)# passive-interface default
hq-rtr(config-router)# no passive-interface tunnel.0
hq-rtr(config-router)# network 10.10.10.0/30 area 0
hq-rtr(config-router)# network 10.10.100.0/27 area 0
hq-rtr(config-router)# network 10.10.200.0/28 area 0
hq-rtr(config-router)# network 10.10.30.0/29 area 0
hq-rtr(config-router)# exit
hq-rtr(config)# end
hq-rtr# write memory
```

> **Проверка `[HQ-RTR]`:**
> - `show running-config` — заданы `hostname hq-rtr`, `ip domain-name au-team.irpo`, `net_admin`, пулы `NAT-VL100/200/999`, `tunnel.0`, `router ospf 1`.
> - `show ntp timezone` — выводит `utc+3`.
> - `show ip interface brief` — `isp`, `vl100`, `vl200`, `vl999`, `tunnel.0` в состоянии `up`.
> - `show interface tunnel.0` — `up`, `Tunnel mode: GRE`, IP `10.10.10.1/30`.
> - `show dhcp-server` — сервер `1` активен и привязан к `vl200`.
> - `ping 172.16.1.1` и `ping 77.88.8.7` — успешная связность с `ISP` и Интернетом.
> *(Соседство OSPF `show ip ospf neighbor` на `tunnel.0` перейдёт в `FULL` после настройки `BR-RTR` на Этапе 6.)*

---

### Устройство 3 (крыло HQ): `HQ-SW` (Альт Сервер + Open vSwitch)

На коммутаторе `HQ-SW` выполняются все настройки: временный VLAN-интерфейс через `ip link` для установки `openvswitch`, отключение `OVS_REMOVE`, создание моста `br0`, настройка порта управления `mgmt` через `etcnet` (с помощью `vim`) и привязка портов `ens3`/`ens4`/`ens5`.

*Документация:* `docs.altlinux.org` (раздел «Open vSwitch и `etcnet`: `TYPE=ovsbr`, `TYPE=ovsport`»).

#### Шаг 3.1. Временный VLAN-интерфейс через `ip link` и установка Open vSwitch

Поднимаем физический интерфейс `ens3` (к `HQ-RTR ge1`) и создаём поверх него временный VLAN-интерфейс `ens3.999` с тегом `999`.

```bash
[HQ-SW]
ip link set ens3 up
ip link add link ens3 name ens3.999 type vlan id 999
ip link set ens3.999 up
```

Назначаем временный IP-адрес `10.10.30.2/29` и шлюз `10.10.30.1` (`HQ-RTR vl999`) для выхода в Интернет.

```bash
[HQ-SW]
ip addr add 10.10.30.2/29 dev ens3.999
ip route add default via 10.10.30.1
```

Открываем `/etc/resolv.conf` в `vim` и прописываем временный DNS `77.88.8.8` для разрешения адресов репозитория.

```bash
[HQ-SW]
vim /etc/resolv.conf
```

Содержимое `/etc/resolv.conf` (`i` -> ввод -> `Esc` -> `:wq`):

```text
nameserver 77.88.8.8
```

Обновляем индекс пакетов и устанавливаем пакет `openvswitch`.

```bash
[HQ-SW]
apt-get update
apt-get install -y openvswitch
```

Удаляем временный интерфейс `ens3.999` (чтобы избежать конфликта IP с постоянным портом `mgmt`) и включаем службу `openvswitch`.

```bash
[HQ-SW]
ip link del ens3.999
systemctl enable --now openvswitch
```

#### Шаг 3.2. Постоянная настройка портов, `OVS_REMOVE=no`, моста `br0` и `mgmt` в `etcnet` через `vim`

Открываем файл настроек по умолчанию `/etc/net/ifaces/default/options` в `vim`, чтобы отключить автоматическое удаление конфигурации OVS при перезапуске сети в ALT Linux.

```bash
[HQ-SW]
vim /etc/net/ifaces/default/options
```

Находим строку `OVS_REMOVE=yes` (`/OVS_REMOVE`) и меняем на `OVS_REMOVE=no` (`Esc` -> `:wq`).

```ini
OVS_REMOVE=no
```

Открываем `/etc/net/ifaces/ens3/options` в `vim` (физический аплинк к `HQ-RTR`).

```bash
[HQ-SW]
vim /etc/net/ifaces/ens3/options
```

Задаём базовую конфигурацию без IP (`i` -> ввод -> `Esc` -> `:wq`):

```ini
TYPE=eth
BOOTPROTO=static
```

Открываем `/etc/net/ifaces/ens4/options` в `vim` (порт к `HQ-SRV`). *(Если каталоги `ens4`/`ens5` отсутствуют, создайте их командой `mkdir -p /etc/net/ifaces/ens4 /etc/net/ifaces/ens5`.)*

```bash
[HQ-SW]
vim /etc/net/ifaces/ens4/options
```

Содержимое `/etc/net/ifaces/ens4/options` (`i` -> ввод -> `Esc` -> `:wq`):

```ini
TYPE=eth
BOOTPROTO=static
```

Открываем `/etc/net/ifaces/ens5/options` в `vim` (порт к `HQ-CLI`).

```bash
[HQ-SW]
vim /etc/net/ifaces/ens5/options
```

Содержимое `/etc/net/ifaces/ens5/options` (`i` -> ввод -> `Esc` -> `:wq`):

```ini
TYPE=eth
BOOTPROTO=static
```

Создаём OVS-мост `br0` средствами `ovs-vsctl`.

```bash
[HQ-SW]
ovs-vsctl add-br br0
```

Создаём каталог для порта управления `mgmt` в `etcnet` и открываем его `options` в `vim`.

```bash
[HQ-SW]
mkdir -p /etc/net/ifaces/mgmt
vim /etc/net/ifaces/mgmt/options
```

Описываем `mgmt` как внутренний порт OVS (`TYPE=ovsport`) в VLAN 999 на мосту `br0` (`i` -> ввод -> `Esc` -> `:wq`):

```ini
TYPE=ovsport
BRIDGE=br0
VID=999
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
ONBOOT=yes
```

Открываем файл IPv4-адреса для `mgmt` в `vim`.

```bash
[HQ-SW]
vim /etc/net/ifaces/mgmt/ipv4address
```

Вписываем адрес управления `10.10.30.2/29` (`i` -> ввод -> `Esc` -> `:wq`):

```text
10.10.30.2/29
```

Открываем файл маршрута по умолчанию для `mgmt` в `vim`.

```bash
[HQ-SW]
vim /etc/net/ifaces/mgmt/ipv4route
```

Вписываем шлюз `10.10.30.1` (`i` -> ввод -> `Esc` -> `:wq`):

```text
default via 10.10.30.1
```

Создаём и открываем файл DNS-сервера `/etc/net/ifaces/mgmt/resolv.conf` в `vim`, чтобы `HQ-SW` использовал основной DNS-сервер `HQ-SRV` (`10.10.100.2`) в домене `au-team.irpo`.

```bash
[HQ-SW]
vim /etc/net/ifaces/mgmt/resolv.conf
```

Содержимое `/etc/net/ifaces/mgmt/resolv.conf` (`i` -> ввод -> `Esc` -> `:wq`):

```text
search au-team.irpo
nameserver 10.10.100.2
```

Перезапускаем сетевую службу `network` для поднятия интерфейсов и порта `mgmt`.

```bash
[HQ-SW]
systemctl restart network
```

Подключаем к мосту `br0` аплинк `ens3` в режиме trunk (VLAN 100, 200, 999) и клиентские порты `ens4` (access VLAN 100 к `HQ-SRV`) и `ens5` (access VLAN 200 к `HQ-CLI`).

```bash
[HQ-SW]
ovs-vsctl add-port br0 ens3 trunks=100,200,999
ovs-vsctl add-port br0 ens4 tag=100
ovs-vsctl add-port br0 ens5 tag=200
```

> **Проверка `[HQ-SW]`:**
> - `ovs-vsctl show` — мост `br0` содержит порты `ens3` (`trunks: [100, 200, 999]`), `ens4` (`tag: 100`), `ens5` (`tag: 200`) и `mgmt` (`tag: 999`, `type: internal`).
> - `ip -c -br a` — интерфейс `mgmt` в состоянии `UP` с адресом `10.10.30.2/29`.
> - `ping -c 3 10.10.30.1` — успешная связь со шлюзом управления `HQ-RTR`.

---

### Устройство 4 (крыло HQ): `HQ-SRV` (Альт Сервер 10.4)

На сервере `HQ-SRV` выполняются все настройки: FQDN, часовой пояс, сеть `etcnet`, создание `sshuser` (UID `2026`), настройка `/etc/sudoers` через `visudo`, hardening SSH (включая порт `2026`), а также установка и конфигурация основного DNS-сервера `dnsmasq` через `vim`.

*Документация:* `docs.altlinux.org` (`etcnet`, `control sudo`, `visudo`, `/etc/openssh/sshd_config`, `dnsmasq`).

#### Шаг 4.1. Идентификация и часовой пояс

Задаём FQDN `hq-srv.au-team.irpo` и часовой пояс `Europe/Moscow`.

```bash
[HQ-SRV]
hostnamectl set-hostname hq-srv.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

#### Шаг 4.2. Настройка сети `etcnet` через `vim`

Открываем `/etc/net/ifaces/ens3/options` в `vim` и задаём статический режим.

```bash
[HQ-SRV]
vim /etc/net/ifaces/ens3/options
```

Содержимое файла (`i` -> ввод -> `Esc` -> `:wq`):

```ini
TYPE=eth
BOOTPROTO=static
DISABLED=no
```

Открываем `/etc/net/ifaces/ens3/ipv4address` в `vim`.

```bash
[HQ-SRV]
vim /etc/net/ifaces/ens3/ipv4address
```

Вписываем IPv4-адрес `10.10.100.2/27` (`i` -> ввод -> `Esc` -> `:wq`):

```text
10.10.100.2/27
```

Открываем `/etc/net/ifaces/ens3/ipv4route` в `vim`.

```bash
[HQ-SRV]
vim /etc/net/ifaces/ens3/ipv4route
```

Вписываем маршрут по умолчанию на `HQ-RTR vl100` (`i` -> ввод -> `Esc` -> `:wq`):

```text
default via 10.10.100.1
```

Открываем `/etc/net/ifaces/ens3/resolv.conf` в `vim` и временно указываем внешний DNS `77.88.8.7` для установки пакета `dnsmasq` из репозитория.

```bash
[HQ-SRV]
vim /etc/net/ifaces/ens3/resolv.conf
```

Временное содержимое файла (`i` -> ввод -> `Esc` -> `:wq`):

```text
nameserver 77.88.8.7
```

Перезапускаем сеть на `HQ-SRV`.

```bash
[HQ-SRV]
systemctl restart network
```

#### Шаг 4.3. Пользователь `sshuser` (UID `2026`) и настройка `/etc/sudoers`

Создаём пользователя `sshuser` с UID `2026` и задаём пароль `P@ssw0rd`.

```bash
[HQ-SRV]
useradd -u 2026 -m -s /bin/bash sshuser
echo "sshuser:P@ssw0rd" | chpasswd
```

Добавляем `sshuser` в группу `wheel` и разрешаем группе `wheel` выполнение `sudo` через механизм `control`.

```bash
[HQ-SRV]
usermod -aG wheel sshuser
control sudo wheelonly
```

Открываем `/etc/sudoers` в `vim` через безопасную обёртку `visudo` (с проверкой синтаксиса при сохранении).

```bash
[HQ-SRV]
EDITOR=vim visudo
```

Переходим в конец файла (`G`), нажимаем `o` и добавляем строку беспарольного `sudo` для `sshuser`, затем `Esc` -> `:wq`:

```text
sshuser ALL=(ALL) NOPASSWD: ALL
```

Проверяем синтаксис `/etc/sudoers`.

```bash
[HQ-SRV]
visudo -c
```

#### Шаг 4.4. Hardening SSH через `vim`

Создаём и открываем файл баннера `/etc/openssh/banner` в `vim`.

```bash
[HQ-SRV]
vim /etc/openssh/banner
```

Вписываем текст баннера (`i` -> ввод -> `Esc` -> `:wq`):

```text
Authorized access only
```

Открываем основной конфигурационный файл SSH `/etc/openssh/sshd_config` в `vim`.

```bash
[HQ-SRV]
vim /etc/openssh/sshd_config
```

Находим (или раскомментируем/добавляем) три параметра: порт `2026`, максимум 2 попытки входа и путь к баннеру, затем сохраняем (`Esc` -> `:wq`):

```ini
Port 2026
MaxAuthTries 2
Banner /etc/openssh/banner
```

Проверяем синтаксис конфигурации OpenSSH и перезапускаем службу `openssh-server` *(на некоторых сборках юнит называется `sshd`)*.

```bash
[HQ-SRV]
sshd -t
systemctl enable --now openssh-server
systemctl restart openssh-server
```

#### Шаг 4.5. Установка и настройка DNS-сервера `dnsmasq` через `vim`

Устанавливаем пакет `dnsmasq` на `HQ-SRV`.

```bash
[HQ-SRV]
apt-get update
apt-get install -y dnsmasq
```

Открываем `/etc/dnsmasq.conf` в `vim`.

```bash
[HQ-SRV]
vim /etc/dnsmasq.conf
```

Очищаем старое содержимое (`ggdG`), вносим конфигурацию (`listen-address=10.10.100.2`, пересылка на `77.88.8.8` / `77.88.8.3`, `host-record=` для пар `A, PTR` и `address=` для `A`) и сохраняем (`Esc` -> `:wq`).

```ini
listen-address=10.10.100.2
no-resolv
domain-needed
bogus-priv
domain=au-team.irpo

server=77.88.8.8
server=77.88.8.3

# Записи типа A + PTR (Таблица 3)
host-record=hq-rtr.au-team.irpo,10.10.100.1
host-record=hq-srv.au-team.irpo,10.10.100.2
host-record=hq-cli.au-team.irpo,10.10.200.2

# Записи типа A (Таблица 3)
address=/br-fw.au-team.irpo/10.20.10.2
address=/br-rtr.au-team.irpo/10.20.10.1
address=/br-srv.au-team.irpo/10.20.20.2
address=/br-cli.au-team.irpo/10.20.30.2
address=/docker.au-team.irpo/172.16.1.1
address=/web.au-team.irpo/172.16.2.1
```

Проверяем конфигурацию `dnsmasq` и запускаем службу.

```bash
[HQ-SRV]
dnsmasq --test
systemctl enable --now dnsmasq
```

Открываем `/etc/net/ifaces/ens3/resolv.conf` в `vim`, чтобы перевести локальный резолвер `HQ-SRV` на собственный адрес (`10.10.100.2`).

```bash
[HQ-SRV]
vim /etc/net/ifaces/ens3/resolv.conf
```

Заменяем содержимое на (`ggdG` -> `i` -> ввод -> `Esc` -> `:wq`):

```text
search au-team.irpo
nameserver 10.10.100.2
```

Перезапускаем сеть на `HQ-SRV`.

```bash
[HQ-SRV]
systemctl restart network
```

> **Проверка `[HQ-SRV]`:**
> - `hostnamectl` и `timedatectl` — `hq-srv.au-team.irpo`, `Europe/Moscow`.
> - `ip -c -br a` — `ens3` в `UP` с адресом `10.10.100.2/27`.
> - `id sshuser` — `uid=2026(sshuser) ...`.
> - `su - sshuser -c "sudo -n whoami"` — выводит `root` без запроса пароля.
> - `systemctl status openssh-server dnsmasq` — обе службы `active (running)`.
> - `nslookup hq-rtr.au-team.irpo 10.10.100.2` и `nslookup 10.10.100.1 10.10.100.2` — разрешаются корректно.

---

### Устройство 5 (крыло HQ): `HQ-CLI` (Альт Рабочая станция 10.4)

Завершаем настройку крыла HQ клиентской станцией `HQ-CLI`: задаём имя, время и включаем получение параметров сети по DHCP от `HQ-RTR`.

*Документация:* `docs.altlinux.org` (разделы `hostnamectl`, `timedatectl`, NetworkManager GUI).

#### Шаг 5.1. Идентификация и часовой пояс

Задаём FQDN `hq-cli.au-team.irpo` и часовой пояс `Europe/Moscow`.

```bash
[HQ-CLI]
hostnamectl set-hostname hq-cli.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

#### Шаг 5.2. Получение IP, шлюза и DNS по DHCP через GUI NetworkManager

1. На рабочем столе нажмите правой кнопкой мыши по значку сети в области уведомлений -> **Изменить соединения** (или откройте **Центр управления системой -> Настройки сети**).
2. Выберите проводное соединение (`ens3` / `Wired connection 1`) и нажмите **Изменить**.
3. На вкладке **Параметры IPv4** установите способ **Автоматически (DHCP)** и нажмите **Сохранить**.
4. Выключите и снова включите тумблер подключения, чтобы получить аренду от `HQ-RTR`.

*(Альтернативно через терминал: `nmcli connection modify "Wired connection 1" ipv4.method auto` и `nmcli connection up "Wired connection 1"`.)*

*(Примечание: проверьте фактически выданный адрес на `HQ-CLI`; если он отличается от `10.10.200.2`, откройте `vim /etc/dnsmasq.conf` на `HQ-SRV`, обновите строку `host-record=hq-cli.au-team.irpo,<IP>` и выполните `systemctl restart dnsmasq`.)*

> **Проверка `[HQ-CLI]` (готовность всего крыла HQ):**
> - `ip -c -br a` — интерфейс `ens3` получил адрес из пула `10.10.200.2`–`10.10.200.14/28`.
> - `cat /etc/resolv.conf` — содержит `nameserver 10.10.100.2` и `search au-team.irpo`.
> - `nslookup hq-srv.au-team.irpo`, `nslookup 10.10.100.1`, `nslookup altlinux.org` — корректное разрешение имён (`A`, `PTR`, forwarding).
> - `ping -c 3 77.88.8.7` — выход в Интернет работает.
> - `ssh -p 2026 sshuser@10.10.100.2` — отображается баннер `Authorized access only`, после 2 неверных паролей сеанс разрывается.

---

### Устройство 6 (крыло BR): `BR-RTR` (ОС EcoRouter)

Переходим к филиалу (**крыло BR**). На `BR-RTR` выполняются **все** его настройки целиком: идентификация, часовой пояс, пользователь `net_admin`, интерфейсы `isp` (`ge0`) и `fw` (`ge1`), маршрут по умолчанию, пулы NAT с `overload`, а также GRE-туннель `tunnel.0` и процесс OSPF с MD5 на `tunnel.0` и `fw`.

*Документация:* `docs.ecorouter.ru` (разделы «Базовая конфигурация», «Интерфейсы», «Динамический NAT и `ip nat pool`», «GRE-туннели», «OSPF и MD5»).

#### Шаг 6.1. Идентификация, часовой пояс и учётная запись `net_admin`

Переходим в привилегированный режим (`#`) и далее в режим глобальной конфигурации `(config)#`, где задаём имя хоста `br-rtr` и домен `au-team.irpo`.

```text
[BR-RTR]
router> enable
router# configure terminal
router(config)# hostname br-rtr
br-rtr(config)# ip domain-name au-team.irpo
```

На уровне глобальной конфигурации `(config)#` устанавливаем часовой пояс UTC+3 (Москва).

```text
[BR-RTR]
br-rtr(config)# ntp timezone utc+3
```

Переходим на уровень настройки пользователя `(config-user)#` и создаём локального администратора `net_admin` с паролем `P@ssw0rd` и ролью `admin`.

```text
[BR-RTR]
br-rtr(config)# username net_admin
br-rtr(config-user)# password P@ssw0rd
br-rtr(config-user)# role admin
br-rtr(config-user)# exit
```

#### Шаг 6.2. Интерфейсы `isp` (`ge0`), `fw` (`ge1`) и маршрут по умолчанию

На уровне интерфейса `(config-if)#` создаём L3-интерфейс `isp` (`172.16.2.2/28`, `ip nat outside`), затем на уровне `(config-port)#` и `(config-service-instance)#` привязываем к физическому порту `ge0` (в сторону `ISP ens5`).

```text
[BR-RTR]
br-rtr(config)# interface isp
br-rtr(config-if)# ip address 172.16.2.2/28
br-rtr(config-if)# ip nat outside
br-rtr(config-if)# exit
br-rtr(config)# port ge0
br-rtr(config-port)# service-instance isp-link
br-rtr(config-service-instance)# encapsulation untagged
br-rtr(config-service-instance)# connect ip interface isp
br-rtr(config-service-instance)# exit
br-rtr(config-port)# exit
```

На уровне интерфейса `(config-if)#` создаём L3-интерфейс `fw` (`10.20.10.1/30`, `ip nat inside`), затем на уровне `(config-port)#` и `(config-service-instance)#` привязываем к физическому порту `ge1` (в сторону `BR-FW oif0`).

```text
[BR-RTR]
br-rtr(config)# interface fw
br-rtr(config-if)# ip address 10.20.10.1/30
br-rtr(config-if)# ip nat inside
br-rtr(config-if)# exit
br-rtr(config)# port ge1
br-rtr(config-port)# service-instance fw-link
br-rtr(config-service-instance)# encapsulation untagged
br-rtr(config-service-instance)# connect ip interface fw
br-rtr(config-service-instance)# exit
br-rtr(config-port)# exit
```

На уровне глобальной конфигурации `(config)#` прописываем маршрут по умолчанию на шлюз провайдера `172.16.2.1`.

```text
[BR-RTR]
br-rtr(config)# ip route 0.0.0.0/0 172.16.2.1
```

#### Шаг 6.3. Пулы NAT и динамическая трансляция (PAT)

На уровне глобальной конфигурации `(config)#` создаём пулы `ip nat pool` для транзитной сети `FW-NET` и локальных сегментов `BR-SRV` и `BR-CLI`.

```text
[BR-RTR]
br-rtr(config)# ip nat pool NAT-FW 10.20.10.1-10.20.10.2
br-rtr(config)# ip nat pool NAT-BR-SRV 10.20.20.1-10.20.20.14
br-rtr(config)# ip nat pool NAT-BR-CLI 10.20.30.1-10.20.30.6
```

На том же уровне `(config)#` настраиваем правила динамического NAT с перегрузкой (`overload`) через интерфейс `isp`.

```text
[BR-RTR]
br-rtr(config)# ip nat source dynamic inside-to-outside pool NAT-FW overload interface isp
br-rtr(config)# ip nat source dynamic inside-to-outside pool NAT-BR-SRV overload interface isp
br-rtr(config)# ip nat source dynamic inside-to-outside pool NAT-BR-CLI overload interface isp
```

#### Шаг 6.4. GRE-туннель `tunnel.0` и динамическая маршрутизация OSPF с MD5

Переходим на уровень туннельного интерфейса `(config-if)#` для `tunnel.0`: задаём IP `10.10.10.2/30`, указываем в `ip tunnel` **локальный IP** (`172.16.2.2`), затем **удалённый IP** (`172.16.1.2`), и включаем MD5-аутентификацию OSPF.

```text
[BR-RTR]
br-rtr(config)# interface tunnel.0
br-rtr(config-if)# ip address 10.10.10.2/30
br-rtr(config-if)# ip tunnel 172.16.2.2 172.16.1.2 mode gre
br-rtr(config-if)# ip ospf authentication message-digest
br-rtr(config-if)# ip ospf message-digest-key 1 md5 P@ssw0rd
br-rtr(config-if)# exit
```

Переходим на уровень интерфейса `(config-if)#` для `fw` и включаем MD5-аутентификацию OSPF в сторону `BR-FW`.

```text
[BR-RTR]
br-rtr(config)# interface fw
br-rtr(config-if)# ip ospf authentication message-digest
br-rtr(config-if)# ip ospf message-digest-key 1 md5 P@ssw0rd
br-rtr(config-if)# exit
```

Переходим на уровень настройки OSPF `(config-router)#`: задаём `ospf router-id 10.10.10.2`, включаем `passive-interface default`, разрешаем обмен на `tunnel.0` и `fw`, анонсируем `10.10.10.0/30` и `10.20.10.0/30` в `area 0`, возвращаемся в привилегированный режим `#` и сохраняем конфигурацию.

```text
[BR-RTR]
br-rtr(config)# router ospf 1
br-rtr(config-router)# ospf router-id 10.10.10.2
br-rtr(config-router)# passive-interface default
br-rtr(config-router)# no passive-interface tunnel.0
br-rtr(config-router)# no passive-interface fw
br-rtr(config-router)# network 10.10.10.0/30 area 0
br-rtr(config-router)# network 10.20.10.0/30 area 0
br-rtr(config-router)# exit
br-rtr(config)# end
br-rtr# write memory
```

> **Проверка `[BR-RTR]`:**
> - `show running-config` — `hostname br-rtr`, `ip domain-name au-team.irpo`, `net_admin`, пулы NAT, `tunnel.0`, `router ospf 1`.
> - `show ntp timezone` — выводит `utc+3`.
> - `show ip interface brief` — `isp` (`172.16.2.2/28`), `fw` (`10.20.10.1/30`), `tunnel.0` (`10.10.10.2/30`) в состоянии `up`.
> - `show interface tunnel.0` — `up`, `Tunnel mode: GRE`; `ping 10.10.10.1` и `ping 77.88.8.7` успешны.
> - `show ip ospf neighbor` — сосед `HQ-RTR` (`10.10.10.1`) на `tunnel.0` уже в состоянии **`FULL`** (сосед `BR-FW` появится после Этапа 7).

---

### Устройство 7 (крыло BR): `BR-FW` (Ideco NGFW)

На межсетевом экране `BR-FW` выполняются **все** его настройки целиком: первичная инициализация интерфейса в локальной консоли, далее имя, часовой пояс, интерфейсы, отключение SNAT, правила фильтрации и настройка OSPF с MD5 через веб-консоль **Ideco NGFW** (`https://10.20.30.1:8443`).

*Документация:* `docs.ideco.ru` (разделы «Первоначальная настройка», «Сетевые интерфейсы», «Межсетевой экран / SNAT», «Сервисы -> Маршрутизация -> OSPF»).

#### Шаг 7.1. Первичная инициализация в локальной консоли и вход в веб-консоль

1. В локальной текстовой консоли **Ideco NGFW** задайте для внутреннего интерфейса (например, `iif1`) статический IP **`10.20.30.1/29`** (или `iif0`: `10.20.20.1/28`), чтобы открыть веб-консоль с узла локальной сети.
2. На клиентской машине `BR-CLI` временно (или сразу по целевой схеме) назначьте IP `10.20.30.2/29` и откройте в браузере **`https://10.20.30.1:8443`**, подтвердите самоподписанный сертификат и авторизуйтесь учётной записью администратора.

#### Шаг 7.2. Имя узла, часовой пояс и сетевые интерфейсы

1. В разделе **Настройки -> Имя сервера / Домен** укажите FQDN **`br-fw.au-team.irpo`**.
2. В разделе **Настройки -> Дата и время** выберите часовой пояс **`Europe/Moscow` (UTC+3)**.
3. В разделе **Сеть -> Сетевые интерфейсы** настройте три интерфейса:
   - **`oif0`** (тип: **Внешний**): IPv4 **`10.20.10.2/30`**, шлюз по умолчанию **`10.20.10.1`** (`BR-RTR`).
   - **`iif0`** (тип: **Локальный**): IPv4 **`10.20.20.1/28`** (сегмент `BR-SRV`).
   - **`iif1`** (тип: **Локальный**): IPv4 **`10.20.30.1/29`** (сегмент `BR-CLI`).

#### Шаг 7.3. Отключение SNAT и правила фильтрации трафика

1. **Отключение маскарадинга (SNAT):** в разделе **Межсетевой экран -> Правила трафика / SNAT** отключите или удалите правила SNAT для подсетей `10.20.20.0/28` и `10.20.30.0/29` на интерфейс `oif0`, чтобы трафик в HQ и Интернет уходил с исходными адресами (NAT в Интернет выполняется на `BR-RTR`).
2. **Правила фильтрации трафика («Межсетевой экран» -> «Фильтрация трафика»):**
   - Создайте разрешающее правило (**Разрешить**) для транзитного трафика между `10.20.20.0/28`, `10.20.30.0/29`, сетями HQ (`10.10.0.0/16`) и внешним направлением (`oif0`).
   - Создайте разрешающее правило (**Разрешить**) для протокола **OSPF (IP-протокол `89`)** на интерфейсе `oif0` между `10.20.10.2`, `10.20.10.1` и multicast-адресами `224.0.0.5`, `224.0.0.6`.

#### Шаг 7.4. Настройка OSPF с MD5 в веб-консоли Ideco NGFW

1. Перейдите в раздел **Сервисы -> Маршрутизация -> OSPF**.
2. Включите OSPF и задайте **`Router ID`**: **`10.20.10.2`**.
3. Добавьте интерфейс **`oif0`** (`10.20.10.2/30`):
   - **Зона (Area):** `0` (`0.0.0.0`).
   - **Аутентификация:** **MD5**, **ID ключа:** `1`, **пароль:** `P@ssw0rd`.
   - **Пассивный интерфейс:** отключён.
4. Добавьте локальные интерфейсы/сети **`iif0`** (`10.20.20.0/28`) и **`iif1`** (`10.20.30.0/29`) в **Зону `0` (`0.0.0.0`)** с включённым флагом **Пассивный интерфейс**.
5. Сохраните и примените конфигурацию.

> **Проверка `[BR-FW]` (и сходимость OSPF во всей сети):**
> - В веб-консоли Ideco NGFW (`Диагностика -> Ping`): `ping 10.20.10.1`, `ping 10.10.100.2` (`HQ-SRV`), `ping 77.88.8.7` успешны.
> - В статусе OSPF на `BR-FW` получены маршруты HQ (`10.10.100.0/27`, `10.10.200.0/28`, `10.10.30.0/29`).
> - На `[BR-RTR]`: `show ip ospf neighbor` — оба соседа (`10.10.10.1` на `tunnel.0` и `10.20.10.2` на `fw`) в состоянии **`FULL`**.
> - На `[HQ-RTR]`: `show ip route ospf` — присутствуют маршруты `10.20.10.0/30`, `10.20.20.0/28`, `10.20.30.0/29` через `tunnel.0`.

---

### Устройство 8 (крыло BR): `BR-SRV` (Альт Сервер 10.4)

На сервере `BR-SRV` выполняются все настройки: FQDN, часовой пояс, сеть `etcnet`, создание `sshuser` (UID `2026`), настройка `/etc/sudoers` через `visudo` и hardening SSH через `vim`.

*Документация:* `docs.altlinux.org` (`etcnet`, `control sudo`, `visudo`, `/etc/openssh/sshd_config`).

#### Шаг 8.1. Идентификация и часовой пояс

Задаём FQDN `br-srv.au-team.irpo` и часовой пояс `Europe/Moscow`.

```bash
[BR-SRV]
hostnamectl set-hostname br-srv.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

#### Шаг 8.2. Настройка сети `etcnet` через `vim`

Открываем `/etc/net/ifaces/ens3/options` в `vim`.

```bash
[BR-SRV]
vim /etc/net/ifaces/ens3/options
```

Задаём статический режим (`i` -> ввод -> `Esc` -> `:wq`):

```ini
TYPE=eth
BOOTPROTO=static
DISABLED=no
```

Открываем `/etc/net/ifaces/ens3/ipv4address` в `vim`.

```bash
[BR-SRV]
vim /etc/net/ifaces/ens3/ipv4address
```

Вписываем IPv4-адрес `10.20.20.2/28` (`i` -> ввод -> `Esc` -> `:wq`):

```text
10.20.20.2/28
```

Открываем `/etc/net/ifaces/ens3/ipv4route` в `vim`.

```bash
[BR-SRV]
vim /etc/net/ifaces/ens3/ipv4route
```

Вписываем маршрут по умолчанию на `BR-FW iif0` (`i` -> ввод -> `Esc` -> `:wq`):

```text
default via 10.20.20.1
```

Открываем `/etc/net/ifaces/ens3/resolv.conf` в `vim` и указываем DNS-сервер `HQ-SRV` (`10.10.100.2`) и домен поиска `au-team.irpo`.

```bash
[BR-SRV]
vim /etc/net/ifaces/ens3/resolv.conf
```

Содержимое файла (`i` -> ввод -> `Esc` -> `:wq`):

```text
search au-team.irpo
nameserver 10.10.100.2
```

Перезапускаем сеть на `BR-SRV`.

```bash
[BR-SRV]
systemctl restart network
```

#### Шаг 8.3. Пользователь `sshuser` (UID `2026`) и настройка `/etc/sudoers`

Создаём пользователя `sshuser` с UID `2026` и паролем `P@ssw0rd`.

```bash
[BR-SRV]
useradd -u 2026 -m -s /bin/bash sshuser
echo "sshuser:P@ssw0rd" | chpasswd
```

Добавляем `sshuser` в группу `wheel` и разрешаем ей `sudo` через механизм `control`.

```bash
[BR-SRV]
usermod -aG wheel sshuser
control sudo wheelonly
```

Открываем `/etc/sudoers` в `vim` через `visudo`.

```bash
[BR-SRV]
EDITOR=vim visudo
```

Переходим в конец файла (`G`), нажимаем `o`, добавляем строку беспарольного `sudo` для `sshuser` и сохраняем (`Esc` -> `:wq`):

```text
sshuser ALL=(ALL) NOPASSWD: ALL
```

Проверяем синтаксис `/etc/sudoers`.

```bash
[BR-SRV]
visudo -c
```

#### Шаг 8.4. Hardening SSH через `vim`

Создаём и открываем файл баннера `/etc/openssh/banner` в `vim`.

```bash
[BR-SRV]
vim /etc/openssh/banner
```

Вписываем текст баннера (`i` -> ввод -> `Esc` -> `:wq`):

```text
Authorized access only
```

Открываем `/etc/openssh/sshd_config` в `vim`.

```bash
[BR-SRV]
vim /etc/openssh/sshd_config
```

Находим (или раскомментируем/добавляем) параметры ограничения попыток входа и баннера (и при необходимости смены порта, если используется на стенде), сохраняем (`Esc` -> `:wq`):

```ini
MaxAuthTries 2
Banner /etc/openssh/banner
```

Проверяем синтаксис OpenSSH и перезапускаем службу `openssh-server` *(на некоторых сборках — `sshd`)*.

```bash
[BR-SRV]
sshd -t
systemctl enable --now openssh-server
systemctl restart openssh-server
```

> **Проверка `[BR-SRV]`:**
> - `hostnamectl` и `timedatectl` — `br-srv.au-team.irpo`, `Europe/Moscow`.
> - `ip -c -br a` — `ens3` в `UP` с адресом `10.20.20.2/28`.
> - `id sshuser` — `uid=2026(sshuser) ...`.
> - `su - sshuser -c "sudo -n whoami"` — выводит `root` без запроса пароля.
> - `systemctl status openssh-server` — `active (running)`.
> - `ping -c 3 hq-srv.au-team.irpo` — разрешает имя через `HQ-SRV` и успешно обменивается пакетами через GRE-туннель.

---

### Устройство 9 (крыло BR): `BR-CLI` (Альт Рабочая станция 10.4)

Завершаем построение всей инфраструктуры настройкой конечного клиента `BR-CLI`: имя, часовой пояс и статическая адресация через GUI NetworkManager.

*Документация:* `docs.altlinux.org` (`hostnamectl`, `timedatectl`, NetworkManager GUI).

#### Шаг 9.1. Идентификация и часовой пояс

Задаём FQDN `br-cli.au-team.irpo` и часовой пояс `Europe/Moscow`.

```bash
[BR-CLI]
hostnamectl set-hostname br-cli.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

#### Шаг 9.2. Статическая настройка сети через GUI NetworkManager

1. Откройте настройки сети на рабочем столе (**Изменить соединения** для `ens3` / `Wired connection 1`).
2. На вкладке **Параметры IPv4** выберите способ **Вручную**.
3. В разделе **Адреса** нажмите **Добавить** и укажите:
   - **Адрес:** `10.20.30.2`
   - **Маска сети:** `255.255.255.248` (или префикс `29`)
   - **Шлюз:** `10.20.30.1`
4. В поле **Серверы DNS** укажите **`10.10.100.2`** (`HQ-SRV`).
5. В поле **Домены поиска** укажите **`au-team.irpo`**.
6. Сохраните параметры и переподключите соединение.

*(Альтернативно через терминал: `nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 10.20.30.2/29 ipv4.gateway 10.20.30.1 ipv4.dns 10.10.100.2 ipv4.dns-search au-team.irpo` и `nmcli connection up "Wired connection 1"`.)*

> **Проверка `[BR-CLI]` (сквозная связность всей инфраструктуры):**
> - `ip -c -br a` — `ens3` в `UP` с адресом `10.20.30.2/29`.
> - `nslookup hq-srv.au-team.irpo`, `nslookup br-srv.au-team.irpo`, `nslookup 10.10.100.1`, `nslookup altlinux.org` — корректное разрешение имён через `HQ-SRV`.
> - `ping -c 3 hq-cli.au-team.irpo` и `ping -c 3 77.88.8.7` — успешный сквозной обмен с крылом HQ и доступ в Интернет через `BR-RTR -> ISP`.
> - `ssh sshuser@10.20.20.2` и `ssh -p 2026 sshuser@10.10.100.2` — отображается баннер `Authorized access only`, при 2 неверных паролях соединение закрывается.

---

## 4. Итоговая проверка всей конфигурации

| Узел | Команда / Метод проверки | Ожидаемый результат |
| :--- | :--- | :--- |
| **ISP** | `hostnamectl` и `timedatectl` | `isp.au-team.irpo`, `Europe/Moscow` |
| **ISP** | `ip -c -br a` и `ip r` | `ens3` (DHCP + default route), `ens4` (`172.16.1.1/28`), `ens5` (`172.16.2.1/28`) UP |
| **ISP** | `iptables -t nat -L -v -n` | Правила `MASQUERADE` для `172.16.1.0/28` и `172.16.2.0/28` на `ens3` |
| **HQ-RTR** | `show running-config` | `hostname hq-rtr`, `ip domain-name au-team.irpo`, `ntp timezone utc+3`, `net_admin`, пулы NAT `NAT-VL100/200/999` |
| **HQ-RTR** | `show ip interface brief` | `isp`, `vl100`, `vl200`, `vl999`, `tunnel.0` в состоянии `up` |
| **HQ-RTR** | `show interface tunnel.0` | `up`, `Tunnel mode: GRE`, источник `172.16.1.2`, назначение `172.16.2.2`, IP `10.10.10.1/30` |
| **HQ-RTR** | `show ip ospf neighbor` | Сосед `BR-RTR` (`10.10.10.2`) в состоянии `FULL` только на `tunnel.0` |
| **HQ-SW** | `ovs-vsctl show` и `ip -c -br a` | Мост `br0`, `ens3` trunk `100,200,999`, `ens4` tag `100`, `ens5` tag `200`, `mgmt` `10.10.30.2/29` UP |
| **HQ-SRV** | `id sshuser`, `su - sshuser -c "sudo -n whoami"`, `systemctl status dnsmasq openssh-server` | UID `2026`, `root`, службы активны |
| **HQ-CLI** | `ip -c -br a`, `ping -c 3 br-cli.au-team.irpo`, `ping -c 3 ya.ru` | IP по DHCP (`10.10.200.x/28`), сквозная связь с BR-CLI и Интернетом работает |
| **BR-RTR** | `show ip ospf neighbor` | Сосед `HQ-RTR` (`10.10.10.1`) на `tunnel.0` и сосед `BR-FW` (`10.20.10.2`) на `fw`, оба `FULL` |
| **BR-FW** | Веб-консоль Ideco NGFW | `oif0`, `iif0`, `iif1` активны; SNAT отключён; OSPF `Router ID 10.20.10.2` получает маршруты HQ |
| **BR-SRV** | `id sshuser`, `su - sshuser -c "sudo -n whoami"`, `systemctl status openssh-server` | UID `2026`, `root`, служба активна |
| **BR-CLI** | `ping -c 3 hq-cli.au-team.irpo`, `ping -c 3 ya.ru` | Сквозная связь с HQ-CLI через туннель и доступ в Интернет через `BR-RTR -> ISP` работают |

---

## 5. Возможные ошибки и способы их устранения

1. **На `HQ-SW` не устанавливается `openvswitch` на Шаге 3.1**
   - *Причина:* ещё не настроен `ISP` или `HQ-RTR` (`vl999` и NAT), либо не прописан DNS в `/etc/resolv.conf`.
   - *Устранение:* убедитесь, что разделы `ISP` и `HQ-RTR` полностью выполнены, проверьте `ping 10.10.30.1` и `ping 77.88.8.7` с `HQ-SW`.

2. **Пропадает конфигурация Open vSwitch на `HQ-SW` после `systemctl restart network`**
   - *Причина:* в `/etc/net/ifaces/default/options` оставлен параметр `OVS_REMOVE=yes`.
   - *Устранение:* откройте `vim /etc/net/ifaces/default/options` и замените на `OVS_REMOVE=no`.

3. **GRE-туннель `tunnel.0` не поднимается**
   - *Причина:* перепутаны местами локальный и удалённый IP в `ip tunnel <local> <remote> mode gre` либо отсутствует связность между `172.16.1.2` и `172.16.2.2`.
   - *Устранение:* убедитесь, что на `HQ-RTR` указано `ip tunnel 172.16.1.2 172.16.2.2 mode gre`, на `BR-RTR` — `ip tunnel 172.16.2.2 172.16.1.2 mode gre`, и проверьте `ping 172.16.2.2` с `HQ-RTR`.

4. **OSPF застревает в состоянии `INIT` / `EXSTART` или нет соседства с `BR-FW`**
   - *Причина 1:* несовпадение `router-id` (конфликт одинаковых ID), Key ID (`1`) или пароля MD5 (`P@ssw0rd`).
   - *Причина 2:* в **Ideco NGFW** не добавлено разрешающее правило для IP-протокола `89` (OSPF) и multicast `224.0.0.5`/`224.0.0.6` на интерфейсе `oif0`.
   - *Устранение:* проверьте уникальность `Router ID` (`10.10.10.1`, `10.10.10.2`, `10.20.10.2`), параметры MD5 и правила фильтрации на `BR-FW`.

5. **Нет доступа в Интернет из внутренних сетей за `HQ-RTR` или `BR-RTR`**
   - *Причина:* не созданы пулы `ip nat pool` или они не привязаны к `ip nat source dynamic inside-to-outside pool <NAME> overload interface isp`, либо на `BR-FW` (Ideco NGFW) не отключён SNAT.
   - *Устранение:* проверьте наличие пулов `NAT-VL100/200/999` на `HQ-RTR` и `NAT-FW/BR-SRV/BR-CLI` на `BR-RTR`, а в Ideco NGFW отключите SNAT для внутренних сетей филиала.

6. **Пользователь `sshuser` не может выполнить `sudo` без пароля**
   - *Причина:* правило не добавлено в `/etc/sudoers` или не выставлена политика `control sudo wheelonly`.
   - *Устранение:* выполните `EDITOR=vim visudo`, добавьте `sshuser ALL=(ALL) NOPASSWD: ALL`, проверьте `visudo -c` и выполните `control sudo wheelonly`.

7. **`dnsmasq` не запускается с ошибкой на `listen-address`**
   - *Причина:* интерфейс с указанным адресом ещё не поднят или в конфиге допущена опечатка.
   - *Устранение:* проверьте `dnsmasq --test` и `ip -c -br a`. Убедитесь, что `10.10.100.2` назначен на `ens3`, либо временно закомментируйте строку `#listen-address=` в `vim /etc/dnsmasq.conf` и перезапустите службу.
