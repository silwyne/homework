این نسخه، پیکربندی نهایی و یکپارچه‌ی هر پنج روتر تا پایان راه‌اندازی اولیه BGP است؛ یعنی قبل از شروع حمله‌ی Route Hijacking.

در این نسخه:

- تمام ارتباطات بین روترها با BGP برقرار می‌شوند.
- هیچ Static Routeای نداریم.
- هر Prefix فقط از یک روتر Origin می‌شود.
- مسیر برگشت از R5 به R1 نیز از طریق BGP برقرار است.
- هنوز هیچ Prefix جعلی روی R3 اعلام نمی‌شود.

## **۱. جدول نهایی توپولوژی**

| روتر | AS  | اینترفیس  | IP Address         |
| ---- | --- | --------- | ------------------ |
| R1   | 100 | G0/0      | `10.0.0.1/30`      |
| R1   | 100 | Loopback0 | `130.130.130.1/24` |
| R2   | 200 | G0/0      | `10.0.0.2/30`      |
| R2   | 200 | G0/1      | `10.0.0.5/30`      |
| R3   | 300 | G0/0      | `10.0.0.9/30`      |
| R4   | 400 | G0/0      | `10.0.0.6/30`      |
| R4   | 400 | G0/1      | `10.0.0.10/30`     |
| R4   | 400 | G0/2      | `10.0.0.13/30`     |
| R5   | 500 | G0/0      | `10.0.0.14/30`     |

## **۲. تنظیمات R1 — AS100**

```
enable
configure terminal

hostname R1

interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit

interface Loopback0
 ip address 130.130.130.1 255.255.255.0
 exit

router bgp 100
 neighbor 10.0.0.2 remote-as 200
 network 130.130.130.0 mask 255.255.255.0
 exit

end
copy running-config startup-config
```

## **۳. تنظیمات R2 — AS200**

```
enable
configure terminal

hostname R2

interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/1
 ip address 10.0.0.5 255.255.255.252
 no shutdown
 exit

router bgp 200
 neighbor 10.0.0.1 remote-as 100
 neighbor 10.0.0.6 remote-as 400
 network 10.0.0.0 mask 255.255.255.252
 exit

end
copy running-config startup-config
```

## **۴. تنظیمات R3 — AS300**

```
enable
configure terminal

hostname R3

interface GigabitEthernet0/0
 ip address 10.0.0.9 255.255.255.252
 no shutdown
 exit

router bgp 300
 neighbor 10.0.0.10 remote-as 400
 network 10.0.0.8 mask 255.255.255.252
 exit

end
copy running-config startup-config
```



توجه

&#x20;R3 در این مرحله فقط شبکه‌ی لینک خودش را اعلام می‌کند. هنوز مسیر جعلی اعلام نمی‌کند.



## **۵. تنظیمات R4 — AS400**

```
enable
configure terminal

hostname R4

interface GigabitEthernet0/0
 ip address 10.0.0.6 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/1
 ip address 10.0.0.10 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/2
 ip address 10.0.0.13 255.255.255.252
 no shutdown
 exit

router bgp 400
 neighbor 10.0.0.5 remote-as 200
 neighbor 10.0.0.9 remote-as 300
 neighbor 10.0.0.14 remote-as 500
 network 10.0.0.4 mask 255.255.255.252
 network 10.0.0.12 mask 255.255.255.252
 exit

end
copy running-config startup-config
```

**نکته مهم:** دو دستور `network` در R4 اهمیت زیادی دارند:

- `10.0.0.4/30`: شبکه ارتباطی R2 و R4
- `10.0.0.12/30`: شبکه ارتباطی R4 و R5

اعلام Prefix دوم از طرف R4 همان چیزی بود که مشکل مسیر برگشت را حل کرد.

## **۶. تنظیمات R5 — AS500**

```
enable
configure terminal

hostname R5

interface GigabitEthernet0/0
 ip address 10.0.0.14 255.255.255.252
 no shutdown
 exit

router bgp 500
 neighbor 10.0.0.13 remote-as 400
 exit

end
copy running-config startup-config
```

دقت کن که R5 دستور `network 10.0.0.12` ندارد؛ این Prefix را R4 اعلام می‌کند.

## **۷. جدول Prefixهای اعلام‌شده در BGP**

این جدول خلاصه‌ی مهم‌ترین بخش پیکربندی است:

| Prefix             | Origin Router | Origin AS |
| ------------------ | ------------- | --------- |
| `130.130.130.0/24` | R1            | 100       |
| `10.0.0.0/30`      | R2            | 200       |
| `10.0.0.4/30`      | R4            | 400       |
| `10.0.0.8/30`      | R3            | 300       |
| `10.0.0.12/30`     | R4            | 400       |

## **۸. دستورات بررسی نهایی**

روی هر پنج روتر:

```
show ip interface brief
show ip bgp summary
show ip bgp
show ip route
```

وضعیت اینترفیس‌های متصل باید `up/up` باشد و تمام همسایه‌های BGP باید Established باشند.

روی R5:

```
ping 130.130.130.1
```

روی R1:

```
show ip route
```

باید مسیر زیر را ببینی:

```
B 10.0.0.12/30 [20/0] via 10.0.0.2
```

همچنین روی R5 باید Prefix اصلی را مشاهده کنی:

```
B 130.130.130.0/24 [20/0] via 10.0.0.13
```
