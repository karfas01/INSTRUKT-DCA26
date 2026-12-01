# Инструкция по настройке сетевой инфраструктуры (Модуль 1, ГИА ДЭ 2026)

Данная инструкция разработана на основании памятки [DemoEx.md](DemoEx.md), схемы сети [map.png](map.png), задания [Задание 1 Модуль 2026.pdf](Задание%201%20Модуль%202026.pdf) и официальной документации **EcoRouterOS** (`docs.ecorouter.ru`), **Альт Линукс / Базальт СПО** (`docs.altlinux.org`, `www.basealt.ru/documentation`), **Ideco NGFW** (`docs.ideco.ru`) и **Open vSwitch**.

---

## 1. Краткий анализ задания и топологии

### 1.1. Область применения
Файл [Задание 1 Модуль 2026.pdf](Задание%201%20Модуль%202026.pdf) содержит полный комплект заданий (Модули 1–3), однако название файла («Задание 1 Модуль 2026») и памятка [DemoEx.md](DemoEx.md) относятся к **Модулю 1 «Настройка сетевой инфраструктуры»** (пункты 1–11, Таблицы 1–3). В рамках данного модуля выстраивается базовая сетевая связность между центральным офисом (**HQ**), филиалом (**BR**) и внешней сетью (**Internet**) через узел провайдера (**ISP**).

### 1.2. Состав оборудования и интерфейсов (по `map.png` и Таблице 1)

| Устройство | ОС / Платформа | Интерфейсы по `map.png` | Назначение в топологии |
| :--- | :--- | :--- | :--- |
| **ISP** | Альт Сервер 10.4 | `ens3` (Net), `ens4` (к HQ-RTR), `ens5` (к BR-RTR) | Имитация провайдера, DHCP-клиент на аплинке, PAT/MASQUERADE для HQ-RTR и BR-RTR |
| **HQ-RTR** | ОС EcoRouter | `ge0` (к ISP `ens4`), `ge1` (к HQ-SW `ens3`), `tunnel.0` | Пограничный маршрутизатор HQ, Router-on-a-Stick (VLAN 100/200/999), DHCP-сервер, GRE, OSPF, NAT |
| **HQ-SW** | Виртуальный коммутатор (OVS / Альт Сервер) | `ens3` (trunk к HQ-RTR), `ens4` (к HQ-SRV), `ens5` (к HQ-CLI) | Коммутатор доступа офиса HQ, разделение трафика по VLAN 100, 200, 999 |
| **HQ-SRV** | Альт Сервер 10.4 | `ens3` (к HQ-SW `ens4`) | Сервер офиса HQ, основной DNS-сервер (`dnsmasq`), доступ по SSH (`sshuser`) |
| **HQ-CLI** | Альт Рабочая станция 10.4 | `ens3` (к HQ-SW `ens5`) | Клиентская станция HQ, получает IP по DHCP от HQ-RTR |
| **BR-RTR** | ОС EcoRouter | `ge0` (к ISP `ens5`), `ge1` (к BR-FW `oif0`), `tunnel.0` | Пограничный маршрутизатор BR, GRE-туннель к HQ-RTR, OSPF, NAT |
| **BR-FW** | Ideco NGFW | `oif0` (к BR-RTR `ge1`), `iif0` (к BR-SRV), `iif1` (к BR-CLI) | Межсетевой экран филиала BR, маршрутизация OSPF и фильтрация трафика |
| **BR-SRV** | Альт Сервер 10.4 | `ens3` (к BR-FW `iif0`) | Сервер филиала BR, доступ по SSH (`sshuser`) |
| **BR-CLI** | Альт Рабочая станция 10.4 | `ens3` (к BR-FW `iif1`) | Клиентская станция филиала BR |

### 1.3. Недостающая информация, расхождения и принятые проектные решения

При сопоставлении [DemoEx.md](DemoEx.md), [map.png](map.png) и [Задание 1 Модуль 2026.pdf](Задание%201%20Модуль%202026.pdf) выявлены следующие пробелы и расхождения:

1. **Расхождение масок в сегменте BR (`BR-SRV` и `BR-CLI`)**:
   - *В чём проблема:* в `DemoEx.md` указаны блоки `10.20.20.0/26` и `10.20.30.0/26`, тогда как в PDF (стр. 5) жёстко требуется выделить из `10.20.20.0/26` сеть размером **не более 16 адресов** для `BR-SRV` и из `10.20.30.0/26` сеть размером **не более 8 адресов** для `BR-CLI`.
   - *Принятый вариант:* строго выполняем критерий PDF — используем **`10.20.20.0/28`** (16 адресов, 14 хостов) для `BR-SRV` и **`10.20.30.0/29`** (8 адресов, 6 хостов) для `BR-CLI`.

2. **Отсутствует адресация линка `FW-NET` между `BR-RTR (ge1)` и `BR-FW (oif0)`**:
   - *В чём проблема:* ни на `map.png`, ни в PDF, ни в `DemoEx.md` не указана подсеть для транзитного стыка `BR-RTR` — `BR-FW`. При этом п. 7 требует поднять OSPF на `BR-FW` и `BR-RTR`, а п. 1 требует приватные IPv4-адреса.
   - *Принятый вариант:* выделить минимальную приватную сеть «точка-точка» **`10.20.10.0/30`** (`BR-RTR ge1`: `10.20.10.1/30`, `BR-FW oif0`: `10.20.10.2/30`), шлюз по умолчанию для `BR-FW` — `10.20.10.1`.

3. **Платформа `BR-FW` (Таблица 1: «Xfirewall или ideco»)**:
   - *Принятый вариант:* в качестве межсетевого экрана используется **Ideco NGFW** (веб-консоль управления на порту `8443`, интерфейсы `oif0`, `iif0`, `iif1`, настройка OSPF с MD5 и отключение NAT/маскарадинга выполняются через веб-интерфейс Ideco NGFW).

4. **Не конкретизирована платформа `HQ-SW` (`ens3`, `ens4`, `ens5`) и отсутствие OVS по умолчанию**:
   - *В чём проблема:* `HQ-SW` отсутствует в Таблице 1 ВМ, а пакет `openvswitch` по умолчанию не установлен на Альт Сервер. Чтобы установить его из репозитория через `HQ-RTR`, до поднятия OVS требуется временный VLAN-интерфейс через `ip link`.
   - *Принятый вариант:* на `HQ-SW` временно поднимается VLAN-подинтерфейс через `ip link` для установки `openvswitch`, затем мост `br0` и порт управления `vlan999` (`10.10.30.2/29`) оформляются постоянно через **`etcnet`** (`TYPE=ovsbr` и `TYPE=ovsport`).

5. **Опечатки в `DemoEx.md` для GRE-туннеля и DNS**:
   - *GRE-туннель в `DemoEx.md` (строки 65–66):* в памятке перепутан порядок аргументов `ip tunnel`. В EcoRouterOS первым указывается **локальный** адрес (источник), вторым — **удалённый** (назначение): `ip tunnel <local_ip> <remote_ip> mode gre`.
   - *DNS в `DemoEx.md` (строка 98):* указан пример `address=/br-rtr.au-team.irpo/10.100.100.1`, но адрес `10.100.100.1` отсутствует в адресном плане, а директива `address=` в `dnsmasq` создаёт только `A`-запись и **не создаёт `PTR`**. Для узлов с типом `A, PTR` из Таблицы 3 используется `host-record=`.

6. **Многоинтерфейсные устройства в Таблицах 2 и 3 (PDF)**:
   - *Принятый вариант:* для `HQ-RTR` (`A, PTR`) выбран адрес `10.10.100.1`, для `BR-RTR` (`A`) — `10.20.10.1`, для `BR-FW` (`A`) — `10.20.10.2`. Для `HQ-CLI` (DHCP) используется первый адрес пула `10.10.200.2` (с актуализацией после получения адреса).

### 1.4. Сводная таблица адресации (Таблица 2 из PDF)

| Имя устройства | IP-адрес (и маска) | Шлюз по умолчанию | Примечание / Интерфейс |
| :--- | :--- | :--- | :--- |
| **ISP** | `ens3`: DHCP<br>`ens4`: `172.16.1.1/28`<br>`ens5`: `172.16.2.1/28` | По DHCP на `ens3` | Дополнительно к Таблице 2 |
| **BR-FW** | `oif0`: `10.20.10.2/30`<br>`iif0`: `10.20.20.1/28`<br>`iif1`: `10.20.30.1/29` | `10.20.10.1` | Транзитная сеть `10.20.10.0/30` принята по п. 1.3 |
| **HQ-RTR** | `ge0 (isp)`: `172.16.1.2/28`<br>`vl100`: `10.10.100.1/27`<br>`vl200`: `10.10.200.1/28`<br>`vl999`: `10.10.30.1/29`<br>`tunnel.0`: `10.10.10.1/30` | `172.16.1.1` | Основной LAN-интерфейс в DNS: `10.10.100.1` |
| **BR-RTR** | `ge0 (isp)`: `172.16.2.2/28`<br>`ge1 (fw)`: `10.20.10.1/30`<br>`tunnel.0`: `10.10.10.2/30` | `172.16.2.1` | Интерфейс в сторону BR-FW: `10.20.10.1` |
| **HQ-SRV** | `10.10.100.2/27` | `10.10.100.1` | Интерфейс `ens3` (VLAN 100) |
| **HQ-CLI** | `10.10.200.2/28` (DHCP) | `10.10.200.1` | Интерфейс `ens3` (VLAN 200, диапазон `.2`–`.14`) |
| **BR-SRV** | `10.20.20.2/28` | `10.20.20.1` | Интерфейс `ens3` (`iif0` BR-FW) |
| **BR-CLI** | `10.20.30.2/29` | `10.20.30.1` | Интерфейс `ens3` (`iif1` BR-FW) |

### 1.5. План DNS-записей (Таблица 3 из PDF)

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

## 2. Этапы решения

### Этап 1. Базовая идентификация устройств (FQDN) и настройка часового пояса

Задаём полные доменные имена (`<hostname>.au-team.irpo`) и часовой пояс **Europe/Moscow (UTC+3)** на всех узлах (кроме виртуального коммутатора, согласно п. 11 PDF).

*Документация:* `docs.altlinux.org` (`hostnamectl`, `timedatectl`), `docs.ecorouter.ru` (`hostname`, `ip domain-name`, `ntp timezone`), `docs.ideco.ru`.

#### Шаг 1.1. Имя узла и часовой пояс на Linux-машинах

Задаём FQDN на маршрутизаторе `ISP`, чтобы однозначно идентифицировать узел в домене `au-team.irpo`.

```bash
[ISP]
hostnamectl set-hostname isp.au-team.irpo
```

Устанавливаем часовой пояс Москва (`Europe/Moscow`) на `ISP`.

```bash
[ISP]
timedatectl set-timezone Europe/Moscow
```

Задаём FQDN на сервере `HQ-SRV`.

```bash
[HQ-SRV]
hostnamectl set-hostname hq-srv.au-team.irpo
```

Устанавливаем часовой пояс Москва на `HQ-SRV`.

```bash
[HQ-SRV]
timedatectl set-timezone Europe/Moscow
```

Задаём FQDN на сервере `BR-SRV`.

```bash
[BR-SRV]
hostnamectl set-hostname br-srv.au-team.irpo
```

Устанавливаем часовой пояс Москва на `BR-SRV`.

```bash
[BR-SRV]
timedatectl set-timezone Europe/Moscow
```

Задаём FQDN на клиентской станции `HQ-CLI`.

```bash
[HQ-CLI]
hostnamectl set-hostname hq-cli.au-team.irpo
```

Устанавливаем часовой пояс Москва на `HQ-CLI`.

```bash
[HQ-CLI]
timedatectl set-timezone Europe/Moscow
```

Задаём FQDN на клиентской станции `BR-CLI`.

```bash
[BR-CLI]
hostnamectl set-hostname br-cli.au-team.irpo
```

Устанавливаем часовой пояс Москва на `BR-CLI`.

```bash
[BR-CLI]
timedatectl set-timezone Europe/Moscow
```

#### Шаг 1.2. Имя узла, домен и часовой пояс на EcoRouter (`HQ-RTR`, `BR-RTR`)

Переходим в режим глобальной конфигурации на `HQ-RTR`.

```text
[HQ-RTR]
enable
configure terminal
```

Задаём имя хоста `hq-rtr` и доменное имя `au-team.irpo`.

```text
[HQ-RTR]
hostname hq-rtr
ip domain-name au-team.irpo
```

Устанавливаем часовой пояс UTC+3 (Москва) на `HQ-RTR` и сохраняем конфигурацию.

```text
[HQ-RTR]
ntp timezone utc+3
write memory
```

Переходим в режим глобальной конфигурации на `BR-RTR`.

```text
[BR-RTR]
enable
configure terminal
```

Задаём имя хоста `br-rtr` и доменное имя `au-team.irpo`.

```text
[BR-RTR]
hostname br-rtr
ip domain-name au-team.irpo
```

Устанавливаем часовой пояс UTC+3 (Москва) на `BR-RTR` и сохраняем конфигурацию.

```text
[BR-RTR]
ntp timezone utc+3
write memory
```

#### Шаг 1.3. Имя узла и часовой пояс на `BR-FW` (Ideco NGFW)

Настраиваем имя узла и часовой пояс на `BR-FW` через веб-консоль **Ideco NGFW** (после настройки интерфейса управления в Шаге 5.2 либо на мастере первоначальной настройки):
1. Перейдите в раздел **Настройки -> Имя сервера / Домен** (или **Система -> Параметры сервера**) и задайте полное имя **`br-fw.au-team.irpo`**.
2. В разделе **Настройки -> Дата и время** выберите часовой пояс **`Europe/Moscow` (UTC+3)**.

> **Проверка Этапа 1:**
> - На Linux-узлах (`ISP`, `HQ-SRV`, `BR-SRV`, `HQ-CLI`, `BR-CLI`): `hostnamectl` (ожидаем `<имя>.au-team.irpo`) и `timedatectl status` (ожидаем `Europe/Moscow (MSK, +0300)`).
> - На `HQ-RTR` и `BR-RTR`: `show running-config` (`hostname`, `ip domain-name au-team.irpo`) и `show ntp timezone` (`utc+3`).

---

### Этап 2. Настройка маршрутизатора `ISP` (адресация и выход в Интернет / NAT)

На `ISP` (Альт Сервер 10.4) интерфейсы настраиваются через `etcnet` (`/etc/net/ifaces/`). На `ens3` включается DHCP, на `ens4` и `ens5` задаются статические адреса (`172.16.1.1/28` и `172.16.2.1/28`), включается `ip_forward` и маскарадинг.

*Документация:* `docs.altlinux.org/ru-RU/index.html` и `www.basealt.ru/documentation` (разделы «Настройка сети через etcnet», «Файрвол в etcnet / iptables»).

#### Шаг 2.1. Настройка сетевых интерфейсов в `etcnet` на `ISP`

Настраиваем интерфейс `ens3` (в сторону `Net`) на получение параметров по DHCP.

```bash
[ISP]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=dhcp
DISABLED=no
EOF
```

Настраиваем интерфейс `ens4` (в сторону `HQ-RTR`) на статическую адресацию и назначаем IP `172.16.1.1/28` *(если каталог `/etc/net/ifaces/ens4` отсутствует, предварительно скопируйте или создайте его: `mkdir -p /etc/net/ifaces/ens4`)*.

```bash
[ISP]
cat << 'EOF' > /etc/net/ifaces/ens4/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
EOF
echo "172.16.1.1/28" > /etc/net/ifaces/ens4/ipv4address
```

Настраиваем интерфейс `ens5` (в сторону `BR-RTR`) со статическим IP `172.16.2.1/28` *(при отсутствии каталога предварительно создайте `/etc/net/ifaces/ens5`)*.

```bash
[ISP]
cat << 'EOF' > /etc/net/ifaces/ens5/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
EOF
echo "172.16.2.1/28" > /etc/net/ifaces/ens5/ipv4address
```

Перезапускаем сетевую службу на `ISP` для применения настроек.

```bash
[ISP]
systemctl restart network
```

#### Шаг 2.2. Включение пересылки пакетов и настройка NAT (`MASQUERADE`) на `ISP`

Включаем пересылку IPv4-пакетов (IP forwarding) на постоянной основе в `/etc/net/sysctl.conf`.

```bash
[ISP]
sed -i 's/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/' /etc/net/sysctl.conf
```

Дублируем параметр в `/etc/sysctl.d/99-ipforward.conf` (на случай отсутствия строки) и применяем настройки ядра.

```bash
[ISP]
echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-ipforward.conf
sysctl --system
```

Настраиваем динамическую трансляцию адресов (`MASQUERADE`) для подсетей `172.16.1.0/28` (HQ) и `172.16.2.0/28` (BR), выходящих в Интернет через `ens3`.

```bash
[ISP]
iptables -t nat -A POSTROUTING -s 172.16.1.0/28 -o ens3 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 172.16.2.0/28 -o ens3 -j MASQUERADE
```

Сохраняем правила `iptables` в `/etc/sysconfig/iptables` и включаем службу `iptables`.

```bash
[ISP]
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

> **Проверка Этапа 2 на `[ISP]`:**
> - `ip -c -br a` — `ens3` в `UP` (адрес по DHCP), `ens4` в `UP` (`172.16.1.1/28`), `ens5` в `UP` (`172.16.2.1/28`).
> - `ip r` и `cat /etc/resolv.conf` — присутствует маршрут по умолчанию через `ens3` и определён `nameserver`.
> - `cat /proc/sys/net/ipv4/ip_forward` — выводит `1`.
> - `iptables -t nat -L -v -n` — правила `MASQUERADE` для `172.16.1.0/28` и `172.16.2.0/28` на `out: ens3`.
> - `ping -c 3 77.88.8.7` — успешная связь с Интернетом.

---

### Этап 3. Коммутация в сегменте HQ (`HQ-SW`)

По умолчанию пакет `openvswitch` на Альт Сервер не установлен. Чтобы установить его из репозитория через маршрутизатор `HQ-RTR`, сначала создаём временный тегированный интерфейс через `ip link` (предварительно на `HQ-RTR` должны быть настроены интерфейсы `isp`, `vl999` и NAT — см. Этап 4), устанавливаем `openvswitch`, удаляем временный интерфейс и настраиваем постоянный мост и порт управления через `etcnet`.

*Документация:* `docs.altlinux.org` (раздел «Open vSwitch и etcnet: `TYPE=ovsbr`, `TYPE=ovsport`»).

#### Шаг 3.1. Временный VLAN-интерфейс через `ip link` и установка Open vSwitch

Поднимаем физический интерфейс `ens3` на `HQ-SW` и создаём поверх него временный VLAN-интерфейс `ens3.999` с тегом `999`.

```bash
[HQ-SW]
ip link set ens3 up
ip link add link ens3 name ens3.999 type vlan id 999
ip link set ens3.999 up
```

Назначаем временный IP-адрес `10.10.30.2/29`, шлюз `10.10.30.1` (`HQ-RTR`) и временный DNS `77.88.8.7` для доступа к репозиторию.

```bash
[HQ-SW]
ip addr add 10.10.30.2/29 dev ens3.999
ip route add default via 10.10.30.1
echo "nameserver 77.88.8.7" > /etc/resolv.conf
```

Обновляем индекс пакетов и устанавливаем пакет `openvswitch`.

```bash
[HQ-SW]
apt-get update
apt-get install -y openvswitch
```

Удаляем временный интерфейс `ens3.999` перед передачей `ens3` под управление Open vSwitch и включаем службу `openvswitch`.

```bash
[HQ-SW]
ip link del ens3.999
systemctl enable --now openvswitch
```

#### Шаг 3.2. Настройка OVS-моста, портов и порта управления (`etcnet`)

Настраиваем физические порты `ens3`, `ens4`, `ens5` в `/etc/net/ifaces/` без IP-адресов (включаются при старте).

```bash
[HQ-SW]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
ONBOOT=yes
EOF
```

Аналогично описываем физические порты `ens4` и `ens5` в `etcnet` *(при отсутствии каталогов предварительно создайте `/etc/net/ifaces/ens4` и `/etc/net/ifaces/ens5`)*.

```bash
[HQ-SW]
cat << 'EOF' > /etc/net/ifaces/ens4/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
ONBOOT=yes
EOF
cat << 'EOF' > /etc/net/ifaces/ens5/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
ONBOOT=yes
EOF
```

Создаём OVS-мост `br0` средствами `etcnet` (`/etc/net/ifaces/br0/options`).

```bash
[HQ-SW]
mkdir -p /etc/net/ifaces/br0
cat << 'EOF' > /etc/net/ifaces/br0/options
TYPE=ovsbr
BOOTPROTO=static
DISABLED=no
ONBOOT=yes
EOF
```

Создаём порт управления `vlan999` в VLAN 999 через `etcnet` (`TYPE=ovsport`), привязываем его к мосту `br0` и назначаем IP `10.10.30.2/29` со шлюзом `10.10.30.1`.

```bash
[HQ-SW]
mkdir -p /etc/net/ifaces/vlan999
cat << 'EOF' > /etc/net/ifaces/vlan999/options
TYPE=ovsport
BRIDGE=br0
VID=999
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
ONBOOT=yes
EOF
echo "10.10.30.2/29" > /etc/net/ifaces/vlan999/ipv4address
echo "default via 10.10.30.1" > /etc/net/ifaces/vlan999/ipv4route
```

Перезапускаем сетевую подсистему `etcnet`, чтобы поднялись мост `br0` и порт управления `vlan999`.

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

> **Проверка Этапа 3 на `[HQ-SW]`:**
> - `ovs-vsctl show` — отображается мост `br0` с портами `ens3` (`trunks: [100, 200, 999]`), `ens4` (`tag: 100`), `ens5` (`tag: 200`) и `vlan999` (`tag: 999`, `type: internal`).
> - `ip -c -br a` — интерфейс `vlan999` в состоянии `UP` с адресом `10.10.30.2/29`.

---

### Этап 4. Настройка пограничного маршрутизатора `HQ-RTR` (интерфейсы, VLAN, DHCP, NAT)

На `HQ-RTR` (ОС EcoRouter) настраиваем внешний интерфейс `isp` (`ge0`), Router-on-a-Stick на `ge1` с помощью `service-instance` и `rewrite pop 1` для VLAN 100, 200, 999, поднимаем DHCP-сервер для `HQ-CLI` и настраиваем PAT с обязательными пулами `ip nat pool`.

*Документация:* `docs.ecorouter.ru` (разделы «Настройка L3-интерфейсов и `service-instance`», «DHCP-сервер», «Динамический NAT и `ip nat pool`»).

#### Шаг 4.1. Настройка внешнего интерфейса `isp` и привязка к порту `ge0`

Создаём логический L3-интерфейс `isp` и назначаем адрес `172.16.1.2/28` (в сторону `ISP ens4`).

```text
[HQ-RTR]
configure terminal
interface isp
 ip address 172.16.1.2/28
 ip nat outside
 exit
```

Привязываем нетегированный физический порт `ge0` к интерфейсу `isp`.

```text
[HQ-RTR]
port ge0
 service-instance isp-link
  encapsulation untagged
  connect ip interface isp
  exit
 exit
```

Прописываем маршрут по умолчанию на шлюз провайдера `172.16.1.1`.

```text
[HQ-RTR]
ip route 0.0.0.0/0 172.16.1.1
```

#### Шаг 4.2. Создание VLAN-интерфейсов (100, 200, 999) и привязка к порту `ge1` (Router-on-a-Stick)

Создаём L3-интерфейс `vl100` (сегмент `HQ-SRV`), назначаем IP `10.10.100.1/27` и помечаем `ip nat inside`.

```text
[HQ-RTR]
interface vl100
 ip address 10.10.100.1/27
 ip nat inside
 exit
```

Создаём L3-интерфейс `vl200` (сегмент `HQ-CLI`), назначаем IP `10.10.200.1/28` и помечаем `ip nat inside`.

```text
[HQ-RTR]
interface vl200
 ip address 10.10.200.1/28
 ip nat inside
 exit
```

Создаём L3-интерфейс `vl999` (сеть управления), назначаем IP `10.10.30.1/29` и помечаем `ip nat inside`.

```text
[HQ-RTR]
interface vl999
 ip address 10.10.30.1/29
 ip nat inside
 exit
```

Настраиваем на физическом порту `ge1` три экземпляра `service-instance` с `encapsulation dot1q <VID>` (без `exact`), снятием тега `rewrite pop 1` и привязкой к L3-интерфейсам.

```text
[HQ-RTR]
port ge1
 service-instance vl100
  encapsulation dot1q 100
  rewrite pop 1
  connect ip interface vl100
  exit
 service-instance vl200
  encapsulation dot1q 200
  rewrite pop 1
  connect ip interface vl200
  exit
 service-instance vl999
  encapsulation dot1q 999
  rewrite pop 1
  connect ip interface vl999
  exit
 exit
```

#### Шаг 4.3. Настройка DHCP-сервера для VLAN 200 (`HQ-CLI`)

Создаём пул IP-адресов `HQ-CLI-POOL` из диапазона `10.10.200.2-10.10.200.14` (адрес маршрутизатора `10.10.200.1` исключён).

```text
[HQ-RTR]
ip pool HQ-CLI-POOL 10.10.200.2-10.10.200.14
```

Создаём экземпляр `dhcp-server 1`, привязываем пул `HQ-CLI-POOL`, задаём маску `/28`, шлюз (`10.10.200.1`), DNS (`10.10.100.2`) и доменный суффикс `au-team.irpo`.

```text
[HQ-RTR]
dhcp-server 1
 pool HQ-CLI-POOL 1
  mask 28
  gateway 10.10.200.1
  dns 10.10.100.2
  domain-name au-team.irpo
  exit
 exit
```

Активируем `dhcp-server 1` на интерфейсе `vl200`.

```text
[HQ-RTR]
interface vl200
 dhcp-server 1
 exit
```

#### Шаг 4.4. Настройка пулов NAT и динамической трансляции (PAT) на `HQ-RTR`

В EcoRouterOS для трансляции внутренних сетей создаются пулы `ip nat pool` с диапазонами адресов подсетей VLAN 100, VLAN 200 и VLAN 999.

```text
[HQ-RTR]
ip nat pool NAT-VL100 10.10.100.1-10.10.100.30
ip nat pool NAT-VL200 10.10.200.1-10.10.200.14
ip nat pool NAT-VL999 10.10.30.1-10.10.30.6
```

Привязываем созданные пулы к правилам динамического NAT с перегрузкой (`overload`) на внешнем интерфейсе `isp` и сохраняем конфигурацию.

```text
[HQ-RTR]
ip nat source dynamic inside-to-outside pool NAT-VL100 overload interface isp
ip nat source dynamic inside-to-outside pool NAT-VL200 overload interface isp
ip nat source dynamic inside-to-outside pool NAT-VL999 overload interface isp
write memory
```

> **Проверка Этапа 4 на `[HQ-RTR]`:**
> - `show ip interface brief` — интерфейсы `isp` (`172.16.1.2/28`), `vl100` (`10.10.100.1/27`), `vl200` (`10.10.200.1/28`), `vl999` (`10.10.30.1/29`) в состоянии `up`.
> - `show ip route` — присутствует маршрут `0.0.0.0/0 via 172.16.1.1`.
> - `show dhcp-server` — сервер `1` активен на `vl200`.
> - `ping 77.88.8.7` — успешная связь с Интернетом.

---

### Этап 5. Настройка сети филиала BR (`BR-RTR` и `BR-FW` / Ideco NGFW)

На `BR-RTR` настраиваем интерфейсы `isp` (`ge0`), `fw` (`ge1`) и PAT с пулами `ip nat pool` для всех подсетей филиала BR. На `BR-FW` (**Ideco NGFW**) настраиваем интерфейсы `oif0`, `iif0`, `iif1`, отключаем собственный маскарадинг/NAT и разрешаем транзитный трафик через веб-консоль.

*Документация:* `docs.ecorouter.ru`, `docs.ideco.ru` (разделы «Первоначальная настройка», «Сетевые интерфейсы», «Межсетевой экран / SNAT»).

#### Шаг 5.1. Базовая настройка интерфейсов и NAT с пулами на `BR-RTR`

Создаём L3-интерфейс `isp` (`172.16.2.2/28`) с флагом `ip nat outside` и привязываем к порту `ge0`.

```text
[BR-RTR]
configure terminal
interface isp
 ip address 172.16.2.2/28
 ip nat outside
 exit
port ge0
 service-instance isp-link
  encapsulation untagged
  connect ip interface isp
  exit
 exit
```

Создаём L3-интерфейс `fw` (`10.20.10.1/30`) с флагом `ip nat inside` и привязываем к порту `ge1` (в сторону `BR-FW oif0`).

```text
[BR-RTR]
interface fw
 ip address 10.20.10.1/30
 ip nat inside
 exit
port ge1
 service-instance fw-link
  encapsulation untagged
  connect ip interface fw
  exit
 exit
```

Прописываем маршрут по умолчанию на шлюз провайдера `172.16.2.1`.

```text
[BR-RTR]
ip route 0.0.0.0/0 172.16.2.1
```

Создаём пулы NAT (`ip nat pool`) для транзитной сети `FW-NET` и внутренних подсетей `BR-SRV` и `BR-CLI`, после чего настраиваем динамический NAT (`overload`) на интерфейс `isp` и сохраняем конфигурацию.

```text
[BR-RTR]
ip nat pool NAT-FW 10.20.10.1-10.20.10.2
ip nat pool NAT-BR-SRV 10.20.20.1-10.20.20.14
ip nat pool NAT-BR-CLI 10.20.30.1-10.20.30.6
ip nat source dynamic inside-to-outside pool NAT-FW overload interface isp
ip nat source dynamic inside-to-outside pool NAT-BR-SRV overload interface isp
ip nat source dynamic inside-to-outside pool NAT-BR-CLI overload interface isp
write memory
```

#### Шаг 5.2. Первоначальная настройка и интерфейсы на `BR-FW` (Ideco NGFW)

1. **Локальная консоль `BR-FW` (первичная инициализация):**
   - В текстовом мастере консоли Ideco NGFW назначьте локальный интерфейс управления (например, `iif0`) со статическим адресом **`10.20.20.1/28`** (либо `iif1` с **`10.20.30.1/29`**), чтобы получить доступ к веб-консоли с машины `BR-SRV` или `BR-CLI`.
2. **Подключение к веб-консоли Ideco NGFW:**
   - На `BR-CLI` (или `BR-SRV`) после назначения IP из соответствующей подсети откройте браузер и перейдите по адресу **`https://10.20.30.1:8443`** (или `https://10.20.20.1:8443`), подтвердите самоподписанный сертификат и авторизуйтесь учётной записью администратора.
3. **Настройка сетевых интерфейсов (раздел «Сеть» -> «Сетевые интерфейсы»):**
   - **`oif0`** (тип: **Внешний**): IPv4 **`10.20.10.2/30`**, шлюз по умолчанию **`10.20.10.1`** (`BR-RTR`).
   - **`iif0`** (тип: **Локальный**): IPv4 **`10.20.20.1/28`** (сегмент `BR-SRV`).
   - **`iif1`** (тип: **Локальный**): IPv4 **`10.20.30.1/29`** (сегмент `BR-CLI`).
4. **Отключение NAT (SNAT / Маскарадинг) на `BR-FW`:**
   - В разделе **Межсетевой экран -> Правила трафика / SNAT** удалите или отключите автоматический маскарадинг для трафика из сетей `10.20.20.0/28` и `10.20.30.0/29` на интерфейс `oif0`. Это обязательно, чтобы подсети филиала маршрутизировались к `HQ` и `BR-RTR` без подмены адресов (выход в Интернет транслируется на `BR-RTR` по п. 8 PDF).
5. **Правила фильтрации в межсетевом экране («Межсетевой экран» -> «Фильтрация трафика»):**
   - Создайте разрешающее правило (**Разрешить**) для транзитного трафика между локальными сетями `10.20.20.0/28`, `10.20.30.0/29`, сетями HQ (`10.10.0.0/16`) и внешним направлением (`oif0`).
   - Создайте разрешающее правило (**Разрешить**) для служебного протокола **OSPF (IP-протокол № `89`)** на интерфейсе `oif0` (источник/назначение: `10.20.10.2`, `10.20.10.1`, а также multicast `224.0.0.5` и `224.0.0.6`).

> **Проверка Этапа 5:**
> - На `[BR-RTR]`: `show ip interface brief` — `isp` (`172.16.2.2/28`) и `fw` (`10.20.10.1/30`) в `up`; `ping 10.20.10.2` и `ping 77.88.8.7` успешны.
> - В веб-консоли `[BR-FW]`: все три интерфейса (`oif0`, `iif0`, `iif1`) активны, в инструменте диагностики (**Диагностика -> Ping**) выполняется `ping 10.20.10.1` и `ping 77.88.8.7`.

---

### Этап 6. GRE-туннель и динамическая маршрутизация OSPF с MD5-аутентификацией

Создаём GRE-туннель `tunnel.0` (`10.10.10.0/30`) с корректным порядком IP (`<локальный_IP> <удалённый_IP>`) и настраиваем OSPF на `HQ-RTR`, `BR-RTR` и `BR-FW` с уникальными приватными `router-id` (`10.10.10.1`, `10.10.10.2`, `10.20.10.2`) и MD5-аутентификацией (`P@ssw0rd`).

*Документация:* `docs.ecorouter.ru` (GRE и OSPF), `docs.ideco.ru` (раздел «Сервисы -> Маршрутизация -> OSPF»).

#### Шаг 6.1. Настройка GRE-туннеля и OSPF на `HQ-RTR`

Создаём интерфейс `tunnel.0` на `HQ-RTR`: задаём IP `10.10.10.1/30`, указываем в `ip tunnel` **сначала локальный IP** (`172.16.1.2`), затем **удалённый IP** (`172.16.2.2`), и включаем MD5-аутентификацию OSPF.

```text
[HQ-RTR]
configure terminal
interface tunnel.0
 ip address 10.10.10.1/30
 ip tunnel 172.16.1.2 172.16.2.2 mode gre
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
```

Настраиваем процесс OSPF на `HQ-RTR`: задаём `ospf router-id 10.10.10.1`, переводим все интерфейсы в пассивный режим, открываем обмен только на `tunnel.0` и анонсируем сети HQ и туннеля в `area 0` (WAN-сеть `172.16.1.0/28` НЕ анонсируется).

```text
[HQ-RTR]
router ospf 1
 ospf router-id 10.10.10.1
 passive-interface default
 no passive-interface tunnel.0
 network 10.10.10.0/30 area 0
 network 10.10.100.0/27 area 0
 network 10.10.200.0/28 area 0
 network 10.10.30.0/29 area 0
 exit
write memory
```

#### Шаг 6.2. Настройка GRE-туннеля и OSPF на `BR-RTR`

Создаём интерфейс `tunnel.0` на `BR-RTR`: задаём IP `10.10.10.2/30`, указываем **сначала локальный IP** (`172.16.2.2`), затем **удалённый IP** (`172.16.1.2`), и включаем MD5-аутентификацию OSPF.

```text
[BR-RTR]
configure terminal
interface tunnel.0
 ip address 10.10.10.2/30
 ip tunnel 172.16.2.2 172.16.1.2 mode gre
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
```

Включаем MD5-аутентификацию OSPF на интерфейсе `fw` (`ge1` в сторону `BR-FW`).

```text
[BR-RTR]
interface fw
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
```

Настраиваем процесс OSPF на `BR-RTR`: задаём `ospf router-id 10.10.10.2`, переводим интерфейсы в `passive-interface default`, разрешаем обмен только на `tunnel.0` и `fw`, анонсируем сети `10.10.10.0/30` и `10.20.10.0/30`.

```text
[BR-RTR]
router ospf 1
 ospf router-id 10.10.10.2
 passive-interface default
 no passive-interface tunnel.0
 no passive-interface fw
 network 10.10.10.0/30 area 0
 network 10.20.10.0/30 area 0
 exit
write memory
```

#### Шаг 6.3. Настройка OSPF с MD5-аутентификацией на `BR-FW` (через веб-консоль Ideco NGFW)

В веб-консоли **Ideco NGFW** (`https://10.20.30.1:8443` или `https://10.20.20.1:8443`):
1. Перейдите в раздел **Сервисы -> Маршрутизация -> OSPF** (или **Сервисы -> OSPF**).
2. Включите OSPF и задайте **`Router ID`**: **`10.20.10.2`**.
3. Добавьте интерфейс **`oif0`** (`10.20.10.2/30`):
   - **Зона (Area):** `0` (`0.0.0.0`).
   - **Аутентификация:** выберите **MD5**, укажите **ID ключа:** `1` и **ключ (пароль):** `P@ssw0rd`.
   - **Пассивный интерфейс:** отключён (обмен с `BR-RTR` разрешён).
4. Добавьте анонсируемые локальные сети / интерфейсы **`iif0`** (`10.20.20.0/28`) и **`iif1`** (`10.20.30.0/29`) в **Зону `0` (`0.0.0.0`)** с включённым флагом **Пассивный интерфейс** (чтобы OSPF Hello не рассылались в сторону серверов и клиентов).
5. Сохраните и примените настройки.

> **Проверка Этапа 6:**
> - `[HQ-RTR]`: `show interface tunnel.0` — состояние `up`, `Tunnel mode: GRE`, `10.10.10.1/30`; `ping 10.10.10.2` успешен.
> - `[HQ-RTR]`: `show ip ospf neighbor` — сосед `10.10.10.2` (`BR-RTR`) на `tunnel.0` в состоянии **`FULL`**.
> - `[HQ-RTR]`: `show ip route ospf` — видны маршруты `10.20.10.0/30`, `10.20.20.0/28`, `10.20.30.0/29` через `tunnel.0`.
> - `[BR-RTR]`: `show ip ospf neighbor` — два соседа в состоянии **`FULL`**: `10.10.10.1` (`tunnel.0`) и `10.20.10.2` (`fw`).
> - `[BR-FW]`: в веб-консоли (раздел статуса OSPF / таблицы маршрутизации) присутствуют маршруты `10.10.100.0/27`, `10.10.200.0/28`, `10.10.30.0/29` через `10.20.10.1`.

---

### Этап 7. Настройка серверов и клиентских рабочих станций (`HQ-SRV`, `BR-SRV`, `HQ-CLI`, `BR-CLI`)

Настраиваем `etcnet` на серверах `HQ-SRV` и `BR-SRV`, а на рабочих станциях `HQ-CLI` и `BR-CLI` (Альт Рабочая станция 10.4) настраиваем сеть через графический интерфейс NetworkManager.

*Документация:* `docs.altlinux.org` (разделы «Настройка сети через `etcnet`», «Настройка сети в графическом интерфейсе NetworkManager»).

#### Шаг 7.1. Сеть на `HQ-SRV` (Альт Сервер 10.4, `etcnet`)

Настраиваем статический интерфейс `ens3` на `HQ-SRV` (`10.10.100.2/27`, шлюз `10.10.100.1`).

```bash
[HQ-SRV]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
EOF
echo "10.10.100.2/27" > /etc/net/ifaces/ens3/ipv4address
echo "default via 10.10.100.1" > /etc/net/ifaces/ens3/ipv4route
```

Временно указываем внешний DNS (`77.88.8.7`) для установки пакета `dnsmasq` и перезапускаем сеть.

```bash
[HQ-SRV]
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
```

#### Шаг 7.2. Сеть на `BR-SRV` (Альт Сервер 10.4, `etcnet`)

Настраиваем статический интерфейс `ens3` на `BR-SRV` (`10.20.20.2/28`, шлюз `10.20.20.1`, DNS `10.10.100.2`, домен поиска `au-team.irpo`).

```bash
[BR-SRV]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
EOF
echo "10.20.20.2/28" > /etc/net/ifaces/ens3/ipv4address
echo "default via 10.20.20.1" > /etc/net/ifaces/ens3/ipv4route
cat << 'EOF' > /etc/net/ifaces/ens3/resolv.conf
search au-team.irpo
nameserver 10.10.100.2
EOF
systemctl restart network
```

#### Шаг 7.3. Сеть на `HQ-CLI` через GUI (получение адреса по DHCP)

На рабочем столе Альт Рабочая станция 10.4 (`HQ-CLI`) настраиваем получение адреса по DHCP через графический интерфейс NetworkManager:
1. Нажмите правой кнопкой мыши по значку сети в области уведомлений (или откройте **Центр управления системой -> Настройки сети / Сетевые соединения**).
2. Выберите активное проводное соединение (`Wired connection 1` / `ens3`) и нажмите **Изменить** (значок шестерёнки).
3. Перейдите на вкладку **Параметры IPv4**.
4. В поле **Способ** выберите **Автоматически (DHCP)** и нажмите **Сохранить**.
5. Переподключите соединение (выключите и снова включите тумблер проводного подключения), чтобы получить адрес от `HQ-RTR`.

*(Альтернативно через терминал при необходимости: `nmcli connection modify "Wired connection 1" ipv4.method auto` и `nmcli connection up "Wired connection 1"`.)*

#### Шаг 7.4. Сеть на `BR-CLI` через GUI (статическая адресация)

На рабочем столе Альт Рабочая станция 10.4 (`BR-CLI`) настраиваем статическую адресацию через графический интерфейс NetworkManager:
1. Откройте настройки соединений аналогично Шагу 7.3 (**Изменить** для проводного соединения `ens3`).
2. На вкладке **Параметры IPv4** в поле **Способ** выберите **Вручную**.
3. В разделе **Адреса** нажмите **Добавить** и заполните:
   - **Адрес:** `10.20.30.2`
   - **Маска сети:** `255.255.255.248` (или префикс `29`)
   - **Шлюз:** `10.20.30.1`
4. В поле **Серверы DNS** укажите **`10.10.100.2`** (`HQ-SRV`).
5. В поле **Домены поиска** укажите **`au-team.irpo`**.
6. Нажмите **Сохранить** и переподключите сетевой интерфейс.

*(Альтернативно через терминал: `nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 10.20.30.2/29 ipv4.gateway 10.20.30.1 ipv4.dns 10.10.100.2 ipv4.dns-search au-team.irpo` и `nmcli connection up "Wired connection 1"`.)*

> **Проверка Этапа 7:**
> - `[HQ-CLI]`: `ip -c -br a` — интерфейс `ens3` получил адрес из пула `10.10.200.2`–`10.10.200.14/28`; `cat /etc/resolv.conf` содержит `nameserver 10.10.100.2` и `search au-team.irpo`.
> - `[HQ-SRV]` и `[BR-SRV]`: `ping -c 3 10.20.20.2` (с `HQ-SRV`) и `ping -c 3 10.10.100.2` (с `BR-SRV`) — успешный обмен пакетами.
> - `[BR-CLI]`: `ping -c 3 10.10.200.2` — успешный обмен пакетами с `HQ-CLI`.

---

### Этап 8. Локальные учётные записи и безопасность удалённого доступа (SSH)

На `HQ-SRV` и `BR-SRV` создаём `sshuser` (UID `2026`, пароль `P@ssw0rd`), выдаём беспарольный `sudo` непосредственно через `/etc/sudoers` (`visudo`) и `control sudo`, настраиваем баннер и ограничение попыток входа в `/etc/openssh/sshd_config`. На `HQ-RTR` и `BR-RTR` создаём `net_admin`.

*Документация:* `docs.altlinux.org` (разделы «Настройка `sudo`, `/etc/sudoers` и `control sudo`», «Настройка OpenSSH»), `docs.ecorouter.ru` (раздел «Управление пользователями»).

#### Шаг 8.1. Пользователь `sshuser` и настройка `/etc/sudoers` на `HQ-SRV` и `BR-SRV`

Создаём пользователя `sshuser` с идентификатором `2026` и задаём пароль `P@ssw0rd` на `HQ-SRV`.

```bash
[HQ-SRV]
useradd -u 2026 -m -s /bin/bash sshuser
echo "sshuser:P@ssw0rd" | chpasswd
```

Добавляем `sshuser` в группу `wheel` и разрешаем группе `wheel` запуск `sudo` через системный механизм `control` в Альт Линукс.

```bash
[HQ-SRV]
usermod -aG wheel sshuser
control sudo wheelonly
```

Открываем `/etc/sudoers` через `visudo` на `HQ-SRV` (либо проверяем синтаксис через `visudo -c` после правки) и добавляем правило беспарольного `sudo` для `sshuser` непосредственно в `/etc/sudoers` (в Альт Сервер `/etc/sudoers.d` по умолчанию может быть не подключён).

```bash
[HQ-SRV]
EDITOR="tee -a" visudo <<< "sshuser ALL=(ALL) NOPASSWD: ALL"
visudo -c
```

*(Если используете интерактивный `visudo`, просто добавьте в конец `/etc/sudoers` строку `sshuser ALL=(ALL) NOPASSWD: ALL` и сохраните файл.)*

Выполняем создание `sshuser` (UID `2026`), включение в `wheel` и настройку `control sudo` на `BR-SRV`.

```bash
[BR-SRV]
useradd -u 2026 -m -s /bin/bash sshuser
echo "sshuser:P@ssw0rd" | chpasswd
usermod -aG wheel sshuser
control sudo wheelonly
```

Добавляем право беспарольного `sudo` для `sshuser` в `/etc/sudoers` на `BR-SRV` и проверяем синтаксис.

```bash
[BR-SRV]
EDITOR="tee -a" visudo <<< "sshuser ALL=(ALL) NOPASSWD: ALL"
visudo -c
```

#### Шаг 8.2. Усиление безопасности SSH (Hardening) на `HQ-SRV` и `BR-SRV`

Создаём файл баннера `Authorized access only` на `HQ-SRV`.

```bash
[HQ-SRV]
echo "Authorized access only" > /etc/openssh/banner
```

В файле `/etc/openssh/sshd_config` на `HQ-SRV` задаём `MaxAuthTries 2` и `Banner /etc/openssh/banner`.

```bash
[HQ-SRV]
sed -i 's/^#*MaxAuthTries.*/MaxAuthTries 2/' /etc/openssh/sshd_config
sed -i 's|^#*Banner.*|Banner /etc/openssh/banner|' /etc/openssh/sshd_config
grep -q '^MaxAuthTries 2' /etc/openssh/sshd_config || echo "MaxAuthTries 2" >> /etc/openssh/sshd_config
grep -q '^Banner /etc/openssh/banner' /etc/openssh/sshd_config || echo "Banner /etc/openssh/banner" >> /etc/openssh/sshd_config
```

Проверяем конфигурацию OpenSSH и перезапускаем службу `openssh-server` на `HQ-SRV`.

```bash
[HQ-SRV]
sshd -t
systemctl enable --now openssh-server
systemctl restart openssh-server
```

Создаём файл баннера `Authorized access only` на `BR-SRV`.

```bash
[BR-SRV]
echo "Authorized access only" > /etc/openssh/banner
```

В файле `/etc/openssh/sshd_config` на `BR-SRV` задаём `MaxAuthTries 2` и `Banner /etc/openssh/banner`.

```bash
[BR-SRV]
sed -i 's/^#*MaxAuthTries.*/MaxAuthTries 2/' /etc/openssh/sshd_config
sed -i 's|^#*Banner.*|Banner /etc/openssh/banner|' /etc/openssh/sshd_config
grep -q '^MaxAuthTries 2' /etc/openssh/sshd_config || echo "MaxAuthTries 2" >> /etc/openssh/sshd_config
grep -q '^Banner /etc/openssh/banner' /etc/openssh/sshd_config || echo "Banner /etc/openssh/banner" >> /etc/openssh/sshd_config
```

Проверяем конфигурацию OpenSSH и перезапускаем службу `openssh-server` на `BR-SRV`.

```bash
[BR-SRV]
sshd -t
systemctl enable --now openssh-server
systemctl restart openssh-server
```

*(Примечание: если в конкретной сборке Альт Сервер юнит называется `sshd`, используйте `systemctl restart sshd`.)*

#### Шаг 8.3. Создание учётной записи `net_admin` на `HQ-RTR` и `BR-RTR`

Создаём пользователя `net_admin` с паролем `P@ssw0rd` и ролью `admin` на `HQ-RTR`.

```text
[HQ-RTR]
configure terminal
username net_admin
 password P@ssw0rd
 role admin
 exit
write memory
```

Создаём пользователя `net_admin` с паролем `P@ssw0rd` и ролью `admin` на `BR-RTR`.

```text
[BR-RTR]
configure terminal
username net_admin
 password P@ssw0rd
 role admin
 exit
write memory
```

> **Проверка Этапа 8:**
> - На `[HQ-SRV]` и `[BR-SRV]`: `id sshuser` — выводит `uid=2026(sshuser) ...`.
> - Проверка беспарольного `sudo`: `su - sshuser -c "sudo -n whoami"` — выводит `root` без запроса пароля.
> - Проверка SSH с `[HQ-CLI]`/`[BR-CLI]`: `ssh sshuser@10.10.100.2` и `ssh sshuser@10.20.20.2` — выводится баннер `Authorized access only`, после 2 неудачных попыток входа соединение разрывается.

---

### Этап 9. Настройка DNS-сервера `dnsmasq` на `HQ-SRV`

`HQ-SRV` выступает основным DNS-сервером для офисов HQ и BR: разрешает имена из Таблицы 3 (`A` и `PTR`) и пересылает внешние запросы на `77.88.8.7` / `77.88.8.3`.

*Документация:* `docs.altlinux.org` (раздел «Настройка кэширующего и локального DNS на базе `dnsmasq`»).

#### Шаг 9.1. Установка пакета `dnsmasq` на `HQ-SRV`

Устанавливаем `dnsmasq` из репозитория на `HQ-SRV`.

```bash
[HQ-SRV]
apt-get update
apt-get install -y dnsmasq
```

#### Шаг 9.2. Конфигурация `dnsmasq` (`listen-address=*`, записи `A`/`PTR` и forwarding)

Сохраняем резервную копию исходного файла и записываем конфигурацию `/etc/dnsmasq.conf`: указываем `listen-address=*` (для приёма запросов со всех интерфейсов; *если версия `dnsmasq --test` выдаст ошибку на символ `*`, закомментируйте строку `listen-address=` — по умолчанию `dnsmasq` слушает все интерфейсы*), задаём `host-record=` для пар `A, PTR` и `address=` для записей `A`.

```bash
[HQ-SRV]
cp /etc/dnsmasq.conf /etc/dnsmasq.conf.bak
cat << 'EOF' > /etc/dnsmasq.conf
# Приём DNS-запросов на всех интерфейсах
listen-address=*

# Не читаем /etc/resolv.conf, используем явные внешние DNS-серверы пересылки
no-resolv
domain-needed
bogus-priv
domain=au-team.irpo

# Внешние DNS-серверы пересылки
server=77.88.8.7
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
EOF
```

#### Шаг 9.3. Запуск `dnsmasq` и переключение локального резолвера `HQ-SRV` на себя

Проверяем синтаксис конфигурации `dnsmasq` и запускаем службу.

```bash
[HQ-SRV]
dnsmasq --test
systemctl enable --now dnsmasq
```

Переводим локальный резолвер `HQ-SRV` в `/etc/net/ifaces/ens3/resolv.conf` на собственный адрес (`127.0.0.1`) и перезапускаем сеть.

```bash
[HQ-SRV]
cat << 'EOF' > /etc/net/ifaces/ens3/resolv.conf
search au-team.irpo
nameserver 127.0.0.1
EOF
systemctl restart network
```

*(Важно: после получения адреса клиентом `HQ-CLI` по DHCP проверьте его фактический IP; если выдан не `10.10.200.2`, обновите строку `host-record=hq-cli.au-team.irpo,<IP>` в `/etc/dnsmasq.conf` и выполните `systemctl restart dnsmasq`.)*

> **Проверка Этапа 9:**
> - На `[HQ-SRV]`: `systemctl status dnsmasq` — статус `active (running)`.
> - На `[HQ-CLI]` и `[BR-CLI]`:
>   - Прямые запросы (`A`): `nslookup hq-srv.au-team.irpo`, `nslookup br-srv.au-team.irpo`, `nslookup docker.au-team.irpo`, `nslookup web.au-team.irpo`.
>   - Обратные запросы (`PTR`): `nslookup 10.10.100.1`, `nslookup 10.10.100.2`, `nslookup 10.10.200.2`.
>   - Внешние запросы: `nslookup altlinux.org` — разрешается через `77.88.8.7`.

---

## 3. Итоговая проверка всей конфигурации

| Узел | Команда / Метод проверки | Ожидаемый результат |
| :--- | :--- | :--- |
| **ISP** | `hostnamectl` и `timedatectl` | `isp.au-team.irpo`, `Europe/Moscow` |
| **ISP** | `ip -c -br a` и `ip r` | `ens3` (DHCP + default route), `ens4` (`172.16.1.1/28`), `ens5` (`172.16.2.1/28`) UP |
| **ISP** | `iptables -t nat -L -v -n` | Правила `MASQUERADE` для `172.16.1.0/28` и `172.16.2.0/28` на `ens3` |
| **HQ-SW** | `ovs-vsctl show` и `ip -c -br a` | Мост `br0`, `ens3` trunk `100,200,999`, `ens4` tag `100`, `ens5` tag `200`, `vlan999` `10.10.30.2/29` UP |
| **HQ-RTR** | `show running-config` | `hostname hq-rtr`, `ip domain-name au-team.irpo`, `ntp timezone utc+3`, `net_admin`, пулы NAT `NAT-VL100/200/999` |
| **HQ-RTR** | `show ip interface brief` | `isp`, `vl100`, `vl200`, `vl999`, `tunnel.0` в состоянии `up` |
| **HQ-RTR** | `show interface tunnel.0` | `up`, `Tunnel mode: GRE`, источник `172.16.1.2`, назначение `172.16.2.2`, IP `10.10.10.1/30` |
| **HQ-RTR** | `show ip ospf neighbor` | Сосед `BR-RTR` (`10.10.10.2`) в состоянии `FULL` только на `tunnel.0` |
| **BR-RTR** | `show ip ospf neighbor` | Сосед `HQ-RTR` (`10.10.10.1`) на `tunnel.0` и сосед `BR-FW` (`10.20.10.2`) на `fw`, оба `FULL` |
| **BR-FW** | Веб-консоль Ideco NGFW | `oif0`, `iif0`, `iif1` активны; NAT отключён; OSPF `Router ID 10.20.10.2` получает маршруты HQ |
| **HQ-SRV** | `id sshuser`, `su - sshuser -c "sudo -n whoami"`, `systemctl status dnsmasq openssh-server` | UID `2026`, `root`, службы активны |
| **BR-SRV** | `id sshuser`, `su - sshuser -c "sudo -n whoami"`, `systemctl status openssh-server` | UID `2026`, `root`, служба активна |
| **HQ-CLI** | `ip -c -br a`, `ping -c 3 br-cli.au-team.irpo`, `ping -c 3 ya.ru` | IP по DHCP (`10.10.200.x/28`), сквозная связь с BR-CLI и Интернетом работает |
| **BR-CLI** | `ping -c 3 hq-cli.au-team.irpo`, `ping -c 3 ya.ru` | Сквозная связь с HQ-CLI через туннель и доступ в Интернет через BR-RTR -> ISP работают |

---

## 4. Возможные ошибки и способы их устранения

1. **GRE-туннель `tunnel.0` не поднимается**
   - *Причина:* перепутаны местами локальный и удалённый IP в `ip tunnel <local> <remote> mode gre` либо отсутствует связность между `172.16.1.2` и `172.16.2.2`.
   - *Устранение:* убедитесь, что на `HQ-RTR` указано `ip tunnel 172.16.1.2 172.16.2.2 mode gre`, на `BR-RTR` — `ip tunnel 172.16.2.2 172.16.1.2 mode gre`, и проверьте `ping 172.16.2.2` с `HQ-RTR`.

2. **OSPF застревает в состоянии `INIT` / `EXSTART` или нет соседства с `BR-FW`**
   - *Причина 1:* несовпадение `router-id` (конфликт одинаковых ID), Key ID (`1`) или пароля MD5 (`P@ssw0rd`).
   - *Причина 2:* в **Ideco NGFW** не добавлено разрешающее правило для IP-протокола `89` (OSPF) и multicast `224.0.0.5`/`224.0.0.6` на интерфейсе `oif0`.
   - *Устранение:* проверьте уникальность `Router ID` (`10.10.10.1`, `10.10.10.2`, `10.20.10.2`), параметры MD5 и правила фильтрации на `BR-FW`.

3. **Нет доступа в Интернет из внутренних сетей за `HQ-RTR` или `BR-RTR`**
   - *Причина:* не созданы пулы `ip nat pool` или они не привязаны к `ip nat source dynamic inside-to-outside pool <NAME> overload interface isp`, либо на `BR-FW` (Ideco NGFW) не отключён маскарадинг.
   - *Устранение:* проверьте наличие пулов `NAT-VL100/200/999` на `HQ-RTR` и `NAT-FW/BR-SRV/BR-CLI` на `BR-RTR`, а в Ideco NGFW отключите SNAT для внутренних сетей филиала.

4. **`HQ-SW` теряет порт управления или не пускает VLAN 100/200 после перезагрузки**
   - *Причина:* порт управления настраивался вручную через `ip addr` вместо `etcnet` (`TYPE=ovsport`), либо не удалён временный интерфейс `ens3.999`.
   - *Устранение:* проверьте каталоги `/etc/net/ifaces/br0` (`TYPE=ovsbr`) и `/etc/net/ifaces/vlan999` (`TYPE=ovsport`, `BRIDGE=br0`, `VID=999`), выполните `systemctl restart network` и `ovs-vsctl show`.

5. **Пользователь `sshuser` не может выполнить `sudo` без пароля**
   - *Причина:* правило записано в `/etc/sudoers.d/` при отключённом `#includedir` в `/etc/sudoers`, либо не выставлена политика `control sudo wheelonly`.
   - *Устранение:* добавьте `sshuser ALL=(ALL) NOPASSWD: ALL` непосредственно в `/etc/sudoers` через `visudo`, проверьте `visudo -c` и выполните `control sudo wheelonly`.

6. **`dnsmasq` не запускается с ошибкой на `listen-address=*`**
   - *Причина:* некоторые версии `dnsmasq` не поддерживают символ `*` в директиве `listen-address`.
   - *Устранение:* проверьте `dnsmasq --test`. Если возвращается ошибка синтаксиса, закомментируйте строку `#listen-address=*` (по умолчанию `dnsmasq` слушает все интерфейсы) и перезапустите службу.
