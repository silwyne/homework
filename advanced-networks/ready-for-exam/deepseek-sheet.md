سلام! خلاصهٔ مرتب و متمرکز بر اساس فایل شما آماده شد. موارد مبهم/ناقص با `{نیازبه بررسی}` علامت خوردهاند.

# خلاصه تیتروار میانترم شبکههای پیشرفته

## فهرست مطالب
1. [مفاهیم پایه انتقال داده](#۱-مفاهیم-پایه-انتقال-داده)
2. [سوئیچینگ مداری و بستهای، تأخیر](#۲-سوئیچینگ-مداری-و-بستهای-تأخیر)
3. [ساختار اینترنت و وظایف هسته شبکه](#۳-ساختار-اینترنت-و-وظایف-هسته-شبکه)
4. [پروتکل، لایهبندی و مدل OSI](#۴-پروتکل-لایهبندی-و-مدل-osi)
5. [لایه پیوند، ARQ و MAC](#۵-لایه-پیوند-arq-و-mac)
6. [لایه شبکه: IP، آدرسدهی، CIDR، سابنت](#۶-لایه-شبکه-ip-آدرسدهی-cidr-سابنت)
7. [فورواردینگ و الگوریتمهای مسیریابی](#۷-فورواردینگ-و-الگوریتمهای-مسیریابی)
8. [مسیریابی مقیاسپذیر: AS، IGP، OSPF](#۸-مسیریابی-مقیاسپذیر-as-igp-ospf)
9. [BGP و مسیریابی بین دامنه](#۹-bgp-و-مسیریابی-بین-دامنه)
10. [IXP، CDN، SDN و Hot/Cold Potato](#۱۰-ixp-cdn-sdn-و-hotcold-potato)
11. [جمعبندی سریع و سوالات احتمالی](#۱۱-جمعبندی-سریع-و-سوالات-احتمالی)

---

## ۱. مفاهیم پایه انتقال داده

### تعریف کوتاه
انتقال داده در شبکه با روشهای ارسال بسته، اشتراک لینک و انتخاب مسیر انجام میشود.

### حالتهای ارسال بسته
| حالت | تعریف |
|---|---|
| Unicast | ارسال به یک گیرنده مشخص |
| Broadcast | ارسال به همه گرههای شبکه |
| Multicast | ارسال به زیرمجموعه مشخصی از گرهها |
| Anycast | ارسال به یکی از زیرمجموعه مشخصی از گرهها |

⭐ ایده پایه: اشتراک لینکها (Sharing Links).

### تقاضاهای برنامهها از شبکه
- قابلیت اطمینان
- خرابی/Corruption
- بستههای گمشده
- کنترل جریان و ازدحام
- قطعهبندی/Fragmentation
- تحویل به ترتیب

---

## ۲. سوئیچینگ مداری و بستهای، تأخیر

### تعریف کوتاه
در سوئیچینگ مداری منابع از قبل رزرو میشوند؛ در سوئیچینگ بستهای داده به بستههای کوچک شکسته و بهصورت آماری ارسال میشود.

### Circuit Switching
- منابع end-to-end برای «تماس» رزرو میشوند.
- هر لینک میتواند چند مدار داشته باشد؛ مثال: ۴ مدار.
- منابع اختصاصی: بدون اشتراکگذاری.
- عملکرد تضمینشده/شبیه مدار.
- اگر مدار استفاده نشود، بیکار میماند.
- کاربرد سنتی: شبکه تلفن.

### Packet Switching
- میزبان پیام برنامه را به بستههای L بیتی میشکند.
- بسته را با نرخ R به شبکه دسترسی میفرستد.
- تأخیر ارسال بسته:  
  \[
  d_{trans} = \frac{L}{R}
  \]
- R: نرخ لینک/ظرفیت لینک/پهنای باند لینک.

### مقایسه Circuit و Packet
| ویژگی | Circuit Switching | Packet Switching |
|---|---|---|
| اشتراک منابع | ندارد | دارد/آماری |
| تضمین | دارد | Best-effort |
| استفاده از لینک بیکار | هدر میرود | قابل استفاده |
| مثال | تلفن سنتی | اینترنت |

### مثال مهم
لینک 1 Gb/s؛ هر کاربر 100 Mb/s در حالت فعال؛ فعال ۱۰٪ زمان.
- Circuit switching: ۱۰ کاربر.
- Packet switching: با ۳۵ کاربر، احتمال اینکه بیش از ۱۰ کاربر همزمان فعال باشند کمتر از 0.0004 است.

⭐ نتیجه: Packet Switching با multiplexing آماری کاربران بیشتری را پشتیبانی میکند.

### Store-and-Forward
- کل بسته باید ابتدا به روتر برسد، سپس به لینک بعدی فرستاده شود.
- تأخیر یک-hop:  
  \[
  L=10Kbit,\ R=100Mbps \Rightarrow 0.1ms
  \]

### منابع تأخیر
\[
d_{nodal}=d_{proc}+d_{queue}+d_{trans}+d_{prop}
\]
- \(d_{proc}\): پردازش گره، بررسی خطا، تعیین لینک خروجی؛ معمولاً < میکروثانیه.
- \(d_{queue}\): انتظار در صف خروجی؛ وابسته به ازدحام.
- \(d_{trans}=L/R\)
- \(d_{prop}=d/s\)؛ \(s \approx 2\times10^8 m/s\)

### ازدحام و گمشدن بسته
- بستهها در بافر روتر صف میمانند.
- اگر نرخ ورود موقتاً از ظرفیت خروجی بیشتر شود، صف رشد میکند.
- وقتی حافظه صف پر شود، بسته گم میشود.

### مثال کاروان
- خودرو ≈ بیت؛ کاروان ≈ بسته؛ باجه ≈ لینک.
- زمان عبور کل کاروان از باجه: \(12\times10=120s\)
- انتشار از باجه اول به دوم: \(100km/(100km/hr)=1hr\)
- پاسخ: ۶۲ دقیقه.

⭐ فرمولهای تأخیر و تفاوت transmission/propagation حتماً مرور شود.

---

## ۳. ساختار اینترنت و وظایف هسته شبکه

### ساختار اینترنت
- اینترنت: «شبکهای از شبکهها».
- میلیونها access ISP باید به هم وصل شوند.
- گزینه: اتصال هر access ISP به یک global transit ISP.
- بین customer ISP و provider ISP توافق اقتصادی وجود دارد.

### دو وظیفه کلیدی هسته شبکه
| وظیفه | تعریف |
|---|---|
| Forwarding/Switching | عمل محلی: انتقال بسته از لینک ورودی به لینک خروجی مناسب |
| Routing | عملglobal: تعیین مسیر مبدأ-مقصد بستهها با الگوریتمهای مسیریابی |

### Routing در اینترنت اولیه
- جدولهای forwarding توسط routing protocols پر میشوند.
- اینترنت اولیه: بهروزرسانی دستی.
- پروتکلها جدول را بر اساس «هزینه» بهروز میکنند.
- تبادل جدول با همسایهها یا همه.
- استفاده از همسایهای که به کوتاهترین مسیر منتهی میشود.

---

## ۴. پروتکل، لایهبندی و مدل OSI

### تعریف پروتکل
مجموعهای از قواعد حاکم بر ارتباط بین عناصر شبکه (برنامهها، میزبانها، روترها).

پروتکل تعریف میکند:
- رابط به لایههای بالاتر (API)
- رابط peer-to-peer
- قالب و ترتیب پیامها
- اقدامات هنگام دریافت پیام

⭐ هر شیء پروتکل دو رابط دارد:
- Service interface: عملیات روی این پروتکل
- Peer-to-peer interface: پیامهای تبادلی با peer

واژه protocol overloaded است: هم specification رابط peer-to-peer، هم module پیادهساز.

### ویژگیهای لایهبندی
- هر لایه به خدمات لایه پایینتر تکیه و به لایه بالاتر خدمت میدهد.
- Interface تعامل را تعریف میکند.
- پیادهسازی را پنهان میکند (black box)؛ لایهها قابل تغییرند بدون تأثیر بر دیگران.

### پشته پروتکل اینترنت
| لایه | وظیفه | مثال |
|---|---|---|
| Application | پشتیبانی برنامههای شبکه | HTTP, IMAP, SMTP, DNS |
| Transport | انتقال داده process-to-process | TCP, UDP |
| Network | مسیریابی datagram از مبدأ به مقصد | IP, routing protocols |
| Link | انتقال داده بین عناصر مجاور | Ethernet, 802.11 WiFi, PPP |
| Physical | بیتها روی سیم | — |

### مدل ISO/OSI
دو لایه اضافه دارد که در پشته اینترنت نیست:
- Presentation: تفسیر معنا داده، رمزنگاری، فشردهسازی، قراردادهای ماشینمحور.
- Session: همزمانسازی، checkpointing، بازیابی تبادل داده.

⭐ در اینترنت این خدمات در صورت نیاز باید در application پیاده شوند. «آیا لازم است؟» بحثی است.

### محل لایهها
| تجهیز | لایهها |
|---|---|
| Host | هر ۷ لایه OSI |
| Switch | Physical + Data Link |
| Router | Physical + Data Link + Network |

### Encapsulation
- نمای end-to-end از لایهبندی و کپسولهسازی داده.
- جزئیات بیشتر در فایل موجود نیست: `{نیازبه بررسی}`

### تشبیه حملونقل
- tourist = datagram
- transport segment = communication link
- transportation mode = link-layer protocol
- travel agent = routing algorithm

---

## ۵. لایه پیوند، ARQ و MAC

### خدمات لایه پیوند
- Framing و link access:
  - کپسوله کردن datagram در frame با header/trailer
  - دسترسی به کانال اگر medium مشترک است
  - آدرسهای MAC در header frame؛ متفاوت از IP
- تحویل قابل اطمینان بین گرههای مجاور:
  - در لینکهای کمخطا کمتر استفاده میشود
  - لینکهای بیسیم: نرخ خطای بالا
- Flow control: pacing بین فرستنده و گیرنده مجاور
- Error detection: خطای ناشی از attenuation/noise؛ گیرنده خطا را تشخیص و retransmission درخواست یا frame را drop میکند
- Error correction: گیرنده بیت خطا را بدون retransmission شناسایی و اصلاح میکند
- Half-duplex: هر دو طرف میتوانند بفرستند ولی نه همزمان
- Full-duplex: ارسال همزمان دوطرفه

### Stop-and-Wait
- سادهترین ARQ.
- یک بسته بفرست، متوقف شو تا ACK برسد.
- استفاده از sequence number برای تشخیص تکرار.

### پر نگه داشتن لوله
- ارسال چند بسته همزمان.
- تعداد بستههای in-flight = window.
- اندازه پنجره لازم:  
  \[
  RTT \times bandwidth
  \]
- تحویل قابل اطمینان و unordered با چند Stop-and-Wait موازی.
- بعد از هر ACK بسته جدید بفرست.
- بعد از NACK:
  - Go-Back-N
  - «فقط بسته NACK شده را دوباره بفرست»  
    ⚠️ `{نیازبه بررسی}`: این جمله با Go-Back-N سازگار نیست؛ بیشتر به Selective Repeat شبیه است.

### اهداف پروتکلهای MAC
1. منصفانه بین کاربران
2. کارایی بالا
3. تأخیر کم
4. تحمل خطا
5. سادگی

---

## ۶. لایه شبکه: IP، آدرسدهی، CIDR، سابنت

### Service Model در IP
- Connectionless / datagram-based
- Best-effort و غیرقابل اطمینان
- بستهها گم میشوند و بازیابی ندارد
- تحویل خارج از ترتیب
- کپی تکراری
- تأخیر طولانی
- قالب datagram

⭐ IP تضمین تحویل، ترتیب یا عدم تکرار نمیدهد.

### ضعفهای طراحی IP
- منابع حریص (greedy sources) خوب مدیریت نمیشوند.
- ابزارهای حسابداری و قیمتگذاری ضعیف.
- ابزارهای مدیریت و اداره ضعیف.
- اعتماد مشکلدار شده است.
- استقرار تدریجی گاهی سخت است.
- نتیجه نبود کنترل متمرکز.
- دیگر «flag day» نداریم.
- آیا active networks راهحل است؟ `{نیازبه بررسی/بحثی}`

### کلاسهای IP
- کلاس D: Multicast
- کلاس E: آزمایشی
- کلاسهای A/B/C قدیمی/تا حدی obsolete.

### Classless Addressing و CIDR
- Supernets: اختصاص آدرسهای شبکه مجاور به یک سازمان.
- Classless routing یا CIDR.
- ترکیب ورودیهای جدول مسیریابی وقتی همه گرههای با prefix یکسان، hop یکسان دارند.

⭐ CIDR قالب:  
\[
a.b.c.d/x
\]
که x تعداد بیتهای subnet portion است.

### سابنت چیست؟
دستگاههایی که میتوانند بدون عبور از روتر میانی بهطور فیزیکی به هم برسند.

ساختار IP:
- subnet part: بیتهای مرتبه بالا؛ مشترک بین دستگاههای همان subnet
- host part: بیتهای مرتبه پایین

### مشکل آدرسدهی IP در ۱۹۹۱
| مشکل | توضیح |
|---|---|
| استفاده ناکارآمد از فضای سلسلهمراتبی | class C با ۲ میزبان: 2/255 = 0.78%؛ class B با ۲۵۶ میزبان: 256/65535 = 0.39% |
| تخلیه فضای آدرس | خطر اتمام class A و B |
| class C خیلی کوچک | برای بیشتر دامنهها |
| class A خیلی کم | IANA سختگیرانه |
| class B بزرگترین مشکل | — |

راهحلها:
- Subnetting
- Supernetting/CIDR
- NAT/آدرسهای غیررسمی محلی
- IPv6/آدرسهای عریضتر

### Supernetting / CIDR
- اختصاص بلوکهای پیوسته شماره شبکه به شبکههای نزدیک.
- نمایش بلوک با یک جفت: (first_network_address, count)
- محدود کردن اندازه بلوک به توان ۲.
- استفاده از bit mask/CIDR mask.
- همه روترها باید CIDR را بفهمند.
- ترکیب ورودیهای جدول وقتی prefix یکسان و hop یکسان است.

### Forwarding در روتر IP
- Lookup آدرس مقصد در forwarding table.
- اگر شناخته شد: forward به پورت درست.
- اگر ناشناخته: drop.
- کاهش TTL و بهروزرسانی header checksum.
- forward به interface خروجی.
- انتقال روی لینک.

⭐ Longest Prefix Matching: برای آدرس مقصد، ورودی جدول با طولانیترین prefix منطبق انتخاب میشود.

مثال: مقصد `101100111` → next hop = 8 چون `10110011` طولانیترین prefix منطبق است.

### Trie / Radix Tree
- هر داده با مسیر تا leaf نمایش داده میشود.
- تعداد internal nodes برابر تعداد حروف الفباست.
- دو شاخه.
- گره سیاه در leaf = next hop.
- Prefix A و B disjoint اگر هیچکدام prefix دیگری نباشد.
- Prefix A enclosure اگر حداقل یک عضو مجموعه وجود داشته باشد که A prefix آن باشد.
- ساختار مرتبسازی اصلاح میشود؛ bag برای enclosure و توزیع بازگشتی.  
  جزئیات بیشتر `{نیازبه بررسی}`.

---

## ۷. فورواردینگ و الگوریتمهای مسیریابی

### Forwarding vs Routing
| مفهوم | تعریف |
|---|---|
| Forwarding | انتقال بسته از ورودی به خروجی؛ lookup جدول |
| Routing | ساخت و نگهداری forwarding table با پروتکلها و الگوریتمها |

### تکنیکهای Forwarding
| روش | توضیح |
|---|---|
| Source routing | بسته مسیر را حمل میکند |
| Virtual circuit switching | جدول مدارهای مجازی؛ setup state |
| Datagram network | جدول آدرسهای global/IP؛ روتر next hop را نگه میدارد؛ بسته آدرس مقصد را حمل میکند |

### مشکل اندازه جدول
- ۴ میلیارد ورودی؟
- جستوجوی خطی: متوسط ۲ میلیارد مقایسه.
- با clock 3GHz و 4 cycle per match: حدود 2.6s؛ throughput 0.38 packet/s؛ خیلی بد.
- راه بهتر: استفاده از network address؛ جدول حداقل 1/1000 کوچکتر؛ 2.6ms؛ throughput 380 packet/s.
- راه بهترتر: یک جدول برای هر کلاس؛ network address بهعنوان index؛ یک دسترسی حافظه؛ با 4 cycle: 750 میلیون packet/s.

### الگوریتمهای مسیریابی
| دسته | ویژگی |
|---|---|
| Global / Link State | همه روترها topology و cost کامل دارند |
| Decentralized / Distance Vector | تبادل iterative با همسایهها؛ ابتدا فقط cost لینکهای مجاور |
| Dynamic | مسیرها سریعتر تغییر میکنند؛ periodic یا response به تغییر cost |
| Static | مسیرها کند تغییر میکنند |

### Dijkstra Link-State
- centralized: topology و link costs برای همه معلوم است via link state broadcast.
- کوتاهترین مسیر از یک source به همه.
- forwarding table برای همان node.
- iterative: بعد از k iteration، least-cost path به k مقصد معلوم است.

Notation:
- \(c_{x,y}\): cost لینک مستقیم x به y؛ اگر همسایه نباشند \(\infty\)
- \(D(v)\): تخمین فعلی cost کمترین مسیر از source به v
- \(p(v)\): predecessor
- \(N'\): مجموعه گرههایی که least-cost path قطعی آنها معلوم است

⭐ ممکن است oscillation رخ دهد وقتی link costs به traffic volume وابستهاند.

### Distance Vector
- مبتنی بر Bellman-Ford.
- \(D_x(y)\): cost کمترین مسیر از x به y.
- iterative, asynchronous:
  - local link cost change
  - DV update از همسایه
- distributed, self-stopping:
  - هر node فقط وقتی DV تغییر کند به همسایهها اطلاع میدهد.
  - اگر notification نیاید، action ندارد.

### مقایسه LS و DV
| معیار | LS | DV |
|---|---|---|
| Message complexity | n روتر، \(O(n^2)\) پیام | تبادل بین همسایهها؛ زمان convergence متغیر |
| Speed | \(O(n^2)\) algorithm/messages؛ oscillation ممکن | convergence متغیر؛ routing loop و count-to-infinity ممکن |
| Robustness | روتر میتواند cost غلط advertise کند؛ هر روتر جدول خودش را حساب میکند | DV غلط باعث black-holing و انتشار خطا در شبکه |

---

## ۸. مسیریابی مقیاسپذیر: AS، IGP، OSPF

### چرا مقیاسپذیری لازم است؟
- میلیاردها مقصد: نمیتوان همه را در جدول نگه داشت؛ تبادل جدول لینکها را اشغال میکند.
- autonomy اداری: هر شبکه میخواهد مسیریابی خودش را کنترل کند.

### Autonomous System (AS)
- تجمیع روترها در regions به نام AS/domain.
- Intra-AS: مسیریابی بین روترهای همان AS؛ همه روترها یک intra-domain protocol دارند.
- Inter-AS: مسیریابی بین ASها؛ gateway routers انجام میدهند.
- Gateway router: در edge AS، لینک به روترهای ASهای دیگر.

### IGP چیست؟
**IGP = Interior Gateway Protocol**  
پروتکل مسیریابی داخل یک AS/domain؛ مثل RIP، EIGRP، OSPF، IS-IS.

### پروتکلهای Intra-AS
| پروتکل | ویژگی |
|---|---|
| RIP | Classic DV؛ تبادل DV هر ۳۰ ثانیه؛ دیگر گسترده نیست |
| EIGRP | مبتنی بر DV؛ سابقاً Cisco-proprietary؛ از ۲۰۱۳ open شد |
| OSPF | Link-state؛ استاندارد RFC 2328 |
| IS-IS | استاندارد ISO؛ اساساً مشابه OSPF |

### OSPF
- Open/public.
- Classic link-state.
- هر روتر OSPF link-state advertisements را مستقیماً روی IP (نه TCP/UDP) به همه روترهای AS flood میکند.
- متریکها: bandwidth، delay و…
- هر روتر topology کامل دارد و با Dijkstra forwarding table میسازد.
- امنیت: همه پیامهای OSPF authenticated.

⭐ OSPF روی IP مستقیم است، نه TCP/UDP.

### OSPF سلسلهمراتبی
- دو سطح: local area و backbone.
- LSAs فقط در area یا backbone flood میشوند.
- هر node topology دقیق area خود را دارد؛ فقط direction مقاصد دیگر را میداند.
- Area border routers: فاصلهها به مقاصد area خود را summarize و در backbone advertise میکنند.
- Backbone router: اتصال به ASهای دیگر.
- Local routers: flood LS فقط در area؛ routing داخل area؛ forward به خارج via ABR.

---

## ۹. BGP و مسیریابی بین دامنه

### تعریف کوتاه
BGP پروتکل مسیریابی بین ASهاست؛ path vector، روی TCP، با هدف اصلی connectivity نه performance.

### تاریخچه
- Mid-80s: EGP
- Reachability protocol؛ بدون shortest path
- چرخهها را پشتیبانی نمیکرد (tree topology)
- با اتصال همه شبکهها به NSF backbone تکامل یافت.
- نتیجه: BGP بهعنوان routing protocol معرفی شد.
- آخرین نسخه: BGP-4
- BGP-4 از CIDR پشتیبانی میکند.
- هدف اصلی: connectivity نه performance.

### BGP Basics
- وقتی gateway 3a در AS3 مسیر AS3,X را به gateway 2c در AS2 advertise میکند:
  - AS3 به AS2 قول میدهد datagramها به سمت X را forward کند.
- BGP session: دو روتر BGP (peers) پیامها را روی TCP semi-permanent exchange میکنند.
- BGP یک «path vector» protocol است.
- مسیرها به destination network prefixes advertise میشوند.

### اتصال Peers
- BGP از TCP برای اتصال peers استفاده میکند.
- ASها reachability را فقط وقتی routes تغییر کنند exchange میکنند.
- مزایا:
  - سادگی BGP
  - no periodic refresh؛ routes تا withdraw یا قطع connection معتبرند
  - incremental updates
- معایب:
  - congestion control روی routing protocol؟
  - تعامل ضعیف در بار بالا

### eBGP و iBGP
| نوع | محدوده | قواعد |
|---|---|---|
| E-BGP | بین ASها | mapping به لینک فیزیکی؛ پیامها مثل هم |
| I-BGP | داخل همان AS | prefix از E-BGP به I-BGP و برعکس قابل advertise است؛ اما prefix از یک I-BGP neighbor به I-BGP neighbor دیگر advertise نمیشود |

⭐ دلیل قاعده iBGP: داخل AS، AS_PATH وجود ندارد و خطر loop هست. بنابراین I-BGP routers باید full mesh باشند (یا Route Reflector/Confederation).

- R3 میتواند prefixهای R4 را به R1 و R2 بگوید.
- R3 میتواند prefixهای R1 و R2 را به R4 بگوید.
- R3 نمیتواند prefixهای R1 را به R2 بگوید.
- R2 فقط با اتصال مستقیم به R1 میتواند این prefixها را بفهمد.

### Failure روی E-BGP Link
- اگر لینک R1-R2 down شود:
  - TCP connection میشکند.
  - BGP routes حذف میشوند.
  - این رفتار مطلوب است.

### پیامهای BGP
| پیام | کار |
|---|---|
| OPEN | باز کردن TCP connection به peer و authenticate |
| UPDATE | advertise مسیر جدید یا withdraw مسیر قدیمی |
| KEEPALIVE | زنده نگه داشتن connection؛ ACK برای OPEN |
| NOTIFICATION | گزارش خطا؛ بستن connection |

### BGP UPDATE
- لیست withdrawn routes
- Network layer reachability information
- لیست reachable prefixes
- Path attributes:
  - Origin
  - Path
  - Metrics
- همه prefixهای یک پیام یک path attribute یکسان دارند.

### Attributeهای مهم
| Attribute | معنی |
|---|---|
| LocalPREF | سیاست local preference؛ مقدار عددی؛ بالاتر بهتر |
| MED / Multi-exit Discriminator | انتخاب peering point؛ پایینتر بهتر |
| Import Rules | چه route advertisementهایی را قبول کنم؟ |
| Export Rules | چه routeهایی را به چه کسی forward کنم؟ |

### RIB
- Routes در RIBها ذخیره میشوند:
  - Adj-RIBs-In: اطلاعات مسیریابی یادگرفته از دیگر روترها، unprocessed
  - Loc-RIB: مسیرهای انتخابشده محلی
  - Adj-RIBs-Out: اطلاعات برای advertise به peers
- سیاستها با دو مجموعه filter برای هر peer اعمال میشوند:
  - Import filter
  - Export filter
- Filters در RPSL تعریف میشوند.
- مثال export:
  - to Customer: announce ANY
  - to Peer: announce Customer1 Customer2

### Export Policy
- AS فقط best paths را به همسایهها export میکند.
- تضمین میکند وقتی route announce شد، AS حاضر است traffic را transit کند.
- To Customers: همه routeهای learned از peers/providers/customers و self-origin.
- To Providers: routeهای learned از customers و self-origin.
- To Peers: routeهای learned از customers و self-origin.

### Import/Export Policy
- Import: با routeهای learned از neighbors چه کنم؟ انتخاب best path.
- Export: چه routeهایی را به neighbors announce کنم؟ وابسته به relationship.

⭐ ترتیب ترجیح route:  
\[
provider < peer < customer
\]
(یعنی customer معمولاً بالاتر/مطلوبتر است.)

### سیاست با BGP
- BGP امکان enforce سیاستها را میدهد.
- Policies جزو BGP نیستند؛ configuration information هستند.
- BGP با انتخاب از بین alternative paths و کنترل advertisement اعمال میکند.
- مثالها:
  - AS از transit بودن امتناع میکند؛ path advertise را محدود میکند.
  - AS برای برخی ASها transit میشود.
  - فقط به برخی ASها path advertise میکند.
  - برخی ASها را برای transit favor/disvavor میکند.

### Peering و Interconnection
- Interconnection pre-1995، circa 1995-2005، امروز: flattening due to CDNs and IXPs.
- Public/private interconnection:
  - چپ: colocation facility ساده با direct interconnects
  - راست: colocation facility که IX هم از طریق public switch/switching fabric ارائه میدهد.

### هزینههای Peering
- تجهیزات شبکه برای interconnection
- هزینه اجاره space و power در colocation
- interconnection fees توسط colocation/IX
- ظرفیت connectivity از PoP به بقیه شبکه
- operational fees
- نیروی مهندسی برای design و deploy

### انگیزههای Peering
- network effects
- redundancy بیشتر
- کنترل routing بیشتر
- latency کمتر
- congestion کمتر
- traffic management و predictability بهتر
- کاهش هزینهها

### مشکلات BGP
- رشد جدولهای BGP
- حجم بالای updateها
- تغییرات مکرر topology
- fault model تغییر کرده: اجزای خراب بیشتر، حملات عمدی
- یک ادعا: BGP نزدیک پایان عمر مفید است؛ اینترنت collapse میکند مگر اقدام کنیم.
- ادعای دیگر: BGP بهترین راهحل مهندسی ممکن است؛ نیاز به patchهای incremental داریم.
- `{نیازبه بررسی}`: کدام درست است؟ بحثی است.

### مقیاسدهی iBGP
- Confederations
- Route Reflectors

### رشد جدول BGP
- Address aggregation (CIDR)
- Address allocation
- AS number allocation/use

### Dynamics BGP
- Inherent vs accidental oscillation
- Rate limiting و route flap dampening
- Lots of noise
- Slow convergence

### Large BGP Tables Considered Harmful
- جدولها باید best routes و alternate routes را ذخیره کنند.
- بار زیاد برای روترهایی با alternate routes زیاد (مثل route reflectors).
- روترها ممکن است die کنند.
- CPU load بالا، خصوصاً هنگام session reset.

### دو مکانیزم برای کاهش Updateها
| مکانیزم | توضیح |
|---|---|
| Rate limiting | ارسال batch update هر MinRouteAdvertisementInterval ثانیه (+/- random fuzz)؛ پیشفرض ۳۰ ثانیه؛ روتر میتواند در این بازه نظر خود را تغییر دهد بدون اطلاع همسایه |
| Route Flap Dampening | تنبیه routeهای بدرفتار |

### چرا این همه Update؟
- Misconfiguration
- Route flap dampening گسترده نیست
- BGP مسیرهای alternate زیادی را explore میکند
- Software bugs
- BGP session resets بهخاطر congestion یا عدم interoperability؛ BGP sessions brittle هستند؛ یک update malformed کافی است session reset و 100K route flap شود.
- IGP instability صادرشده با MED یا IGP tie breaker
- Sub-optimal vendor implementation
- Secret sauce routing algorithms
- Weird policy interactions (MED oscillation, BAD GADGETS??) `{نیازبه بررسی}`
- `{نیازبه بررسی}`: موارد طنزآمیز فایل مثل gnomes/sprites/fairies.

### IGP Tie Breaking و MED
- IGP tie breaking میتواند internal instability را به کل دنیا export کند.
- MEDها هم میتوانند internal instability را export کنند.

### امنیت BGP
- BGP مانع advertise arbitrary prefixes توسط AS نمیشود.
- تعیین out-of-band prefix ownership.
- سوالات:
  - Decentralized verification؟
  - In-band verification؟
  - تشخیص routeهای ناقض policy؟
  - تأیید forwarding paths؟

### BGP Security Roadmap
| مرحله | توضیح |
|---|---|
| Step 1: Origin Validation (RPKI) | widely adopted، lightweight؛ جلوگیری از Prefix Hijacking؛ baseline قوی امنیت |
| Step 2: Path Validation (S*BGP) | نیازمند رمزنگاری سنگین و تغییرات ساختاری؛ جلوگیری از Path Manipulation |

### مدلهای سیاست مسیریابی BGP
| مدل | ترتیب ترجیح |
|---|---|
| Security 1st (Ideal) | SecP > LP > SP |
| Security 2nd (Moderate) | LP > SecP > SP |
| Security 3rd (Most popular) | LP > SP > SecP |

---

## ۱۰. IXP، CDN، SDN و Hot/Cold Potato

### IXP چیست؟
**IXP = Internet Exchange Point**  
نقطه تبادل اینترنت؛ یک switching fabric/مکان عمومی که شبکهها در آن peer میکنند و ترافیک را بهصورت محلی exchange میکنند. باعث کاهش هزینه transit، کاهش latency و flattening topology میشود.

### CDN چیست؟
**CDN = Content Delivery Network**  
شبکه توزیعشده سرورها/کشها نزدیک کاربران برای تحویل محتوا؛ باعث کاهش latency، کاهش بار backbone و flattening اینترنت میشود.

### SDN چیست؟
**SDN = Software-Defined Networking**  
جداسازی control plane از data plane؛ کنترل متمرکز/منطقی و برنامهپذیر؛ کنترلر قواعد forwarding را در سوییچها/روترها نصب میکند.

### مشکلات هسته شبکه
- سخت بودن توسعه فناوری جدید
- هزینه بالا
- باگهای زیاد
- عدم تغییر هسته/ossification

### اتصال SDN به data plane در روتر سنتی
روتر سنتی سه plane دارد:
- Management plane
- Control plane
- Data plane

در SDN:
- control plane از روتر جدا و به کنترلر متمرکز منتقل میشود.
- data plane همان forwarding ساده در روتر/سوییچ میماند.
- کنترلر از طریق southbound API (مثلاً OpenFlow) با data plane ارتباط دارد و flow rules را نصب میکند.
- data plane عمل match-action را انجام میدهد.

### Hot Potato vs Cold Potato Routing
| روش | توضیح | هدف |
|---|---|---|
| Hot Potato | بسته را در نزدیکترین خروجی/egress از AS خارج کن | حداقل کردن منابع AS خودی؛ ممکن است end-to-end بهینه نباشد |
| Cold Potato | بسته را بیشتر در AS نگه دار و از خروجی بهتر/بهینه خارج کن | ممکن است latency/cost end-to-end بهتر شود |

⭐ Hot Potato = زودتر بیرون فرستادن؛ Cold Potato = نگه داشتن برای خروج بهینهتر.

---

## ۱۱. جمعبندی سریع و سوالات احتمالی

### جمعبندی سریع
- Circuit switching منابع را رزرو میکند؛ packet switching آماری و انعطافپذیرتر است.
- تأخیر nodal از پردازش، صف، transmission و propagation تشکیل میشود.
- لایهبندی، encapsulation و interfaceها پایه معماری شبکهاند.
- IP best-effort و connectionless است؛ CIDR و longest prefix matching کلید forwarding هستند.
- LS با Dijkstra و DV با Bellman-Ford کار میکند؛ هر کدام مزایا/معایب خود را دارند.
- AS مقیاسپذیری را با intra-AS و inter-AS فراهم میکند.
- OSPF link-state داخل AS؛ BGP path-vector بین ASها.
- BGP سیاستمحور است، نه performanceمحور؛ iBGP full mesh لازم دارد مگر با RR/Confederation.
- IXP/CDN باعث flattening اینترنت میشوند؛ SDN کنترل را متمرکز و data plane را ساده میکند.

### سوالات احتمالی امتحان
1. تفاوت Unicast، Broadcast، Multicast و Anycast را بنویسید.
2. Circuit switching و packet switching را مقایسه کنید.
3. فرمول تأخیر transmission و propagation را بنویسید.
4. مثال 1Gb/s و 100Mb/s را برای circuit و packet حل کنید.
5. Store-and-forward چیست؟ مثال یک-hop را حل کنید.
6. Forwarding و Routing چه تفاوتی دارند؟
7. لایههای پشته اینترنت و مدل OSI را مقایسه کنید.
8. دو لایه اضافه OSI چیست و چرا در اینترنت نیستند؟
9. خدمات لایه پیوند را نام ببرید.
10. Stop-and-Wait و پنجره sliding را توضیح دهید.
11. اهداف MAC protocols چیست؟
12. Service model در IP چیست؟
13. سابنت را تعریف کنید و ساختار IP را بنویسید.
14. CIDR و longest prefix matching را با مثال توضیح دهید.
15. مشکل آدرسدهی IP در ۱۹۹۱ و راهحلها را بنویسید.
16. Forwarding در روتر IP را مرحلهبهمرحله بگویید.
17. Dijkstra و Distance Vector را مقایسه کنید.
18. count-to-infinity و oscillation را توضیح دهید.
19. AS، intra-AS، inter-AS و gateway router را تعریف کنید.
20. OSPF و iBGP full mesh را توضیح دهید.
21. پیامهای BGP و attributeهای LocalPREF/MED را بنویسید.
22. RIB و import/export policy را توضیح دهید.
23. IXP و CDN را تعریف کنید.
24. SDN چگونه به data plane متصل میشود؟
25. Hot Potato و Cold Potato را مقایسه کنید.
26. RPKI و S*BGP چه کاری میکنند؟

### ⚠️ موارد نیازبه بررسی
- تناقض Go-Back-N با «فقط بسته NACK شده را دوباره بفرست» در متن.
- active networks بهعنوان راهحل: بحثی/نیازمند بررسی.
- BAD GADGETS و برخی موارد طنزآمیز فایل: نیازمند بررسی.
- جزئیات کامل Encapsulation و Trie در فایل موجود محدود است.