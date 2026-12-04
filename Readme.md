# Инструкция по настройке сетевой инфраструктуры (Модуль 1, ГИА ДЭ 2026)

Данная инструкция разработана на основании памятки [DemoEx.md](DemoEx.md), схемы сети [map.png](map.png), задания [Задание 1 Модуль 2026.pdf](Задание%201%20Модуль%202026.pdf) и официальной документации **EcoRouterOS** (`docs.ecorouter.ru`), **Альт Линукс / Базальт СПО** (`docs.altlinux.org`, `www.basealt.ru/documentation`), **Ideco NGFW** (`docs.ideco.ru`) и **Open vSwitch**.

Порядок настройки выстроен **строго сверху вниз по топологии**: от пограничного узла провайдера **`ISP`** к устройствам центрального офиса (**крыло HQ**: `HQ-RTR` -> `HQ-SW` -> `HQ-SRV` -> `HQ-CLI`), затем к устройствам филиала (**крыло BR**: `BR-RTR` -> `BR-FW` -> межофисный туннель GRE/OSPF -> `BR-SRV` -> `BR-CLI`). Такая последовательность гарантирует наличие шлюзов, NAT и доступа к репозиториям до настройки нижестоящих узлов.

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
   - *Принятый вариант:* в качестве межсетевого экрана используется **Ideco NGFW** (веб-консоль управления на порту `8443`, интерфейсы `oif0`, `iif0`, `iif1`, настройка OSPF с MD5 и отключение SNAT/маскарадинга выполняются через веб-интерфейс Ideco NGFW).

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

### Этап 1. Узел `ISP` (идентификация, время, интерфейсы, маршрутизация и NAT)

Начинаем с верхнего узла топологии — маршрутизатора `ISP` (Альт Сервер 10.4), обеспечивающего выход в Интернет для обоих офисов. Настраиваем FQDN, часовой пояс, сетевые интерфейсы через `etcnet` (`/etc/net/ifaces/`), пересылку пакетов (`ip_forward`) и динамический NAT (`MASQUERADE`).

*Документация:* `docs.altlinux.org/ru-RU/index.html` и `www.basealt.ru/documentation` (разделы `hostnamectl`, `timedatectl`, «Настройка сети через `etcnet`», «Настройка `iptables`»).

#### Шаг 1.1. Имя узла и часовой пояс на `ISP`

Задаём полное доменное имя `isp.au-team.irpo` для идентификации устройства в сети.

```bash
[ISP]
hostnamectl set-hostname isp.au-team.irpo
```

Устанавливаем часовой пояс Москва (`Europe/Moscow`) для корректного времени системы и журналов.

```bash
[ISP]
timedatectl set-timezone Europe/Moscow
```

#### Шаг 1.2. Настройка сетевых интерфейсов в `etcnet` на `ISP`

Настраиваем интерфейс `ens3` (в сторону магистрального провайдера `Net`) на получение адреса, шлюза и DNS по DHCP.

```bash
[ISP]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=dhcp
DISABLED=no
EOF
```

Настраиваем интерфейс `ens4` (в сторону `HQ-RTR`) на статическую адресацию и назначаем IP `172.16.1.1/28` *(при отсутствии каталога предварительно создайте `/etc/net/ifaces/ens4`)*.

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

Перезапускаем сетевую службу на `ISP` для применения параметров интерфейсов.

```bash
[ISP]
systemctl restart network
```

#### Шаг 1.3. Включение пересылки пакетов и настройка NAT (`MASQUERADE`) на `ISP`

Включаем пересылку IPv4-пакетов в ядре на постоянной основе через `/etc/net/sysctl.conf`.

```bash
[ISP]
sed -i 's/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/' /etc/net/sysctl.conf
```

Дублируем параметр в `/etc/sysctl.d/99-ipforward.conf` (на случай отсутствия строки в исходном файле) и применяем настройки ядра.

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

Сохраняем правила `iptables` в `/etc/sysconfig/iptables` и включаем службу `iptables` для автоматического применения при загрузке.

```bash
[ISP]
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

> **Проверка Этапа 1 на `[ISP]`:**
> - `hostnamectl` — `Static hostname: isp.au-team.irpo`.
> - `timedatectl status` — `Time zone: Europe/Moscow (MSK, +0300)`.
> - `ip -c -br a` — `ens3` в `UP` (адрес по DHCP), `ens4` в `UP` (`172.16.1.1/28`), `ens5` в `UP` (`172.16.2.1/28`).
> - `ip r` и `cat /etc/resolv.conf` — присутствует маршрут по умолчанию через `ens3` и определён `nameserver`.
> - `cat /proc/sys/net/ipv4/ip_forward` — выводит `1`.
> - `iptables -t nat -L -v -n` — правила `MASQUERADE` для `172.16.1.0/28` и `172.16.2.0/28` на `out: ens3`.
> - `ping -c 3 77.88.8.7` — успешная связь с Интернетом.

---

### Этап 2. Крыло HQ — пограничный маршрутизатор `HQ-RTR`

Переходим к центральному офису (**крыло HQ**). Начинаем с пограничного маршрутизатора `HQ-RTR` (ОС EcoRouter): задаём имя, время, администратора `net_admin`, внешний линк к `ISP`, VLAN-интерфейсы (100, 200, 999) с `service-instance`, DHCP-сервер для `HQ-CLI` и динамический NAT с пулами `ip nat pool`. Настройка `HQ-RTR` на этом шаге обеспечит дальнейший выход в Интернет для `HQ-SW`, `HQ-SRV` и `HQ-CLI`.

*Документация:* `docs.ecorouter.ru` (разделы «Базовая конфигурация CLI», «L3-интерфейсы и `service-instance`», «DHCP-сервер», «Динамический NAT и `ip nat pool`»).

#### Шаг 2.1. Идентификация, часовой пояс и учётная запись `net_admin` на `HQ-RTR`

Переходим в режим глобальной конфигурации и задаём имя хоста `hq-rtr` и доменное имя `au-team.irpo`.

```text
[HQ-RTR]
enable
configure terminal
hostname hq-rtr
ip domain-name au-team.irpo
```

Устанавливаем часовой пояс UTC+3 (Москва) в EcoRouterOS.

```text
[HQ-RTR]
ntp timezone utc+3
```

Создаём локального администратора `net_admin` с паролем `P@ssw0rd` и ролью `admin`.

```text
[HQ-RTR]
username net_admin
 password P@ssw0rd
 role admin
 exit
```

#### Шаг 2.2. Настройка внешнего интерфейса `isp` (`ge0`) и маршрута по умолчанию

Создаём логический L3-интерфейс `isp` с адресом `172.16.1.2/28` (в сторону `ISP ens4`) и флагом `ip nat outside`.

```text
[HQ-RTR]
interface isp
 ip address 172.16.1.2/28
 ip nat outside
 exit
```

Привязываем нетегированный физический порт `ge0` к интерфейсу `isp` через `service-instance`.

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

#### Шаг 2.3. Создание VLAN-интерфейсов (100, 200, 999) и привязка к порту `ge1`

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

Настраиваем на физическом порту `ge1` (к `HQ-SW ens3`) три экземпляра `service-instance` с `encapsulation dot1q <VID>` (без `exact`), удалением тега `rewrite pop 1` и привязкой к соответствующим L3-интерфейсам.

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

#### Шаг 2.4. Настройка DHCP-сервера для VLAN 200 (`HQ-CLI`)

Создаём пул IP-адресов `HQ-CLI-POOL` из диапазона `10.10.200.2-10.10.200.14` (адрес маршрутизатора `10.10.200.1` исключён из выдачи).

```text
[HQ-RTR]
ip pool HQ-CLI-POOL 10.10.200.2-10.10.200.14
```

Создаём экземпляр `dhcp-server 1`, привязываем пул `HQ-CLI-POOL`, указываем маску `/28`, шлюз (`10.10.200.1`), DNS (`10.10.100.2`) и доменный суффикс `au-team.irpo`.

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

#### Шаг 2.5. Настройка пулов NAT и динамической трансляции (PAT) на `HQ-RTR`

Создаём пулы `ip nat pool` для всех внутренних подсетей офиса HQ (VLAN 100, VLAN 200, VLAN 999).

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

> **Проверка Этапа 2 на `[HQ-RTR]`:**
> - `show running-config` — заданы `hostname hq-rtr`, `ip domain-name au-team.irpo`, `net_admin`, пулы `NAT-VL100/200/999`.
> - `show ntp timezone` — выводит `utc+3`.
> - `show ip interface brief` — `isp`, `vl100`, `vl200`, `vl999` в состоянии `up` с корректными IP.
> - `show dhcp-server` — сервер `1` активен на `vl200`.
> - `ping 172.16.1.1` и `ping 77.88.8.7` — успешная связность с `ISP` и Интернетом.

---

### Этап 3. Крыло HQ — коммутатор доступа `HQ-SW`

Спускаемся по топологии крыла HQ к коммутатору `HQ-SW`. Поскольку по умолчанию пакет `openvswitch` на Альт Сервер не установлен, сначала поднимаем временный VLAN-интерфейс через `ip link` для доступа к репозиторию через `HQ-RTR -> ISP`, устанавливаем `openvswitch`, удаляем временный интерфейс и настраиваем мост и порт управления `vlan999` постоянно через `etcnet`.

*Документация:* `docs.altlinux.org` (раздел «Open vSwitch и `etcnet`: `TYPE=ovsbr`, `TYPE=ovsport`»).

#### Шаг 3.1. Временный VLAN-интерфейс через `ip link` и установка Open vSwitch

Поднимаем физический интерфейс `ens3` (подключённый к `HQ-RTR ge1`) и создаём поверх него временный VLAN-интерфейс `ens3.999` с тегом `999`.

```bash
[HQ-SW]
ip link set ens3 up
ip link add link ens3 name ens3.999 type vlan id 999
ip link set ens3.999 up
```

Назначаем временный IP-адрес `10.10.30.2/29`, шлюз `10.10.30.1` (`HQ-RTR vl999`) и временный DNS `77.88.8.7` для выхода в Интернет.

```bash
[HQ-SW]
ip addr add 10.10.30.2/29 dev ens3.999
ip route add default via 10.10.30.1
echo "nameserver 77.88.8.7" > /etc/resolv.conf
```

Обновляем индекс пакетов и устанавливаем `openvswitch`.

```bash
[HQ-SW]
apt-get update
apt-get install -y openvswitch
```

Удаляем временный интерфейс `ens3.999` перед передачей `ens3` в мост Open vSwitch и включаем службу `openvswitch`.

```bash
[HQ-SW]
ip link del ens3.999
systemctl enable --now openvswitch
```

#### Шаг 3.2. Настройка OVS-моста, портов и порта управления (`etcnet`)

Настраиваем физические интерфейсы `ens3`, `ens4` и `ens5` в `/etc/net/ifaces/` без IP-адресов *(при отсутствии каталогов `ens4`/`ens5` предварительно создайте их)*.

```bash
[HQ-SW]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
ONBOOT=yes
EOF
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

Создаём порт управления `vlan999` в VLAN 999 через `etcnet` (`TYPE=ovsport`), привязываем к мосту `br0` и назначаем IP `10.10.30.2/29` со шлюзом `10.10.30.1`.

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

Перезапускаем сетевую службу `network` для создания моста `br0` и поднятия порта управления `vlan999`.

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
> - `ovs-vsctl show` — мост `br0` содержит порты `ens3` (`trunks: [100, 200, 999]`), `ens4` (`tag: 100`), `ens5` (`tag: 200`) и `vlan999` (`tag: 999`, `type: internal`).
> - `ip -c -br a` — интерфейс `vlan999` в состоянии `UP` с адресом `10.10.30.2/29`.

---

### Этап 4. Крыло HQ — конечные устройства (`HQ-SRV` и `HQ-CLI`)

Завершаем настройку крыла HQ на сервере `HQ-SRV` (сеть, `sshuser` + `sudo`, hardening SSH, основной DNS-сервер `dnsmasq`) и клиентской рабочей станции `HQ-CLI` (имя, время, получение адреса и DNS по DHCP).

*Документация:* `docs.altlinux.org` (`etcnet`, `control sudo`, `visudo`, `/etc/openssh/sshd_config`, `dnsmasq`, NetworkManager GUI).

#### Шаг 4.1. Идентификация, часовой пояс и сеть на `HQ-SRV`

Задаём FQDN `hq-srv.au-team.irpo` и часовой пояс `Europe/Moscow` на `HQ-SRV`.

```bash
[HQ-SRV]
hostnamectl set-hostname hq-srv.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

Настраиваем статический интерфейс `ens3` на `HQ-SRV` (`10.10.100.2/27`, шлюз `10.10.100.1`), временно указываем внешний DNS `77.88.8.7` для установки `dnsmasq` и перезапускаем сеть.

```bash
[HQ-SRV]
cat << 'EOF' > /etc/net/ifaces/ens3/options
TYPE=eth
BOOTPROTO=static
DISABLED=no
EOF
echo "10.10.100.2/27" > /etc/net/ifaces/ens3/ipv4address
echo "default via 10.10.100.1" > /etc/net/ifaces/ens3/ipv4route
echo "nameserver 77.88.8.7" > /etc/net/ifaces/ens3/resolv.conf
systemctl restart network
```

#### Шаг 4.2. Учётная запись `sshuser` (UID `2026`) и настройка `/etc/sudoers` на `HQ-SRV`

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

Добавляем правило беспарольного `sudo` для `sshuser` непосредственно в `/etc/sudoers` через `visudo` и проверяем синтаксис.

```bash
[HQ-SRV]
EDITOR="tee -a" visudo <<< "sshuser ALL=(ALL) NOPASSWD: ALL"
visudo -c
```

#### Шаг 4.3. Hardening SSH на `HQ-SRV`

Создаём файл баннера `Authorized access only` в `/etc/openssh/banner`.

```bash
[HQ-SRV]
echo "Authorized access only" > /etc/openssh/banner
```

В файле `/etc/openssh/sshd_config` ограничиваем попытки входа (`MaxAuthTries 2`) и указываем путь к баннеру (`Banner /etc/openssh/banner`).

```bash
[HQ-SRV]
sed -i 's/^#*MaxAuthTries.*/MaxAuthTries 2/' /etc/openssh/sshd_config
sed -i 's|^#*Banner.*|Banner /etc/openssh/banner|' /etc/openssh/sshd_config
grep -q '^MaxAuthTries 2' /etc/openssh/sshd_config || echo "MaxAuthTries 2" >> /etc/openssh/sshd_config
grep -q '^Banner /etc/openssh/banner' /etc/openssh/sshd_config || echo "Banner /etc/openssh/banner" >> /etc/openssh/sshd_config
```

Проверяем конфигурацию OpenSSH и перезапускаем службу `openssh-server` *(на некоторых сборках юнит называется `sshd`)*.

```bash
[HQ-SRV]
sshd -t
systemctl enable --now openssh-server
systemctl restart openssh-server
```

#### Шаг 4.4. Установка и настройка DNS-сервера `dnsmasq` на `HQ-SRV`

Устанавливаем пакет `dnsmasq` на `HQ-SRV`.

```bash
[HQ-SRV]
apt-get update
apt-get install -y dnsmasq
```

Сохраняем резервную копию исходного файла и создаём `/etc/dnsmasq.conf`: указываем `listen-address=*` (для прослушивания всех интерфейсов; *если версия `dnsmasq --test` выдаст ошибку на `*`, закомментируйте строку `listen-address=`*), пересылку на `77.88.8.7` / `77.88.8.3`, `host-record=` для пар `A, PTR` и `address=` для записей `A` по Таблице 3.

```bash
[HQ-SRV]
cp /etc/dnsmasq.conf /etc/dnsmasq.conf.bak
cat << 'EOF' > /etc/dnsmasq.conf
listen-address=*
no-resolv
domain-needed
bogus-priv
domain=au-team.irpo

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

Проверяем конфигурацию и включаем службу `dnsmasq`.

```bash
[HQ-SRV]
dnsmasq --test
systemctl enable --now dnsmasq
```

Переводим локальный резолвер `HQ-SRV` на собственный DNS (`127.0.0.1`) и перезапускаем сеть.

```bash
[HQ-SRV]
cat << 'EOF' > /etc/net/ifaces/ens3/resolv.conf
search au-team.irpo
nameserver 127.0.0.1
EOF
systemctl restart network
```

#### Шаг 4.5. Настройка конечного клиента `HQ-CLI`

Задаём FQDN `hq-cli.au-team.irpo` и часовой пояс `Europe/Moscow` на рабочей станции `HQ-CLI`.

```bash
[HQ-CLI]
hostnamectl set-hostname hq-cli.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

Настраиваем получение IP-адреса, шлюза и DNS по DHCP на `HQ-CLI` через **графический интерфейс NetworkManager** (Альт Рабочая станция 10.4):
1. Нажмите правой кнопкой мыши по значку сети в области уведомлений -> **Изменить соединения** (или откройте **Центр управления системой -> Настройки сети**).
2. Выберите проводное соединение (`ens3` / `Wired connection 1`) и нажмите **Изменить**.
3. На вкладке **Параметры IPv4** установите способ **Автоматически (DHCP)** и нажмите **Сохранить**.
4. Выключите и снова включите тумблер подключения, чтобы получить аренду от `HQ-RTR`.

*(Альтернативно через терминал: `nmcli connection modify "Wired connection 1" ipv4.method auto` и `nmcli connection up "Wired connection 1"`.)*

*(Примечание: проверьте фактически выданный адрес на `HQ-CLI`; если он отличается от `10.10.200.2`, обновите строку `host-record=hq-cli.au-team.irpo,<IP>` в `/etc/dnsmasq.conf` на `HQ-SRV` и перезапустите `dnsmasq`.)*

> **Проверка Этапа 4 (готовность всего крыла HQ):**
> - `[HQ-SRV]`: `id sshuser` (`uid=2026`), `su - sshuser -c "sudo -n whoami"` (`root`), `systemctl status dnsmasq openssh-server` (`active`).
> - `[HQ-CLI]`: `ip -c -br a` (адрес из пула `10.10.200.2`–`10.10.200.14/28`), `cat /etc/resolv.conf` (`nameserver 10.10.100.2`, `search au-team.irpo`).
> - С `[HQ-CLI]`: `nslookup hq-srv.au-team.irpo`, `nslookup 10.10.100.1`, `nslookup altlinux.org`, `ping -c 3 77.88.8.7` — все проверки успешны.
> - С `[HQ-CLI]`: `ssh sshuser@10.10.100.2` — отображается баннер `Authorized access only`, при 2 неверных паролях сеанс прерывается.

---

### Этап 5. Крыло BR — пограничный маршрутизатор `BR-RTR`

Переходим к настройке филиала (**крыло BR**) сверху вниз, начиная с пограничного маршрутизатора `BR-RTR` (ОС EcoRouter): задаём имя, время, администратора `net_admin`, интерфейсы `isp` (`ge0`) и `fw` (`ge1`), маршрут по умолчанию и динамический NAT с пулами `ip nat pool`.

*Документация:* `docs.ecorouter.ru` (разделы «Базовая конфигурация», «Интерфейсы», «Динамический NAT и `ip nat pool`»).

#### Шаг 5.1. Идентификация, часовой пояс и учётная запись `net_admin` на `BR-RTR`

Переходим в режим глобальной конфигурации и задаём имя хоста `br-rtr` и домен `au-team.irpo`.

```text
[BR-RTR]
enable
configure terminal
hostname br-rtr
ip domain-name au-team.irpo
```

Устанавливаем часовой пояс UTC+3 (Москва).

```text
[BR-RTR]
ntp timezone utc+3
```

Создаём пользователя `net_admin` с паролем `P@ssw0rd` и ролью `admin`.

```text
[BR-RTR]
username net_admin
 password P@ssw0rd
 role admin
 exit
```

#### Шаг 5.2. Настройка интерфейсов `isp` (`ge0`), `fw` (`ge1`) и маршрута по умолчанию

Создаём L3-интерфейс `isp` (`172.16.2.2/28`, `ip nat outside`) и привязываем к физическому порту `ge0` (в сторону `ISP ens5`).

```text
[BR-RTR]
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

Создаём L3-интерфейс `fw` (`10.20.10.1/30`, `ip nat inside`) и привязываем к физическому порту `ge1` (в сторону `BR-FW oif0`).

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

#### Шаг 5.3. Настройка пулов NAT и динамической трансляции (PAT) на `BR-RTR`

Создаём пулы `ip nat pool` для транзитной сети `FW-NET` и локальных сегментов `BR-SRV` и `BR-CLI`.

```text
[BR-RTR]
ip nat pool NAT-FW 10.20.10.1-10.20.10.2
ip nat pool NAT-BR-SRV 10.20.20.1-10.20.20.14
ip nat pool NAT-BR-CLI 10.20.30.1-10.20.30.6
```

Настраиваем правила динамического NAT с перегрузкой (`overload`) через интерфейс `isp` и сохраняем конфигурацию.

```text
[BR-RTR]
ip nat source dynamic inside-to-outside pool NAT-FW overload interface isp
ip nat source dynamic inside-to-outside pool NAT-BR-SRV overload interface isp
ip nat source dynamic inside-to-outside pool NAT-BR-CLI overload interface isp
write memory
```

> **Проверка Этапа 5 на `[BR-RTR]`:**
> - `show running-config` — `hostname br-rtr`, `ip domain-name au-team.irpo`, `net_admin`, пулы `NAT-FW`, `NAT-BR-SRV`, `NAT-BR-CLI`.
> - `show ntp timezone` — выводит `utc+3`.
> - `show ip interface brief` — `isp` (`172.16.2.2/28`) и `fw` (`10.20.10.1/30`) в состоянии `up`.
> - `ping 172.16.2.1` и `ping 77.88.8.7` — успешная связь с `ISP` и Интернетом.

---

### Этап 6. Крыло BR — межсетевой экран `BR-FW` (Ideco NGFW)

Спускаемся к межсетевому экрану `BR-FW` (**Ideco NGFW**). Первичная инициализация интерфейса выполняется в локальной консоли, затем настройка имени, времени, интерфейсов, отключение SNAT и правила фильтрации выполняются в веб-консоли (`https://<IP>:8443`).

*Документация:* `docs.ideco.ru` (разделы «Первоначальная настройка», «Сетевые интерфейсы», «Межсетевой экран / SNAT»).

#### Шаг 6.1. Первичная инициализация и подключение к веб-консоли `BR-FW`

1. В локальной текстовой консоли **Ideco NGFW** задайте для внутреннего интерфейса (например, `iif1`) статический IP **`10.20.30.1/29`** (или `iif0`: `10.20.20.1/28`), чтобы открыть веб-консоль управления с узла локальной сети.
2. На клиентской машине `BR-CLI` временно (или сразу в рамках целевого плана) назначьте адрес `10.20.30.2/29` и откройте в браузере **`https://10.20.30.1:8443`**, подтвердите сертификат и войдите под учётной записью администратора.

#### Шаг 6.2. Имя, часовой пояс и сетевые интерфейсы в веб-консоли Ideco NGFW

1. В разделе **Настройки -> Имя сервера / Домен** укажите FQDN **`br-fw.au-team.irpo`**.
2. В разделе **Настройки -> Дата и время** выберите часовой пояс **`Europe/Moscow` (UTC+3)**.
3. В разделе **Сеть -> Сетевые интерфейсы** настройте три интерфейса:
   - **`oif0`** (тип: **Внешний**): IPv4 **`10.20.10.2/30`**, шлюз по умолчанию **`10.20.10.1`** (`BR-RTR`).
   - **`iif0`** (тип: **Локальный**): IPv4 **`10.20.20.1/28`** (сегмент `BR-SRV`).
   - **`iif1`** (тип: **Локальный**): IPv4 **`10.20.30.1/29`** (сегмент `BR-CLI`).

#### Шаг 6.3. Отключение SNAT и правила межсетевого экрана на `BR-FW`

1. **Отключение маскарадинга (SNAT):** в разделе **Межсетевой экран -> Правила трафика / SNAT** отключите или удалите правила SNAT для подсетей `10.20.20.0/28` и `10.20.30.0/29` на интерфейс `oif0`, чтобы трафик в HQ и Интернет уходил с исходными адресами (NAT в Интернет выполняется на `BR-RTR`).
2. **Правила фильтрации трафика («Межсетевой экран» -> «Фильтрация трафика»):**
   - Создайте разрешающее правило (**Разрешить**) для транзитного трафика между `10.20.20.0/28`, `10.20.30.0/29`, сетями HQ (`10.10.0.0/16`) и внешним направлением (`oif0`).
   - Создайте разрешающее правило (**Разрешить**) для протокола **OSPF (IP-протокол `89`)** на интерфейсе `oif0` между `10.20.10.2`, `10.20.10.1` и multicast-адресами `224.0.0.5`, `224.0.0.6`.

> **Проверка Этапа 6 на `[BR-FW]` и `[BR-RTR]`:**
> - В веб-консоли Ideco NGFW (`Диагностика -> Ping`): `ping 10.20.10.1` и `ping 77.88.8.7` успешны.
> - На `[BR-RTR]`: `ping 10.20.10.2` успешен.

---

### Этап 7. Межофисный GRE-туннель и динамическая маршрутизация OSPF (`HQ-RTR`, `BR-RTR`, `BR-FW`)

Когда оба крыла (`HQ` и `BR`) доведены до уровня маршрутизаторов и МСЭ, объединяем офисы через защищённый OSPF поверх GRE-туннеля `tunnel.0` (`10.10.10.0/30`), чтобы конечные устройства крыла BR на следующем этапе сразу имели доступ к DNS-серверу `HQ-SRV` (`10.10.100.2`) и сетям HQ.

*Документация:* `docs.ecorouter.ru` (GRE и OSPF), `docs.ideco.ru` («Сервисы -> Маршрутизация -> OSPF»).

#### Шаг 7.1. Настройка GRE-туннеля и OSPF с MD5 на `HQ-RTR`

Создаём интерфейс `tunnel.0` на `HQ-RTR`: задаём IP `10.10.10.1/30`, в `ip tunnel` указываем **локальный IP** (`172.16.1.2`), затем **удалённый IP** (`172.16.2.2`) и включаем MD5-аутентификацию OSPF.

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

Настраиваем OSPF на `HQ-RTR`: задаём `ospf router-id 10.10.10.1`, переводим все интерфейсы в пассивный режим, разрешаем обмен только через `tunnel.0` и анонсируем сети HQ и туннеля в `area 0` (WAN-сеть `172.16.1.0/28` НЕ анонсируется).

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

#### Шаг 7.2. Настройка GRE-туннеля и OSPF с MD5 на `BR-RTR`

Создаём интерфейс `tunnel.0` на `BR-RTR`: задаём IP `10.10.10.2/30`, в `ip tunnel` указываем **локальный IP** (`172.16.2.2`), затем **удалённый IP** (`172.16.1.2`) и включаем MD5-аутентификацию OSPF.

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

Включаем MD5-аутентификацию OSPF на внутреннем интерфейсе `fw` (`ge1` в сторону `BR-FW`).

```text
[BR-RTR]
interface fw
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 P@ssw0rd
 exit
```

Настраиваем OSPF на `BR-RTR`: задаём `ospf router-id 10.10.10.2`, включаем `passive-interface default`, разрешаем обмен только на `tunnel.0` и `fw`, анонсируем `10.10.10.0/30` и `10.20.10.0/30` в `area 0`.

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

#### Шаг 7.3. Настройка OSPF с MD5 на `BR-FW` через веб-консоль Ideco NGFW

В веб-консоли **Ideco NGFW** (`https://10.20.30.1:8443`):
1. Перейдите в раздел **Сервисы -> Маршрутизация -> OSPF**.
2. Включите OSPF и задайте **`Router ID`**: **`10.20.10.2`**.
3. Добавьте интерфейс **`oif0`** (`10.20.10.2/30`):
   - **Зона (Area):** `0` (`0.0.0.0`).
   - **Аутентификация:** **MD5**, **ID ключа:** `1`, **пароль:** `P@ssw0rd`.
   - **Пассивный интерфейс:** отключён.
4. Добавьте локальные интерфейсы/сети **`iif0`** (`10.20.20.0/28`) и **`iif1`** (`10.20.30.0/29`) в **Зону `0` (`0.0.0.0`)** с включённым флагом **Пассивный интерфейс**.
5. Сохраните и примените конфигурацию.

> **Проверка Этапа 7:**
> - `[HQ-RTR]`: `show interface tunnel.0` (`up`, `GRE`, `10.10.10.1/30`), `show ip ospf neighbor` (сосед `10.10.10.2` в состоянии **`FULL`**), `show ip route ospf` (маршруты `10.20.10.0/30`, `10.20.20.0/28`, `10.20.30.0/29` через `tunnel.0`).
> - `[BR-RTR]`: `show ip ospf neighbor` — оба соседа (`10.10.10.1` на `tunnel.0` и `10.20.10.2` на `fw`) в состоянии **`FULL`**.
> - `[BR-FW]`: в таблице маршрутов OSPF веб-консоли появились подсети `10.10.100.0/27`, `10.10.200.0/28`, `10.10.30.0/29`.

---

### Этап 8. Крыло BR — конечные устройства (`BR-SRV` и `BR-CLI`)

Завершаем построение инфраструктуры настройкой конечных узлов филиала BR: сервера `BR-SRV` (`etcnet`, `sshuser` + `sudo`, hardening SSH) и рабочей станции `BR-CLI` (имя, время, статическая адресация через GUI NetworkManager).

*Документация:* `docs.altlinux.org` (`etcnet`, `control sudo`, `visudo`, `/etc/openssh/sshd_config`, NetworkManager GUI).

#### Шаг 8.1. Идентификация, часовой пояс и сеть на `BR-SRV`

Задаём FQDN `br-srv.au-team.irpo` и часовой пояс `Europe/Moscow` на сервере `BR-SRV`.

```bash
[BR-SRV]
hostnamectl set-hostname br-srv.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

Настраиваем статический интерфейс `ens3` (`10.20.20.2/28`, шлюз `10.20.20.1`, DNS `10.10.100.2` — `HQ-SRV`, домен поиска `au-team.irpo`) и перезапускаем сеть.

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

#### Шаг 8.2. Учётная запись `sshuser` (UID `2026`) и настройка `/etc/sudoers` на `BR-SRV`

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

Добавляем правило беспарольного `sudo` для `sshuser` непосредственно в `/etc/sudoers` через `visudo` и проверяем синтаксис.

```bash
[BR-SRV]
EDITOR="tee -a" visudo <<< "sshuser ALL=(ALL) NOPASSWD: ALL"
visudo -c
```

#### Шаг 8.3. Hardening SSH на `BR-SRV`

Создаём файл баннера `Authorized access only` на `BR-SRV`.

```bash
[BR-SRV]
echo "Authorized access only" > /etc/openssh/banner
```

В файле `/etc/openssh/sshd_config` ограничиваем попытки входа (`MaxAuthTries 2`) и задаём путь к баннеру (`Banner /etc/openssh/banner`).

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

#### Шаг 8.4. Настройка конечного клиента `BR-CLI`

Задаём FQDN `br-cli.au-team.irpo` и часовой пояс `Europe/Moscow` на рабочей станции `BR-CLI`.

```bash
[BR-CLI]
hostnamectl set-hostname br-cli.au-team.irpo
timedatectl set-timezone Europe/Moscow
```

Настраиваем статическую адресацию на `BR-CLI` через **графический интерфейс NetworkManager** (Альт Рабочая станция 10.4):
1. Откройте настройки сети (**Изменить соединения** для `ens3` / `Wired connection 1`).
2. На вкладке **Параметры IPv4** выберите способ **Вручную**.
3. В разделе **Адреса** добавьте:
   - **Адрес:** `10.20.30.2`
   - **Маска сети:** `255.255.255.248` (или префикс `29`)
   - **Шлюз:** `10.20.30.1`
4. В поле **Серверы DNS** укажите **`10.10.100.2`** (`HQ-SRV`).
5. В поле **Домены поиска** укажите **`au-team.irpo`**.
6. Сохраните параметры и переподключите соединение.

*(Альтернативно через терминал: `nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 10.20.30.2/29 ipv4.gateway 10.20.30.1 ipv4.dns 10.10.100.2 ipv4.dns-search au-team.irpo` и `nmcli connection up "Wired connection 1"`.)*

> **Проверка Этапа 8 (готовность крыла BR и сквозная связность):**
> - `[BR-SRV]`: `id sshuser` (`uid=2026`), `su - sshuser -c "sudo -n whoami"` (`root`), `systemctl status openssh-server` (`active`).
> - `[BR-CLI]`: `nslookup hq-srv.au-team.irpo`, `nslookup br-srv.au-team.irpo`, `nslookup 10.10.100.1`, `nslookup altlinux.org` — корректное разрешение имён через `HQ-SRV`.
> - `[BR-CLI]`: `ping -c 3 hq-cli.au-team.irpo` и `ping -c 3 77.88.8.7` — успешный сквозной обмен с крылом HQ через туннель и выход в Интернет через `BR-RTR -> ISP`.
> - `[BR-CLI]`: `ssh sshuser@10.20.20.2` и `ssh sshuser@10.10.100.2` — отображается баннер `Authorized access only`, после 2 неудачных попыток входа соединение закрывается.

---

## 3. Итоговая проверка всей конфигурации

| Узел | Команда / Метод проверки | Ожидаемый результат |
| :--- | :--- | :--- |
| **ISP** | `hostnamectl` и `timedatectl` | `isp.au-team.irpo`, `Europe/Moscow` |
| **ISP** | `ip -c -br a` и `ip r` | `ens3` (DHCP + default route), `ens4` (`172.16.1.1/28`), `ens5` (`172.16.2.1/28`) UP |
| **ISP** | `iptables -t nat -L -v -n` | Правила `MASQUERADE` для `172.16.1.0/28` и `172.16.2.0/28` на `ens3` |
| **HQ-RTR** | `show running-config` | `hostname hq-rtr`, `ip domain-name au-team.irpo`, `ntp timezone utc+3`, `net_admin`, пулы NAT `NAT-VL100/200/999` |
| **HQ-RTR** | `show ip interface brief` | `isp`, `vl100`, `vl200`, `vl999`, `tunnel.0` в состоянии `up` |
| **HQ-RTR** | `show interface tunnel.0` | `up`, `Tunnel mode: GRE`, источник `172.16.1.2`, назначение `172.16.2.2`, IP `10.10.10.1/30` |
| **HQ-RTR** | `show ip ospf neighbor` | Сосед `BR-RTR` (`10.10.10.2`) в состоянии `FULL` только на `tunnel.0` |
| **HQ-SW** | `ovs-vsctl show` и `ip -c -br a` | Мост `br0`, `ens3` trunk `100,200,999`, `ens4` tag `100`, `ens5` tag `200`, `vlan999` `10.10.30.2/29` UP |
| **HQ-SRV** | `id sshuser`, `su - sshuser -c "sudo -n whoami"`, `systemctl status dnsmasq openssh-server` | UID `2026`, `root`, службы активны |
| **HQ-CLI** | `ip -c -br a`, `ping -c 3 br-cli.au-team.irpo`, `ping -c 3 ya.ru` | IP по DHCP (`10.10.200.x/28`), сквозная связь с BR-CLI и Интернетом работает |
| **BR-RTR** | `show ip ospf neighbor` | Сосед `HQ-RTR` (`10.10.10.1`) на `tunnel.0` и сосед `BR-FW` (`10.20.10.2`) на `fw`, оба `FULL` |
| **BR-FW** | Веб-консоль Ideco NGFW | `oif0`, `iif0`, `iif1` активны; SNAT отключён; OSPF `Router ID 10.20.10.2` получает маршруты HQ |
| **BR-SRV** | `id sshuser`, `su - sshuser -c "sudo -n whoami"`, `systemctl status openssh-server` | UID `2026`, `root`, служба активна |
| **BR-CLI** | `ping -c 3 hq-cli.au-team.irpo`, `ping -c 3 ya.ru` | Сквозная связь с HQ-CLI через туннель и доступ в Интернет через `BR-RTR -> ISP` работают |

---

## 4. Возможные ошибки и способы их устранения

1. **На `HQ-SW` не устанавливается `openvswitch` на Шаге 3.1**
   - *Причина:* ещё не настроен `ISP` или `HQ-RTR` (`vl999` и NAT), либо не удалён конфликтный маршрут/ошибочный VLAN-тег на `ens3.999`.
   - *Устранение:* убедитесь, что Этап 1 (`ISP`) и Этап 2 (`HQ-RTR`) полностью завершены, и проверьте `ping 10.10.30.1` и `ping 77.88.8.7` с `HQ-SW` до запуска `apt-get`.

2. **GRE-туннель `tunnel.0` не поднимается**
   - *Причина:* перепутаны местами локальный и удалённый IP в `ip tunnel <local> <remote> mode gre` либо отсутствует связность между `172.16.1.2` и `172.16.2.2`.
   - *Устранение:* убедитесь, что на `HQ-RTR` указано `ip tunnel 172.16.1.2 172.16.2.2 mode gre`, на `BR-RTR` — `ip tunnel 172.16.2.2 172.16.1.2 mode gre`, и проверьте `ping 172.16.2.2` с `HQ-RTR`.

3. **OSPF застревает в состоянии `INIT` / `EXSTART` или нет соседства с `BR-FW`**
   - *Причина 1:* несовпадение `router-id` (конфликт одинаковых ID), Key ID (`1`) или пароля MD5 (`P@ssw0rd`).
   - *Причина 2:* в **Ideco NGFW** не добавлено разрешающее правило для IP-протокола `89` (OSPF) и multicast `224.0.0.5`/`224.0.0.6` на интерфейсе `oif0`.
   - *Устранение:* проверьте уникальность `Router ID` (`10.10.10.1`, `10.10.10.2`, `10.20.10.2`), параметры MD5 и правила фильтрации на `BR-FW`.

4. **Нет доступа в Интернет из внутренних сетей за `HQ-RTR` или `BR-RTR`**
   - *Причина:* не созданы пулы `ip nat pool` или они не привязаны к `ip nat source dynamic inside-to-outside pool <NAME> overload interface isp`, либо на `BR-FW` (Ideco NGFW) не отключён SNAT.
   - *Устранение:* проверьте наличие пулов `NAT-VL100/200/999` на `HQ-RTR` и `NAT-FW/BR-SRV/BR-CLI` на `BR-RTR`, а в Ideco NGFW отключите SNAT для внутренних сетей филиала.

5. **Пользователь `sshuser` не может выполнить `sudo` без пароля**
   - *Причина:* правило записано в `/etc/sudoers.d/` при отключённом `#includedir` в `/etc/sudoers`, либо не выставлена политика `control sudo wheelonly`.
   - *Устранение:* добавьте `sshuser ALL=(ALL) NOPASSWD: ALL` непосредственно в `/etc/sudoers` через `visudo`, проверьте `visudo -c` и выполните `control sudo wheelonly`.

6. **`dnsmasq` не запускается с ошибкой на `listen-address=*`**
   - *Причина:* некоторые версии `dnsmasq` не поддерживают символ `*` в директиве `listen-address`.
   - *Устранение:* проверьте `dnsmasq --test`. Если возвращается ошибка синтаксиса, закомментируйте строку `#listen-address=*` (по умолчанию `dnsmasq` слушает все интерфейсы) и перезапустите службу.
