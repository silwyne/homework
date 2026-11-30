# **چیت‌شیت جامع Routing، AS، BGP و ساختار اینترنت**

این جزوه را به شکل یک Cheat Sheet مهندسی شبکه تنظیم کردم؛ به‌گونه‌ای که هم برای یادگیری مفهومی و هم برای مرور امتحان و مصاحبه فنی مناسب باشد.

مطالب را از مفاهیم پایه شروع می‌کنیم و به BGP، سیاست‌های مسیریابی و الگوریتم‌های انتخاب مسیر می‌رسیم.



Network Engineering

Routing & BGP

Study Cheat Sheet



## **فهرست مطالب**

1. دسته‌بندی الگوریتم‌های Routing
2. مقایسه Link State، Distance Vector و Path Vector
3. مفهوم AS و نقش آن در اینترنت
4. دسته‌بندی پروتکل‌ها بر اساس AS
5. ساختار اینترنت قبل و بعد از 1995
6. NSF و تحول اینترنت
7. CDN چیست؟
8. EGP تا BGP
9. CIDR چیست؟
10. معرفی BGP و انواع آن
11. Prefix Sharing و Defining Policy
12. چرا BGP از TCP استفاده می‌کند؟
13. BGP Operations
14. BGP Filtering
15. BGP Attributes
16. MED و IGP
17. Hot Potato Routing

# **1. دسته‌بندی الگوریتم‌های Routing**

Routing یعنی پیدا کردن بهترین مسیر برای انتقال Packet از یک شبکه به شبکه دیگر.

الگوریتم‌های Routing را از نظر روش تصمیم‌گیری می‌توان به سه دسته اصلی تقسیم کرد:

**سه خانواده اصلی الگوریتم‌های مسیریابی**

**1. Link State**

هر Router تصویری از توپولوژی شبکه دارد و بر اساس آن کوتاه‌ترین مسیر را محاسبه می‌کند.

مثال: OSPF، IS-IS

**2. Distance Vector**

هر Router اطلاعات فاصله تا مقصد را از همسایه‌های خود یاد می‌گیرد.

مثال: RIP

**3. Path Vector**

Router مسیر رسیدن به مقصد را همراه با اطلاعات مسیر ASها دریافت می‌کند.

مثال: BGP

## **1.1 الگوریتم Link State**

در این روش هر Router اطلاعات لینک‌های متصل به خودش را منتشر می‌کند.

سپس تمام Routerها با جمع‌آوری این اطلاعات، یک نقشه منطقی از توپولوژی شبکه می‌سازند.

**نحوه عملکرد:**

1. Router وضعیت لینک‌های خودش را شناسایی می‌کند.
2. اطلاعات لینک‌ها را به سایر Routerها منتشر می‌کند.
3. همه Routerها یک Link-State Database ایجاد می‌کنند.
4. الگوریتم SPF یا Dijkstra اجرا می‌شود.
5. بهترین مسیر محاسبه و وارد Routing Table می‌شود.

[What is OSPF? | CCNA 200-301](https://images.openai.com/static-rsc-4/F9tML0naVeN56vwt-Hr-ioBQZSVXb3PkHqNnnbnNf61k1aDND8akM-7q_cuGs4AzZ06fGPmkBDwVMsOJ8E9BqfGIxLeLGIoEsn0xwli5Ljx3ZkE94Wfsjb_pC1rG7PkxZHOxmduul8cFNNSfvV3DHp2gAToKMaKrlajCG5wqEVo?purpose=inline)

[pingmynetwork.com](https://pingmynetwork.com/network/ccna-200-301/what-is-ospf?utm_source=chatgpt.com)

**مزایا:**

- همگرایی نسبتاً سریع.
- دید کامل از توپولوژی داخل یک Area یا Domain.
- مناسب شبکه‌های بزرگ و پیچیده.
- جلوگیری بهتر از Loop نسبت به Distance Vector کلاسیک.

**معایب:**

- مصرف CPU و RAM بیشتر.
- پیچیدگی پیاده‌سازی و مدیریت.
- نیاز به تبادل و نگهداری اطلاعات توپولوژی.

**کاربرد:** مسیریابی داخلی سازمان‌ها، دیتاسنترها و شبکه‌های بزرگ.

## **1.2 الگوریتم Distance Vector**

در این روش Router از همسایه‌های خودش یاد می‌گیرد که برای رسیدن به مقصد، چه فاصله‌ای وجود دارد.

معمولاً از الگوریتم Bellman-Ford استفاده می‌شود.

فرمول مفهومی:

\\[ D_x(y)=\min_v\\{c(x,v)+D_v(y)\\} \\]

- \\(D_x(y)\\): فاصله Router X تا مقصد Y
- \\(c(x,v)\\): هزینه لینک بین X و همسایه V
- \\(D_v(y)\\): فاصله همسایه V تا مقصد Y

**نحوه عملکرد:**

1. Router جدول مسیریابی خود را به همسایه‌ها می‌فرستد.
2. همسایه‌ها اطلاعات مسیر را دریافت می‌کنند.
3. هزینه رسیدن به مقصد را محاسبه می‌کنند.
4. در صورت بهتر بودن مسیر، Routing Table به‌روزرسانی می‌شود.

[Intradomain Routing - OMSCS Notes](https://images.openai.com/static-rsc-4/z22sIuLi8wBCcYUt9jw0a5OiCvVtihE9V5O2qnC5V03tj-sS5R3CBeL2UU-1MzrakIXfQ-zxswgL3Sgm3oJTCxhO_LoxxYMPFOL46PrEbd6_qWXZvLzj1oPQZpAqxb7JSjivLVisCLBgU9UJKU0MGDNFe89As0KqyWKM-BTW3Ug?purpose=inline)

[omscs-notes.com](https://www.omscs-notes.com/computer-networks/intradomain-routing/?utm_source=chatgpt.com)

**مزایا:**

- ساده و سبک.
- نیاز کمتر به منابع سخت‌افزاری.
- راه‌اندازی و مدیریت آسان‌تر.

**معایب:**

- احتمال Routing Loop.
- مشکل Count to Infinity.
- همگرایی کندتر در بعضی شرایط.
- دید محدود نسبت به توپولوژی کل شبکه.

**راهکارهای کاهش Loop:**

- Split Horizon
- Route Poisoning
- Poison Reverse
- Hold-down Timer

**کاربرد:** شبکه‌های کوچک و ساده؛ نمونه معروف آن RIP است.

## **1.3 الگوریتم Path Vector**

این الگوریتم علاوه بر مقصد، مسیر عبور از Autonomous Systemها را نیز نگهداری می‌کند.

مهم‌ترین نمونه آن BGP است.

فرض کن شبکه‌ای می‌خواهد به Prefix زیر برسد:

`203.0.113.0/24`

دو مسیر دریافت می‌کند:

```
Path 1: AS100 → AS200 → AS300
Path 2: AS400 → AS500 → AS300
```

Router می‌تواند با بررسی AS_PATH و سایر Attributeها تصمیم بگیرد کدام مسیر را انتخاب کند.

**مزایا:**

- جلوگیری از Loop بین ASها با بررسی AS_PATH.
- امکان تعریف Policyهای پیچیده.
- مقیاس‌پذیری بالا در اینترنت.
- کنترل مسیرهای ورودی و خروجی.

**معایب:**

- پیچیدگی زیاد.
- همگرایی ممکن است کند باشد.
- انتخاب مسیر فقط بر اساس کوتاه‌ترین مسیر فیزیکی نیست.
- نیازمند Policy و مدیریت دقیق است.

**کاربرد:** ارتباط بین ISPها، شبکه‌های سازمانی بزرگ و اینترنت جهانی.

## **2. مقایسه سه الگوریتم**

| ویژگی          | Link State       | Distance Vector | Path Vector                |
| -------------- | ---------------- | --------------- | -------------------------- |
| دید توپولوژی   | گسترده در Domain | محدود به همسایه | مسیر ASها                  |
| الگوریتم معروف | Dijkstra         | Bellman-Ford    | Path Vector                |
| اطلاعات ارسالی | وضعیت لینک       | فاصله تا مقصد   | مسیر ASها و Attributeها    |
| سرعت همگرایی   | معمولاً سریع     | معمولاً کندتر   | وابسته به Policy و تغییرات |
| پیچیدگی        | بالا             | پایین           | بسیار بالا                 |
| مقیاس کاربرد   | داخل AS          | داخل AS         | بین ASها                   |
| مثال           | OSPF             | RIP             | BGP                        |

**نکته مهم امتحانی:**

- Link State = شناخت توپولوژی
- Distance Vector = شناخت فاصله
- Path Vector = شناخت مسیر عبوری از ASها

هیچ‌کدام در تمام شرایط بهترین نیستند؛ انتخاب الگوریتم به مقیاس، هدف و نوع شبکه بستگی دارد.

# **3. Autonomous System یا AS چیست؟**

**تعریف**

Autonomous System مجموعه‌ای از شبکه‌ها و Routerها است که تحت مدیریت یک سازمان یا نهاد واحد قرار دارند و یک سیاست مسیریابی مشخص را در سطح بین ASها دنبال می‌کنند.

هر AS معمولاً یک شماره اختصاصی به نام ASN یا Autonomous System Number دارد.

مثال:

- AS مربوط به یک ISP
- AS مربوط به Google
- AS مربوط به یک دانشگاه بزرگ
- AS مربوط به یک شرکت بین‌المللی

[Border Gateway Protocol and Interdomain Routing | by Abhijit Roy | Medium](https://images.openai.com/static-rsc-4/TGZmRiT166tDva0N__FGGZvjQDpy9S3l16-suz7sE5PBbTBekiz-aAgxvpz1tUkphxHC8wqvP0FZsxyF4Olg1vDwE5gAMPvEHtcR7zFUZU0b2XwLssLduaXTc878S2K9FOcwDV21LW2IaVyJcuHyqA1EhR42AwbssPVU2gJdAko?purpose=inline)

[medium.com](https://medium.com/%40myac.abhijit/border-gateway-protocol-and-interdomain-routing-b3d23eeb9998?utm_source=chatgpt.com)

## **چرا از AS استفاده می‌کنیم؟**

اینترنت میلیون‌ها شبکه دارد. اگر تمام Routerهای دنیا مجبور بودند توپولوژی کامل یکدیگر را نگهداری کنند، مدیریت اینترنت بسیار دشوار می‌شد.

AS باعث می‌شود شبکه به Domainهای مدیریتی مستقل تقسیم شود.

**مزایای AS:**

1. Scalability: کاهش پیچیدگی مدیریت اینترنت.
2. Administrative Autonomy: هر سازمان سیاست خودش را تعیین می‌کند.
3. Routing Policy: امکان کنترل مسیرهای ورودی و خروجی.
4. Hierarchical Routing: مسیریابی سلسله‌مراتبی.
5. Fault Isolation: مشکلات داخلی یک AS لزوماً تمام اینترنت را درگیر نمی‌کند.

## **نقش AS در توزیع‌پذیری (Scalability)**

فرض کن اینترنت یک شبکه یکپارچه بدون تقسیم‌بندی بود.

هر Router باید اطلاعات مربوط به میلیون‌ها شبکه و مسیر را مدیریت می‌کرد.

اما با AS:

```
Internet
   |
   +--- AS 100 (ISP A)
   |       +--- Internal Routers
   |
   +--- AS 200 (ISP B)
   |       +--- Internal Routers
   |
   +--- AS 300 (Google)
           +--- Internal Routers
```

هر AS:

- توپولوژی داخلی خودش را مدیریت می‌کند.
- اطلاعات قابل دسترس را به سایر ASها اعلام می‌کند.
- لازم نیست تمام جزئیات داخلی خودش را در اختیار اینترنت قرار دهد.

**نتیجه:** کاهش وابستگی بین شبکه‌ها و افزایش مقیاس‌پذیری اینترنت.

# **4. دسته‌بندی Routing Protocolها از نظر محدوده AS**

از نظر محدوده فعالیت، پروتکل‌های مسیریابی دو دسته اصلی دارند:

## **4.1 IGP (Interior Gateway Protocol)**

پروتکل‌هایی که برای مسیریابی درون یک Autonomous System استفاده می‌شوند.

مثال‌ها:

- OSPF
- IS-IS
- RIP
- EIGRP

هدف: پیدا کردن بهترین مسیر در داخل یک AS.

## **4.2 EGP (Exterior Gateway Protocol)**

پروتکل‌هایی که برای تبادل اطلاعات مسیریابی بین Autonomous Systemها استفاده می‌شوند.

مهم‌ترین نمونه امروزی:

\- BGP (Border Gateway Protocol)

هدف: تبادل Prefixها و اعمال سیاست‌های مسیریابی بین ASهای مستقل.

[27年　第1回　「伝送設備」 - 電気通信主任技術者　過去問解説.com](https://images.openai.com/static-rsc-4/QbNwErJCsSFUS_xBgVILCc1mL2pL-ygd3JzpcF4wqbHx2-Evswgw9U0CMOWs5kfbK2EbnfTyL-KGYHBCc1q1PKZKxMwEk9vTGUrxN0NsT80rn2tnEn9KYaeJ8CqayNAYXscRnRINCbdCBrRXo8DsK_BIRrx3Gs526ABnTiy0TFc?purpose=inline)

[denkitsushin.com](https://denkitsushin.com/blog-entry-23.html?utm_source=chatgpt.com)

| ویژگی       | IGP                   | EGP                       |
| ----------- | --------------------- | ------------------------- |
| محدوده      | داخل AS               | بین ASها                  |
| هدف         | بهینه‌سازی مسیر داخلی | تبادل مسیر و اعمال Policy |
| معیار تصمیم | Metric و Cost         | Policy و BGP Attributes   |
| نمونه       | OSPF، IS-IS           | BGP                       |

**نکته:** واژه EGP دو کاربرد دارد:

1. به‌صورت عمومی به خانواده پروتکل‌های Exterior Gateway اشاره می‌کند.
2. EGP همچنین نام یک پروتکل قدیمی مشخص است که قبل از BGP استفاده می‌شد.

# **5. ساختار اینترنت قبل و بعد از 1995**

برای درک BGP باید بدانیم اینترنت چگونه از یک شبکه نسبتاً متمرکز به مجموعه‌ای از ASهای مستقل تبدیل شد.

## **5.1 اینترنت قبل از 1995**

در سال‌های اولیه، اینترنت ساختاری نسبتاً سلسله‌مراتبی داشت.

ویژگی‌ها:

- شبکه‌های دانشگاهی و تحقیقاتی نقش مهمی داشتند.
- NSFNET یکی از ستون‌های اصلی Backbone اینترنت بود.
- ترافیک بسیاری از شبکه‌ها از Backboneهای مرکزی عبور می‌کرد.
- تعداد شبکه‌های مستقل تجاری کمتر بود.
- EGP برای تبادل اطلاعات مسیریابی بین شبکه‌ها استفاده می‌شد.

نمودار ساده‌شده:

\#chatgpt-mermaid-\_r_oc\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_oc\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_oc\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_oc\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_oc\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_oc\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_oc\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_oc\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_oc\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_oc\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_oc\_ p{margin:0;}#chatgpt-mermaid-\_r_oc\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_oc\_ .label text,#chatgpt-mermaid-\_r_oc\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .node rect,#chatgpt-mermaid-\_r_oc\_ .node circle,#chatgpt-mermaid-\_r_oc\_ .node ellipse,#chatgpt-mermaid-\_r_oc\_ .node polygon,#chatgpt-mermaid-\_r_oc\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .rough-node .label text,#chatgpt-mermaid-\_r_oc\_ .node .label text,#chatgpt-mermaid-\_r_oc\_ .image-shape .label,#chatgpt-mermaid-\_r_oc\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_oc\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .rough-node .label,#chatgpt-mermaid-\_r_oc\_ .node .label,#chatgpt-mermaid-\_r_oc\_ .image-shape .label,#chatgpt-mermaid-\_r_oc\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_oc\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_oc\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_oc\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_oc\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_oc\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_oc\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_oc\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_oc\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_oc\_ .icon-shape,#chatgpt-mermaid-\_r_oc\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_oc\_ .icon-shape p,#chatgpt-mermaid-\_r_oc\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_oc\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_oc\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_oc\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_oc\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_oc\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_oc\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_oc\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_oc\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_oc\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .node rect,#chatgpt-mermaid-\_r_oc\_ .node circle,#chatgpt-mermaid-\_r_oc\_ .node ellipse,#chatgpt-mermaid-\_r_oc\_ .node polygon,#chatgpt-mermaid-\_r_oc\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_oc\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_oc\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_oc\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}University ANSFNET BackboneUniversity BResearch Network CRegional Network DUniversity EResearch Network F

این ساختار یک مدل ساده‌شده است؛ همه شبکه‌های آن دوره الزاماً فقط از یک مسیر عبور نمی‌کردند.

## **5.2 اینترنت بعد از 1995**

در دهه 1990، اینترنت تجاری‌سازی شد و NSFNET Backbone در سال 1995 از نقش Backbone اصلی خارج شد.

ساختار اینترنت به سمت شبکه‌ای از ASهای مستقل و متصل به یکدیگر حرکت کرد.

ویژگی‌ها:

- ISPهای تجاری گسترش پیدا کردند.
- BGP جایگزین EGP قدیمی برای Routing بین Domainها شد.
- ارتباطات Peering و Transit اهمیت پیدا کردند.
- ساختار اینترنت غیرمتمرکزتر شد.
- هر AS می‌توانست Policy مسیریابی خودش را داشته باشد.

نمودار:

\#chatgpt-mermaid-\_r_od\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_od\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_od\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_od\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_od\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_od\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_od\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_od\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_od\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_od\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_od\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_od\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_od\_ p{margin:0;}#chatgpt-mermaid-\_r_od\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_od\_ .label text,#chatgpt-mermaid-\_r_od\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ .node rect,#chatgpt-mermaid-\_r_od\_ .node circle,#chatgpt-mermaid-\_r_od\_ .node ellipse,#chatgpt-mermaid-\_r_od\_ .node polygon,#chatgpt-mermaid-\_r_od\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .rough-node .label text,#chatgpt-mermaid-\_r_od\_ .node .label text,#chatgpt-mermaid-\_r_od\_ .image-shape .label,#chatgpt-mermaid-\_r_od\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_od\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .rough-node .label,#chatgpt-mermaid-\_r_od\_ .node .label,#chatgpt-mermaid-\_r_od\_ .image-shape .label,#chatgpt-mermaid-\_r_od\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_od\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_od\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_od\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_od\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_od\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_od\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_od\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_od\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_od\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_od\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_od\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_od\_ .icon-shape,#chatgpt-mermaid-\_r_od\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_od\_ .icon-shape p,#chatgpt-mermaid-\_r_od\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_od\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_od\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_od\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_od\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_od\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_od\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_od\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_od\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_od\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_od\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_od\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_od\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_od\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_od\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_od\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_od\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_od\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .node rect,#chatgpt-mermaid-\_r_od\_ .node circle,#chatgpt-mermaid-\_r_od\_ .node ellipse,#chatgpt-mermaid-\_r_od\_ .node polygon,#chatgpt-mermaid-\_r_od\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_od\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_od\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_od\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_od\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_od\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}AS 100 - ISP AAS 200 - ISP BAS 300 - Cloud ProviderAS 400 - EnterpriseAS 500 - ISP CBGPBGPBGPBGPBGPBGP

## **مقایسه دو ساختار**

| قبل از 1995                        | بعد از 1995                     |
| ---------------------------------- | ------------------------------- |
| ساختار نسبتاً سلسله‌مراتبی         | ساختار توزیع‌شده‌تر             |
| نقش پررنگ NSFNET                   | ISPهای تجاری متعدد              |
| EGP قدیمی                          | BGP                             |
| وابستگی بیشتر به Backboneهای مرکزی | Peering و Transit گسترده        |
| شبکه‌های تحقیقاتی و دانشگاهی       | شبکه‌های تجاری، سازمانی و عمومی |

نکته تاریخی

سال 1995 به معنی اختراع BGP یا شروع ناگهانی اینترنت مدرن نیست. BGP-1 در سال 1989 معرفی شد و BGP-4 در سال 1994 استاندارد شد. سال 1995 نقطه مهمی در تجاری‌سازی و تغییر ساختار Backbone اینترنت است.

# **6. NSF چیست؟**

**NSF = National Science Foundation**

یک سازمان دولتی مستقل در ایالات متحده آمریکا است که از تحقیقات علمی و فناوری حمایت می‌کند.

نقش آن در تاریخ اینترنت:

1. حمایت مالی از توسعه شبکه‌های تحقیقاتی.
2. کمک به گسترش اتصال دانشگاه‌ها.
3. ایجاد و توسعه NSFNET در دهه 1980.
4. کمک به توسعه زیرساخت Backbone اینترنت.

## **NSFNET چه بود؟**

NSFNET یک شبکه Backbone با سرعت بالا بود که برای اتصال دانشگاه‌ها و مراکز تحقیقاتی آمریکا توسعه داده شد.

[Come e' stata creata internet⎯1969--1984-->1994. Mappe - labzise_socializzare i saperi - groups - Crabgrass](https://images.openai.com/static-rsc-4/Mc8UfVOsag6noZBbpJsMIkytaVH8wgwD5W9vWH6Qrw0mYDoxrmU3V7OTRSEojbvAhS5sSpCDldV_SNaZ2HfuQPoH4ML1Zo57TaAv3qrBlZOVczNEdTracJAlD1YoPNWoUaVGl9T5jerCwmlYM4gZl97-UGRc7tKRSrrPvjR0xcU?purpose=inline)

[we.riseup.net](https://we.riseup.net/labzise/come-e-stata-creata-internet?utm_source=chatgpt.com)

**نکته:** NSF یک سازمان است، اما NSFNET یک شبکه بود که تحت حمایت آن توسعه پیدا کرد.

# **7. CDN چیست؟**

**CDN = Content Delivery Network**

شبکه‌ای توزیع‌شده از سرورهاست که محتوای وب‌سایت‌ها را در نقاط جغرافیایی مختلف نگهداری می‌کند تا کاربران محتوا را از نزدیک‌ترین یا مناسب‌ترین سرور دریافت کنند.

[MaxiDica – MaxiDica, a dica que você procura.](https://images.openai.com/static-rsc-4/XsBwRpaVUN7cwPBi92QRcX7TR6eNlcn4I54ZcbEVxQyUyr7fBvOESrvgM6_pyyojLnXdtRA6gpOy3M5qwWHBwiel3nSAbDTMaivQTOKD8T2hRa134qd5XCqyZGf5Hyx54_COylwvCK-5cmV0RXJxam8yQsArJP9mt0p7QRjA_Lo?purpose=inline)

[maxidica.com.br](https://maxidica.com.br/?utm_source=chatgpt.com)

## **CDN چگونه کار می‌کند؟**

فرض کن یک کاربر در تهران می‌خواهد یک تصویر را از وب‌سایتی دریافت کند که سرور اصلی آن در آمریکا قرار دارد.

بدون CDN:

```
User Tehran
    |
    v
Origin Server USA
    |
    v
Content
```

با CDN:

```
User Tehran
    |
    v
Nearest CDN Edge Server
    |
    v
Cached Content
```

اگر محتوا در Edge Server موجود باشد، از همان‌جا تحویل داده می‌شود.

اگر موجود نباشد، CDN ممکن است محتوا را از Origin دریافت کرده و Cache کند.

## **مزایای CDN**

| مزیت                | توضیح                              |
| ------------------- | ---------------------------------- |
| کاهش Latency        | نزدیک‌تر شدن محتوا به کاربر        |
| کاهش Load           | کاهش درخواست‌های مستقیم به Origin  |
| افزایش Availability | امکان استفاده از چند Edge Server   |
| کاهش Bandwidth      | کاهش انتقال تکراری محتوا از Origin |
| افزایش Performance  | بارگذاری سریع‌تر وب‌سایت           |

**ارتباط CDN با Routing و BGP:**

CDNها معمولاً در چندین شبکه و دیتاسنتر حضور دارند. از BGP برای اعلام Prefixها و مدیریت دسترسی به شبکه‌هایشان استفاده می‌کنند.

همچنین با تکنیک‌هایی مثل Anycast می‌توانند یک IP یکسان را از چندین موقعیت جغرافیایی Advertise کنند تا ترافیک به یک نقطه مناسب هدایت شود.

# **8. از EGP تا BGP**

## **EGP قدیمی**

در اینترنت اولیه، برای تبادل اطلاعات مسیریابی بین شبکه‌های بزرگ از پروتکل EGP استفاده می‌شد.

مشکل اصلی آن این بود که فرضیات محدودی درباره ساختار اینترنت و ارتباطات شبکه‌ها داشت و برای توپولوژی پیچیده و رو به رشد اینترنت مناسب نبود.

## **ظهور BGP**

BGP برای حل مشکلات مقیاس‌پذیری و فراهم کردن کنترل بیشتر بر Routing بین ASها توسعه پیدا کرد.

تکامل نسخه‌ها:

| نسخه  | توضیح                                    |
| ----- | ---------------------------------------- |
| EGP   | پروتکل قدیمی مسیریابی بین شبکه‌ها        |
| BGP-1 | معرفی در سال 1989                        |
| BGP-2 | توسعه اولیه                              |
| BGP-3 | بهبودهای بیشتر                           |
| BGP-4 | پشتیبانی از CIDR و مسیریابی Prefix-based |

امروزه BGP-4 پایه اصلی مسیریابی بین ASها در اینترنت است.

**تفاوت مهم:** BGP فقط کوتاه‌ترین مسیر را پیدا نمی‌کند؛ بلکه مسیری را انتخاب می‌کند که با سیاست‌های مدیریتی و تجاری AS سازگار باشد.

# **9. CIDR چیست؟**

**CIDR = Classless Inter-Domain Routing**

روشی برای تخصیص IP Address و اعلام Prefixها است که محدودیت‌های کلاس‌های قدیمی IP یعنی Class A، B و C را از بین برد.

قبل از CIDR، آدرس‌دهی IP بر اساس کلاس انجام می‌شد.

مثلاً:

- Class A: معمولاً `/8`
- Class B: معمولاً `/16`
- Class C: معمولاً `/24`

این روش باعث هدررفت فضای IP می‌شد.

## **CIDR چگونه کار می‌کند؟**

در CIDR از Prefix Length استفاده می‌کنیم.

مثال:

`192.168.1.0/24`

یعنی:

- 32 بیت طول IPv4
- 24 بیت برای بخش Network
- 8 بیت برای بخش Host

بنابراین تعداد آدرس‌ها:

\\[ 2^{32-24}=256 \\]

## **مزایای CIDR**

1. استفاده بهینه‌تر از فضای IP.
2. تخصیص انعطاف‌پذیر Prefixها.
3. امکان Route Aggregation یا Summarization.
4. کاهش تعداد Routeهای موجود در Routing Table.
5. کمک به مقیاس‌پذیری اینترنت.

مثال Route Aggregation:

```
192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24
          |
          v
192.168.0.0/22
```

به جای اعلام چهار Route، می‌توان یک Prefix تجمیع‌شده را اعلام کرد.

نکته امتحانی

CIDR یکی از قابلیت‌های مهم BGP-4 است و به کاهش رشد Routing Table اینترنت کمک می‌کند.

# **10. BGP چیست؟**

**BGP = Border Gateway Protocol**

یک پروتکل مسیریابی از نوع Path Vector است که برای تبادل اطلاعات Routing بین Autonomous Systemها استفاده می‌شود.

BGP پروتکل اصلی Inter-Domain Routing در اینترنت است.

## **وظایف اصلی BGP**

1. اعلام Prefixهای قابل دسترس.
2. دریافت Routeهای سایر ASها.
3. انتخاب بهترین مسیر با توجه به Policy و Attributeها.
4. جلوگیری از Loop در سطح AS با AS_PATH.
5. اعمال سیاست‌های تجاری و مدیریتی.
6. مدیریت ارتباطات بین ASها.

[ISP Column - May 2006](https://images.openai.com/static-rsc-4/gzyy8QD9Rd3KgQWbrezMG0oohtGytvWNXoDOveKApiB3Zd9ehMD1T85SN-3ItSki550a4Ww24OluIwqAViIVEqY__cgdsrGokbp_kMpc2KVjzM5jp_gqD97fZaXcdcAx9N0hVWj4C-By2_2j038z8eoh3904LwHajYaYs61L6dU?purpose=inline)

[potaroo.net](https://www.potaroo.net/papers/isoc/2006-05/bgp.html?utm_source=chatgpt.com)

## **10.1 انواع BGP بر اساس نوع ارتباط**

BGP دو نوع اصلی ارتباط دارد:

### **eBGP (External BGP)**

برای ارتباط بین Routerهایی استفاده می‌شود که در ASهای متفاوت قرار دارند.

مثال:

```
AS 100                  AS 200
+------+                +------+
| R1   |------ eBGP ----| R2   |
+------+                +------+
```

کاربرد:

- اتصال ISPها به یکدیگر.
- ارتباط شرکت با ISP.
- ارتباط بین دو سازمان مستقل.

### **iBGP (Internal BGP)**

برای توزیع اطلاعات BGP درون یک AS استفاده می‌شود.

```
          AS 100
     +---------------+
     |               |
   Router A ------ Router B
       \             /
        \           /
         Router C

            iBGP
```

کاربرد:

- انتقال Routeهای BGP بین Routerهای داخلی.
- هماهنگ کردن تصمیم‌گیری‌های BGP در یک AS.

**تفاوت مهم:**

| eBGP                     | iBGP                           |
| ------------------------ | ------------------------------ |
| بین دو AS                | داخل یک AS                     |
| ASN متفاوت               | ASN یکسان                      |
| تبادل Route بین Domainها | توزیع Routeهای BGP داخل Domain |
| معمولاً TTL پیش‌فرض 1    | معمولاً TTL پیش‌فرض 255        |

نکته: TTL قابل تنظیم است و این مقادیر، مقادیر پیش‌فرض رایج هستند.

## **10.2 Prefix Sharing در BGP**

Prefix Sharing یعنی یک AS، Prefixهای قابل دسترسی خود را به ASهای دیگر اعلام کند.

مثال:

فرض کن AS100 مالک Prefix زیر است:

`203.0.113.0/24`

این AS آن را به AS200 اعلام می‌کند.

```
AS100
  |
  | Advertise 203.0.113.0/24
  v
AS200
  |
  v
AS300
```

در نتیجه ASهای دیگر می‌توانند یاد بگیرند که برای رسیدن به این Prefix از چه مسیری استفاده کنند.

**نکته:** BGP لزوماً کل Routing Table داخلی یک AS را به دیگران نمی‌دهد؛ بلکه Prefixهایی را که اجازه Advertise شدن دارند اعلام می‌کند.

## **10.3 Defining Policy در BGP**

یکی از مهم‌ترین ویژگی‌های BGP امکان تعریف Policy است.

هر AS می‌تواند تعیین کند:

- کدام Routeها را قبول کند.
- کدام Routeها را رد کند.
- کدام Prefixها را Advertise کند.
- کدام مسیر را ترجیح دهد.
- از کدام همسایه برای دریافت یا ارسال ترافیک استفاده کند.

مثال:

فرض کن AS100 از دو ISP سرویس می‌گیرد:

```
             ISP A
               |
               |
            AS100
               |
               |
             ISP B
```

مدیر شبکه می‌تواند تعیین کند:

- ترافیک خروجی ترجیحاً از ISP A عبور کند.
- Prefixهای خاصی فقط به ISP B اعلام شوند.
- مسیرهای دریافتی از ISP A دارای Local Preference بالاتری باشند.

**جمع‌بندی:**

BGP دو کار بسیار مهم انجام می‌دهد:

1. Prefix Sharing: اطلاع‌رسانی درباره شبکه‌های قابل دسترس.
2. Defining Policy: کنترل اینکه کدام مسیرها پذیرفته، ترجیح داده یا اعلام شوند.

# **11. چرا BGP از TCP استفاده می‌کند؟**

BGP از پروتکل TCP با پورت شماره **179** استفاده می‌کند.

دلیل اصلی این انتخاب، نیاز BGP به یک ارتباط قابل اطمینان برای تبادل اطلاعات Routing است.

## **مزایای TCP برای BGP**

| قابلیت              | توضیح                        |
| ------------------- | ---------------------------- |
| Reliable Connection | اطمینان از تحویل داده‌ها     |
| Ordered Delivery    | دریافت اطلاعات به ترتیب صحیح |
| Error Detection     | تشخیص خطا در انتقال          |
| Retransmission      | ارسال مجدد Segmentهای گم‌شده |
| Flow Control        | کنترل سرعت ارسال اطلاعات     |

### **Reliable Connection چیست؟**

TCP تضمین می‌کند که داده‌ها به‌صورت قابل اطمینان به مقصد برسند.

برای مثال، اگر یک پیام BGP در شبکه گم شود، TCP آن را مجدداً ارسال می‌کند.

در نتیجه BGP مجبور نیست خودش مکانیزم مستقلی برای تشخیص گم شدن و ارسال مجدد پیام‌ها طراحی کند.

### **Keepalive چیست؟**

BGP برای بررسی زنده بودن ارتباط همسایه‌ها از پیام‌های Keepalive استفاده می‌کند.

به‌صورت معمول:

- پیام Keepalive هر 60 ثانیه ارسال می‌شود.
- Hold Timer معمولاً 180 ثانیه است.
- اگر در زمان Hold Timer هیچ پیام معتبر BGP دریافت نشود، همسایه Down در نظر گرفته می‌شود.

این مقادیر قابل تنظیم هستند.

**تفاوت مهم:** TCP Keepalive و BGP Keepalive دو مفهوم متفاوت‌اند. BGP Keepalive یک پیام در لایه کاربرد BGP است، نه همان مکانیزم TCP Keepalive.

**خلاصه ارتباط BGP**

**Application Layer**

BGP

**Transport Layer**

TCP / Port 179

**Network Layer**

IP

# **12. BGP Operations**

BGP برای ایجاد ارتباط با همسایه‌ها از یک ماشین حالت (Finite State Machine) استفاده می‌کند.

شش حالت اصلی BGP عبارت‌اند از:

1. Idle
2. Connect
3. Active
4. OpenSent
5. OpenConfirm
6. Established

## **نمودار BGP FSM**

\#chatgpt-mermaid-\_r_pa\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_pa\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_pa\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_pa\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_pa\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_pa\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_pa\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_pa\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_pa\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_pa\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_pa\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pa\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pa\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_pa\_ p{margin:0;}#chatgpt-mermaid-\_r_pa\_ defs [id$="-barbEnd"]{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pa\_ g.stateGroup text{fill:rgb(31, 78, 148);stroke:none;font-size:10px;}#chatgpt-mermaid-\_r_pa\_ g.stateGroup text{fill:rgb(237, 237, 237);stroke:none;font-size:10px;}#chatgpt-mermaid-\_r_pa\_ g.stateGroup .state-title{font-weight:bolder;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ g.stateGroup rect{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_pa\_ g.stateGroup line{stroke:rgb(175, 175, 175);stroke-width:1;}#chatgpt-mermaid-\_r_pa\_ .transition{stroke:rgb(175, 175, 175);stroke-width:1;fill:none;}#chatgpt-mermaid-\_r_pa\_ .stateGroup .composit{fill:transparent;border-bottom:1px;}#chatgpt-mermaid-\_r_pa\_ .stateGroup .alt-composit{fill:#e0e0e0;border-bottom:1px;}#chatgpt-mermaid-\_r_pa\_ .state-note{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_pa\_ .state-note text{fill:rgb(237, 237, 237);stroke:none;font-size:10px;}#chatgpt-mermaid-\_r_pa\_ .stateLabel .box{stroke:none;stroke-width:0;fill:rgb(9, 23, 44);opacity:0.5;}#chatgpt-mermaid-\_r_pa\_ .edgeLabel .label rect{fill:rgb(9, 23, 44);opacity:0.5;}#chatgpt-mermaid-\_r_pa\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_pa\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_pa\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_pa\_ .edgeLabel .label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ .label div .edgeLabel{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ .stateLabel text{fill:rgb(237, 237, 237);font-size:10px;font-weight:bold;}#chatgpt-mermaid-\_r_pa\_ .node circle.state-start{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pa\_ .node .fork-join{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pa\_ .node circle.state-end{fill:rgb(31, 78, 148);stroke:transparent;stroke-width:1.5;}#chatgpt-mermaid-\_r_pa\_ .end-state-inner{fill:transparent;stroke-width:1.5;}#chatgpt-mermaid-\_r_pa\_ .node rect{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_pa\_ .node polygon{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_pa\_ [id$="-barbEnd"]{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pa\_ .statediagram-cluster rect{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_pa\_ .cluster-label,#chatgpt-mermaid-\_r_pa\_ .nodeLabel{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ .statediagram-cluster rect.outer{rx:5px;ry:5px;}#chatgpt-mermaid-\_r_pa\_ .statediagram-state .divider{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_pa\_ .statediagram-state .title-state{rx:5px;ry:5px;}#chatgpt-mermaid-\_r_pa\_ .statediagram-cluster.statediagram-cluster .inner{fill:transparent;}#chatgpt-mermaid-\_r_pa\_ .statediagram-cluster.statediagram-cluster-alt .inner{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_pa\_ .statediagram-cluster .inner{rx:0;ry:0;}#chatgpt-mermaid-\_r_pa\_ .statediagram-state rect.basic{rx:5px;ry:5px;}#chatgpt-mermaid-\_r_pa\_ .statediagram-state rect.divider{stroke-dasharray:10,10;fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_pa\_ .note-edge{stroke-dasharray:5;}#chatgpt-mermaid-\_r_pa\_ .statediagram-note rect{fill:rgb(48, 48, 48);stroke:rgb(58, 132, 63);stroke-width:1px;rx:0;ry:0;}#chatgpt-mermaid-\_r_pa\_ .statediagram-note rect{fill:rgb(48, 48, 48);stroke:rgb(58, 132, 63);stroke-width:1px;rx:0;ry:0;}#chatgpt-mermaid-\_r_pa\_ .statediagram-note text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ .statediagram-note .nodeLabel{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ .statediagram .edgeLabel{color:red;}#chatgpt-mermaid-\_r_pa\_ [id$="-dependencyStart"],#chatgpt-mermaid-\_r_pa\_ [id$="-dependencyEnd"]{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);stroke-width:1;}#chatgpt-mermaid-\_r_pa\_ .statediagramTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].statediagram-cluster rect{fill:rgb(9, 23, 44);stroke:url(#chatgpt-mermaid-\_r_pa\_-gradient);stroke-width:1;}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].statediagram-cluster rect.outer{rx:5px;ry:5px;filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pa\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_pa\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_pa\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_pa\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_pa\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pa\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_pa\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pa\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}IdleConnectOpenSentActiveOpenConfirmEstablishedStart BGPTCP Connection SuccessTCP FailureRetry TCPStopOPEN AcceptedKEEPALIVE ReceivedError or Hold Timer ExpiredOPEN ErrorError

## **توضیح حالت‌ها**

| State       | توضیح                                              |
| ----------- | -------------------------------------------------- |
| Idle        | BGP در حالت اولیه است و منتظر شروع فرآیند می‌ماند. |
| Connect     | تلاش برای برقراری اتصال TCP انجام می‌شود.          |
| Active      | تلاش مجدد برای برقراری اتصال TCP انجام می‌شود.     |
| OpenSent    | پیام OPEN ارسال شده و منتظر OPEN طرف مقابل است.    |
| OpenConfirm | پیام OPEN پذیرفته شده و منتظر Keepalive است.       |
| Established | ارتباط برقرار است و تبادل Route انجام می‌شود.      |

## **فرآیند کامل BGP Operations**

\#chatgpt-mermaid-\_r_pb\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_pb\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_pb\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_pb\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_pb\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_pb\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_pb\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_pb\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_pb\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_pb\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pb\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pb\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_pb\_ p{margin:0;}#chatgpt-mermaid-\_r_pb\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_pb\_ .label text,#chatgpt-mermaid-\_r_pb\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ .node rect,#chatgpt-mermaid-\_r_pb\_ .node circle,#chatgpt-mermaid-\_r_pb\_ .node ellipse,#chatgpt-mermaid-\_r_pb\_ .node polygon,#chatgpt-mermaid-\_r_pb\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .rough-node .label text,#chatgpt-mermaid-\_r_pb\_ .node .label text,#chatgpt-mermaid-\_r_pb\_ .image-shape .label,#chatgpt-mermaid-\_r_pb\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_pb\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .rough-node .label,#chatgpt-mermaid-\_r_pb\_ .node .label,#chatgpt-mermaid-\_r_pb\_ .image-shape .label,#chatgpt-mermaid-\_r_pb\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_pb\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_pb\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pb\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pb\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_pb\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_pb\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_pb\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_pb\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_pb\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_pb\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_pb\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_pb\_ .icon-shape,#chatgpt-mermaid-\_r_pb\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_pb\_ .icon-shape p,#chatgpt-mermaid-\_r_pb\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_pb\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_pb\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_pb\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_pb\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_pb\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_pb\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_pb\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_pb\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_pb\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pb\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_pb\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_pb\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_pb\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_pb\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_pb\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_pb\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .node rect,#chatgpt-mermaid-\_r_pb\_ .node circle,#chatgpt-mermaid-\_r_pb\_ .node ellipse,#chatgpt-mermaid-\_r_pb\_ .node polygon,#chatgpt-mermaid-\_r_pb\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_pb\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_pb\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_pb\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_pb\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_pb\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Start BGPEstablish TCP ConnectionPort 179Exchange OPEN MessagesValidate ASN and ParametersExchange KEEPALIVEBGP EstablishedExchange UPDATE MessagesProcess Routes and AttributesSelect Best PathInstall Route / Advertise RouteMonitor Session

## **چهار نوع پیام اصلی BGP**

| Message      | وظیفه                                   |
| ------------ | --------------------------------------- |
| OPEN         | شروع ارتباط و معرفی پارامترهای BGP      |
| UPDATE       | اعلام Route جدید یا Withdraw کردن Route |
| KEEPALIVE    | حفظ ارتباط و تأیید زنده بودن همسایه     |
| NOTIFICATION | اعلام خطا و معمولاً خاتمه Session       |

**نکته:** بعد از Established، پیام UPDATE برای تبادل اطلاعات مسیریابی استفاده می‌شود. BGP به‌صورت دوره‌ای کل Routing Table را ارسال نمی‌کند؛ تغییرات را با UPDATE منتقل می‌کند.

# **13. BGP Filtering**

BGP Filtering یعنی کنترل Routeهایی که دریافت یا ارسال می‌شوند.

هدف اصلی این کار افزایش امنیت، کنترل Routing Policy و جلوگیری از انتشار Routeهای نامعتبر است.

دو دسته اصلی Filtering از نظر جهت اعمال وجود دارد:

## **13.1 Inbound Filtering**

کنترل Routeهایی که از Neighbor دریافت می‌کنیم.

مثال:

```
ISP
 |
 | Advertised Routes
 v
[Inbound Filter]
 |
 v
Our BGP Router
```

فرض کن ISP هزار Prefix به ما اعلام می‌کند، اما ما فقط به Prefixهای مشخصی نیاز داریم.

با Inbound Filtering می‌توانیم:

- Prefixهای غیرمجاز را Reject کنیم.
- Prefixهای موردنظر را Accept کنیم.
- Attributeهای Route را تغییر دهیم.

## **13.2 Outbound Filtering**

کنترل Routeهایی که به Neighbor اعلام می‌کنیم.

```
Our BGP Router
 |
 v
[Outbound Filter]
 |
 | Advertised Routes
 v
ISP
```

مثلاً نمی‌خواهیم Prefixهای داخلی و خصوصی خود را به ISP اعلام کنیم.

با Outbound Filtering می‌توانیم تعیین کنیم چه Prefixهایی اجازه Advertise شدن داشته باشند.

## **مقایسه**

| Inbound                        | Outbound                        |
| ------------------------------ | ------------------------------- |
| کنترل Routeهای دریافتی         | کنترل Routeهای ارسالی           |
| قبل از استفاده از Route        | قبل از Advertise کردن Route     |
| جلوگیری از پذیرش Route نامعتبر | جلوگیری از انتشار Route نامعتبر |
| ورودی به AS                    | خروجی از AS                     |

### **ابزارهای رایج BGP Filtering**

- Prefix List
- AS-PATH Access List
- Route Map
- Community-based Filtering

**نکته امنیتی:** فیلترینگ Prefix برای جلوگیری از Route Hijacking و اشتباه در Advertise کردن Prefixها اهمیت زیادی دارد.

# **14. BGP Attributes**

BGP برای انتخاب بهترین مسیر از اطلاعاتی به نام Attribute استفاده می‌کند.

هر Route در BGP علاوه بر Prefix، تعدادی Attribute دارد.

مثلاً:

```
Prefix: 203.0.113.0/24

AS_PATH: 100 200 300
LOCAL_PREF: 200
MED: 50
NEXT_HOP: 10.0.0.1
```

این اطلاعات به BGP کمک می‌کنند تا بهترین مسیر را انتخاب کند.

## **14.1 دسته‌بندی BGP Attributes**

چهار دسته اصلی وجود دارد:

| دسته                     | مفهوم                                                             |
| ------------------------ | ----------------------------------------------------------------- |
| Well-known Mandatory     | باید توسط همه BGP پیاده‌سازی‌ها شناخته شود و در Route موجود باشد. |
| Well-known Discretionary | باید شناخته شود، اما وجود آن در Route الزامی نیست.                |
| Optional Transitive      | اختیاری است و می‌تواند بین ASها منتقل شود.                        |
| Optional Non-transitive  | اختیاری است و معمولاً به AS بعدی منتقل نمی‌شود.                   |

## **14.2 Attributeهای مهم**

| Attribute        | دسته                     | کاربرد                                  |
| ---------------- | ------------------------ | --------------------------------------- |
| ORIGIN           | Well-known Mandatory     | مشخص کردن منشأ Route                    |
| AS_PATH          | Well-known Mandatory     | مشخص کردن ASهای عبورکرده                |
| NEXT_HOP         | Well-known Mandatory     | تعیین Next-hop                          |
| LOCAL_PREF       | Well-known Discretionary | انتخاب مسیر خروجی درون AS               |
| ATOMIC_AGGREGATE | Well-known Discretionary | علامت‌گذاری اطلاعات Aggregation         |
| MED              | Optional Non-transitive  | پیشنهاد مسیر ورودی به AS مجاور          |
| COMMUNITY        | Optional Transitive      | گروه‌بندی Routeها برای Policy           |
| AGGREGATOR       | Optional Transitive      | مشخص کردن AS و Router تجمیع‌کننده Route |

## **14.3 چند Attribute بسیار مهم**

### **AS_PATH**

لیستی از ASهایی است که Route از آن‌ها عبور کرده است.

مثال:

```
AS100 → AS200 → AS300
```

اگر یک AS شماره خودش را در AS_PATH مشاهده کند، معمولاً Route را Reject می‌کند تا از Routing Loop جلوگیری شود.

### **LOCAL_PREF**

برای انتخاب مسیر خروجی در داخل یک AS استفاده می‌شود.

- مقدار بالاتر = اولویت بیشتر.
- بین BGP Routerهای یک AS توزیع می‌شود.
- معمولاً به همسایه‌های eBGP ارسال نمی‌شود.

مثال:

| ISP   | Local Preference |
| ----- | ---------------- |
| ISP A | 200              |
| ISP B | 100              |

مسیر ISP A ترجیح داده می‌شود.

### **NEXT_HOP**

آدرس IP مربوط به Router بعدی است که برای رسیدن به Prefix باید بسته به سمت آن ارسال شود.

اگر Next-hop قابل دسترسی نباشد، BGP نمی‌تواند از آن Route برای Forwarding استفاده کند.

### **ORIGIN**

نشان می‌دهد Route از چه نوع منبعی وارد BGP شده است.

سه مقدار شناخته‌شده:

| مقدار      | مفهوم                                                                |
| ---------- | -------------------------------------------------------------------- |
| IGP        | Route با دستور Network وارد BGP شده است.                             |
| EGP        | Route از EGP قدیمی یاد گرفته شده است.                                |
| Incomplete | منشأ Route مشخص نیست یا از روش‌هایی مثل Redistribution وارد شده است. |

ترتیب ترجیح ORIGIN:

`IGP > EGP > Incomplete`

### **COMMUNITY**

Community به مدیر شبکه اجازه می‌دهد Routeها را بر اساس یک برچسب گروه‌بندی کند.

مثلاً:

```
Community: 65000:100
```

می‌توان Policy تعریف کرد که تمام Routeهای دارای این Community:

- Local Preference مشخصی بگیرند.
- به همسایه خاصی Advertise نشوند.
- یا در دسته مشخصی از Routeها قرار بگیرند.

# **15. MED و IGP؛ تفاوت و کاربرد**

این دو مفهوم در BGP بسیار مهم هستند، مخصوصاً برای درک Hot Potato Routing.

## **15.1 MED چیست؟**

**MED = Multi-Exit Discriminator**

MED یک Attribute است که یک AS به AS همسایه اعلام می‌کند تا به آن پیشنهاد دهد ترافیک ورودی از کدام نقطه ورود به AS ترجیح داده شود.

به زبان ساده:

AS100 به AS200 می‌گوید:

«اگر قصد داری ترافیک را وارد شبکه من کنی، بهتر است از این ورودی استفاده کنی.»

مثال:

[PPT - Interdomain Routing PowerPoint Presentation, free download - ID:3517369](https://images.openai.com/static-rsc-4/dBEbgVhS_2c6eoqJlPtSnmC6UCnUJVZ5v0ceEZpmW0cYq806QLbYxKNOAjgPbprt5o0pwG_0fr6IfPbsHhg8msuqF6peAAgOXiV8A264hxWDE8-eWxvL1DpBz8AfpE6WqVSxIw7oyp_s6o6aQg-rXUt4SWW3PFpQLdwWot8DKOs?purpose=inline)

[slideserve.com](https://www.slideserve.com/garren/interdomain-routing?utm_source=chatgpt.com)

فرض کن AS100 دو نقطه اتصال به AS200 دارد:

| مسیر    | MED |
| ------- | --- |
| Entry A | 50  |
| Entry B | 150 |

در شرایط قابل مقایسه، MED کمتر ترجیح داده می‌شود.

پس AS200 مسیر Entry A را ترجیح می‌دهد.

**نکات MED:**

- MED کمتر بهتر است.
- معمولاً به AS همسایه اعلام می‌شود.
- معمولاً در مقایسه مسیرهایی که از یک AS همسایه دریافت شده‌اند استفاده می‌شود.
- MED یک پیشنهاد است، نه یک دستور اجباری.
- رفتار مقایسه MED می‌تواند با تنظیمات BGP تغییر کند.

## **15.2 IGP چیست؟**

در این بحث، منظور از IGP خود پروتکل‌هایی مانند OSPF یا IS-IS است.

اما در فرآیند انتخاب مسیر BGP، منظور از IGP Metric معمولاً هزینه رسیدن به BGP Next-hop در داخل AS خودمان است.

مثال:

```
                  Exit A
                    |
                    | Cost = 10
                    |
Router X -----------+
    |
    | Cost = 30
    |
    +------------- Exit B
```

اگر دو Route از نظر مراحل قبلی انتخاب BGP برابر باشند، Router می‌تواند مسیر دارای کمترین هزینه داخلی تا Next-hop را ترجیح دهد.

مثلاً:

| خروجی  | IGP Cost |
| ------ | -------- |
| Exit A | 10       |
| Exit B | 30       |

در این حالت Exit A انتخاب می‌شود.

**نکته مهم:** IGP Metric به‌تنهایی همیشه معیار انتخاب مسیر BGP نیست. در ترتیب رایج انتخاب مسیر BGP، ابتدا Attributeهای مهم‌تری مانند Weight و Local Preference و AS_PATH بررسی می‌شوند و در مراحل بعد، در شرایط مناسب، هزینه IGP تا Next-hop بررسی می‌شود.

## **15.3 تفاوت MED و IGP**

| MED                                          | IGP Metric                                        |
| -------------------------------------------- | ------------------------------------------------- |
| پیشنهاد AS مجاور                             | هزینه داخلی AS خودمان                             |
| روی ورودی ترافیک به AS همسایه تأثیر می‌گذارد | روی انتخاب Exit Point در AS خودمان تأثیر می‌گذارد |
| مقدار کمتر بهتر است                          | مقدار کمتر بهتر است                               |
| BGP Attribute                                | Metric پروتکل داخلی                               |

**یک راه ساده برای به خاطر سپردن**

**MED**

به همسایه می‌گوید از کدام در وارد شبکه من شو.

**IGP Metric**

به Router خودم می‌گوید کدام خروجی داخلی به من نزدیک‌تر است.

# **16. Hot Potato Routing چیست؟**

یکی از مفاهیم مهم در BGP، الگوریتم تصمیم‌گیری Hot Potato Routing است.

**تعریف:**

Hot Potato Routing یعنی یک AS تلاش کند ترافیک خروجی خود را در سریع‌ترین زمان ممکن از شبکه خودش خارج کند و به AS بعدی تحویل دهد.

در این روش، AS به هزینه‌های داخلی AS مقصد یا AS همسایه توجه نمی‌کند؛ بلکه سعی می‌کند از نزدیک‌ترین نقطه خروجی خودش استفاده کند.

## **16.1 مثال عملی**

فرض کن AS100 می‌خواهد بسته‌ای را به مقصدی در AS300 ارسال کند.

AS100 دو اتصال به AS200 دارد:

[PPT - Border Gateway Protocol (BGP) PowerPoint Presentation, free download - ID:3617173](https://images.openai.com/static-rsc-4/AhwhC8y5IYl32Xfda2cwbZQqBxbNp3Su1kN1OiEpfjfGnnfw5A4nOGX-DdmjOg7Iy5t4_ks4UP-iVIyg5Lrv9hYv1RmrkwYcLz-xEqB6-g5ZiDKu8D_i9jb9e54paKM2l57yW5L-TOI_GYRoKe9D9YnZJh9zYmIv2nqbTZ5Xjpg?purpose=inline)

[slideserve.com](https://www.slideserve.com/dale/border-gateway-protocol-bgp-powerpoint-ppt-presentation?utm_source=chatgpt.com)

```
                    AS200
                  /       \
                 /         \
             Exit A       Exit B
                |             |
             Cost=10       Cost=50
                |             |
                +---- AS100 --+
                       |
                       |
                    Internal
                    Router
```

Router داخلی AS100 برای رسیدن به:

- Exit A هزینه 10 دارد.
- Exit B هزینه 50 دارد.

بنابراین Exit A را انتخاب می‌کند.

چرا؟

چون از دید AS100، رساندن ترافیک به Exit A ارزان‌تر و سریع‌تر است.

بعد از رسیدن بسته به Exit A، ترافیک به AS200 تحویل داده می‌شود.

## **16.2 چرا به هزینه‌های داخلی AS200 توجه نمی‌شود؟**

فرض کن شرایط این‌گونه باشد:

| معیار                     | Exit A | Exit B |
| ------------------------- | ------ | ------ |
| هزینه داخلی AS100         | 10     | 50     |
| هزینه داخلی AS200 تا مقصد | 100    | 5      |

اگر AS100 از Hot Potato Routing استفاده کند:

- Exit A را انتخاب می‌کند.
- حتی اگر AS200 از Exit B بتواند با هزینه داخلی کمتری به مقصد برسد.

دلیل:

AS100 فقط هزینه رسیدن خودش به نقطه خروج را بررسی می‌کند و معمولاً اطلاعات کامل از هزینه‌های داخلی AS200 ندارد.

در واقع AS100 می‌خواهد ترافیک را هرچه زودتر از شبکه خودش خارج کند.

**مفهوم کلیدی Hot Potato**

# **کمترین IGP Cost**

یعنی نزدیک‌ترین خروجی از دید AS خودمان، نه لزوماً بهترین مسیر از دید کل اینترنت.

## **16.3 Hot Potato در مقابل Cold Potato**

| Hot Potato                       | Cold Potato                                  |
| -------------------------------- | -------------------------------------------- |
| خروج سریع ترافیک از AS خودمان    | نگهداری ترافیک در شبکه خودمان برای مدت بیشتر |
| ترجیح نزدیک‌ترین Exit            | انتخاب Exit با توجه به مسیر کلی مناسب‌تر     |
| کاهش هزینه داخلی AS              | کنترل بیشتر روی مسیر و کیفیت انتقال          |
| ممکن است هزینه AS بعدی بیشتر شود | ممکن است هزینه AS خودمان بیشتر شود           |

**نکته:** Cold Potato معمولاً با استفاده از اطلاعاتی مانند هزینه و کیفیت مسیرهای بین‌المللی و توافقات شبکه‌ای انجام می‌شود؛ صرفاً معکوس کردن IGP Metric نیست.

# **17. ترتیب انتخاب بهترین مسیر در BGP**

برای مرور بهتر، این بخش را هم داشته باش؛ چون Attributeهایی که بررسی کردیم در انتخاب Best Path نقش دارند.

ترتیب رایج انتخاب مسیر در بسیاری از پیاده‌سازی‌های BGP، به‌خصوص Cisco، به‌صورت زیر است:

| اولویت | Attribute / معیار      | ترجیح                        |
| ------ | ---------------------- | ---------------------------- |
| 1      | Weight                 | بالاتر                       |
| 2      | LOCAL_PREF             | بالاتر                       |
| 3      | Locally Originated     | مسیر محلی                    |
| 4      | AS_PATH                | کوتاه‌تر                     |
| 5      | ORIGIN                 | IGP بهتر از EGP و Incomplete |
| 6      | MED                    | کمتر                         |
| 7      | eBGP over iBGP         | eBGP                         |
| 8      | IGP Metric to NEXT_HOP | کمتر                         |
| 9      | سایر Tie-breakerها     | طبق پیاده‌سازی               |

این ترتیب یک ترتیب رایج و ساده‌شده است و جزئیاتی مانند شرایط مقایسه MED، قابلیت دسترسی Next-hop، تنظیمات Router و Tie-breakerهای نهایی نیز اهمیت دارند.

**سه نکته بسیار مهم:**

- Local Preference بالاتر، مسیر خروجی مطلوب‌تر را مشخص می‌کند.
- MED کمتر، به همسایه پیشنهاد می‌دهد از کدام ورودی استفاده کند.
- IGP Metric کمتر، در شرایط مناسب باعث انتخاب نزدیک‌ترین خروجی داخلی می‌شود.

# **18. جمع‌بندی نهایی؛ مرور سریع شب امتحان**

این جدول مهم‌ترین مفاهیم کل جزوه را در یک نگاه جمع‌بندی می‌کند.

| مفهوم              | نکته کلیدی                               |
| ------------------ | ---------------------------------------- |
| Link State         | شناخت توپولوژی و اجرای Dijkstra          |
| Distance Vector    | یادگیری فاصله از همسایه                  |
| Path Vector        | نگهداری مسیر ASها                        |
| AS                 | مجموعه شبکه‌های تحت مدیریت و Policy واحد |
| IGP                | Routing داخل AS                          |
| EGP                | Routing بین ASها                         |
| BGP                | پروتکل اصلی Inter-AS Routing             |
| eBGP               | ارتباط بین ASهای مختلف                   |
| iBGP               | توزیع Route داخل یک AS                   |
| CIDR               | آدرس‌دهی بدون محدودیت Class              |
| NSF                | سازمان حمایت‌کننده از NSFNET             |
| NSFNET             | Backbone تاریخی اینترنت                  |
| CDN                | تحویل محتوا از سرورهای نزدیک             |
| TCP 179            | انتقال قابل اطمینان پیام‌های BGP         |
| Keepalive          | بررسی زنده بودن Session                  |
| Prefix Sharing     | اعلام شبکه‌های قابل دسترس                |
| Defining Policy    | کنترل پذیرش و انتشار مسیر                |
| Inbound Filtering  | کنترل Route دریافتی                      |
| Outbound Filtering | کنترل Route ارسالی                       |
| AS_PATH            | مسیر عبور از ASها                        |
| LOCAL_PREF         | اولویت مسیر خروجی                        |
| MED                | پیشنهاد نقطه ورود به AS                  |
| IGP Metric         | هزینه داخلی رسیدن به Next-hop            |
| Hot Potato         | خروج ترافیک از نزدیک‌ترین Exit           |

## **نقشه ارتباط مفاهیم**

\#chatgpt-mermaid-\_r_q8\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_q8\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_q8\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_q8\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_q8\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_q8\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_q8\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_q8\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_q8\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_q8\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_q8\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_q8\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_q8\_ p{margin:0;}#chatgpt-mermaid-\_r_q8\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_q8\_ .label text,#chatgpt-mermaid-\_r_q8\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ .node rect,#chatgpt-mermaid-\_r_q8\_ .node circle,#chatgpt-mermaid-\_r_q8\_ .node ellipse,#chatgpt-mermaid-\_r_q8\_ .node polygon,#chatgpt-mermaid-\_r_q8\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .rough-node .label text,#chatgpt-mermaid-\_r_q8\_ .node .label text,#chatgpt-mermaid-\_r_q8\_ .image-shape .label,#chatgpt-mermaid-\_r_q8\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_q8\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .rough-node .label,#chatgpt-mermaid-\_r_q8\_ .node .label,#chatgpt-mermaid-\_r_q8\_ .image-shape .label,#chatgpt-mermaid-\_r_q8\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_q8\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_q8\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_q8\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_q8\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_q8\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_q8\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_q8\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_q8\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_q8\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_q8\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_q8\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_q8\_ .icon-shape,#chatgpt-mermaid-\_r_q8\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_q8\_ .icon-shape p,#chatgpt-mermaid-\_r_q8\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_q8\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_q8\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_q8\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_q8\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_q8\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_q8\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_q8\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_q8\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_q8\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_q8\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_q8\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_q8\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_q8\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_q8\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_q8\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_q8\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .node rect,#chatgpt-mermaid-\_r_q8\_ .node circle,#chatgpt-mermaid-\_r_q8\_ .node ellipse,#chatgpt-mermaid-\_r_q8\_ .node polygon,#chatgpt-mermaid-\_r_q8\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_q8\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_q8\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_q8\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_q8\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_q8\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Internet RoutingRouting AlgorithmsAutonomous SystemsLink StateDistance VectorPath VectorIGPEGP / BGPOSPF / IS-IS / RIPeBGPiBGPBGP AttributesAS_PATHLOCAL_PREFMEDNEXT_HOPIGP MetricBGP OperationsBGP FilteringInboundOutboundHot Potato / Entry PolicyNearest Exit Selection

## **19. نکات طلایی برای مصاحبه و امتحان**

1. چرا اینترنت به AS تقسیم شده است؟ برای افزایش Scalability، استقلال مدیریتی و امکان اعمال Routing Policy.
2. چرا BGP از Path Vector استفاده می‌کند؟ برای انتقال مسیر ASها و جلوگیری از Loop بین ASها.
3. چرا BGP از TCP استفاده می‌کند؟ برای ارتباط قابل اطمینان، مرتب و دارای مکانیزم Retransmission.
4. تفاوت eBGP و iBGP چیست؟ اولی بین ASها و دومی داخل AS است.
5. تفاوت Local Preference و MED چیست؟ Local Preference انتخاب خروجی خودمان را کنترل می‌کند، MED ورودی پیشنهادی به همسایه را.
6. Hot Potato چیست؟ انتخاب نزدیک‌ترین نقطه خروج از شبکه خودمان.
7. CIDR چه مشکلی را حل کرد؟ محدودیت Classful Addressing و هدررفت IP.
8. تفاوت IGP و EGP چیست؟ محدوده مسیریابی آن‌ها.
9. تفاوت Inbound و Outbound Filtering چیست؟ کنترل Routeهای دریافتی در برابر Routeهای ارسالی.
10. چرا BGP مهم است؟ چون امکان مسیریابی مقیاس‌پذیر و مبتنی بر Policy بین شبکه‌های مستقل اینترنت را فراهم می‌کند.

**مهم‌ترین ارتباط مفهومی که باید به خاطر بسپاری:**

BGP فقط یک پروتکل پیدا کردن مسیر نیست؛ بلکه پروتکلی برای تبادل اطلاعات دسترسی به شبکه‌ها و اجرای سیاست‌های مسیریابی بین سازمان‌ها و ISPهای مستقل است. همین ویژگی باعث شده اینترنت امروزی بتواند به شکل توزیع‌شده فعالیت کند.