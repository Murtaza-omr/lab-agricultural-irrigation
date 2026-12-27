# LAB 41 — مختبر الهندسة الزراعية وهندسة الري | Agricultural & Irrigation Engineering Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — حسابات حقيقية في المتصفح، ثنائي اللغة عربي RTL/إنجليزي، مع مساعد صابونة AI ولوحة تحكم بـ18 مؤشراً حياً.

An interactive university lab in **MURTAZA ENGINEERING & TECHNOLOGY LABS** — real in-browser calculations, bilingual Arabic RTL/English, with Sabouna AI assistant and an 18-indicator live dashboard.

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-agricultural-irrigation/
- 📦 المستودع Repository: https://github.com/Murtaza-omr/lab-agricultural-irrigation
- 🏛️ المنصة الموحدة Unified labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

> ⚠ تعليمي فقط: ليس تصميم ري نهائياً ولا جدولة ري ميدانية ولا تصميم صرف/مضخة للإنشاء ولا مطابقة أي كود. النماذج المبسّطة/التجريبية موسومة صراحة وحدودها موثقة داخل كل قسم.
> ⚠ Educational only: not final irrigation design, not field irrigation scheduling, not drainage/pump construction design, and not compliance with any code. Simplified/empirical models are explicitly labelled with limits documented in each section.

## الوحدات | Modules

1. **التبخر-نتح المرجعي FAO-56** — Penman–Monteith كاملة: Ra/Rso/Rns/Rnl وΔ وγ وes/ea/VPD، وتقدير Rs من ساعات السطوع Ångström موسوم عند غياب القياس.
2. **احتياج المحصول والغسيل** — Kc بمراحل نمو خطية، ETc، مطر فعّال، NIR/GIR، متطلب غسيل LR=ECw/(5·ECe−ECw)، أحجام m³/ha/day وللحقل.
3. **موازنة ماء التربة** — TAW/RAW من FC/WP وعمق جذور، عمق وفاصل ري، محاكاة يومية (سيناريو ثابت موسوم) مع Ks وتصريف عميق وأيام ري.
4. **الري بالتنقيط** — q=q0(h/h0)^x، فقد Hazen–Williams بمعامل Christiansen F، انتظام EU/CU من قياسات مدخلة، معدل إضافة وزمن تشغيل.
5. **الرش والمحور المركزي** — تصريف فوهة Cd، معدل ترسيب، CU علب تجميع، انجراف تجريبي موسوم k·u، زمن دورة محور، تحذير جريان سطحي.
6. **المضخة والأنبوب والطاقة** — فقد Hazen–Williams، TDH بمكوناته، قدرة وطاقة وكلفة، تحجيم شمسي مبسّط موسوم kWp.
7. **الصرف والملوحة والغلة** — تباعد Hooghoudt مبسّط موسوم بعمق مكافئ مدخل، كسر غسيل LF وEC صرف، استجابة FAO Ky وإنتاجية ماء kg/m³.
8. **CSV طقس يومي صارم** — ترويسة دقيقة `date,Tmax,Tmin,RH,wind,Rs,rain`، تحقق صارم من التواريخ والقيم، سلسلة ET0 يومية ومجاميع وجدول ورسم. العيّنة الافتراضية اصطناعية موسومة.

تصدير CSV/JSON من لوحة التحكم بوحدات ومصدر بيانات موسوم وتحصين ضد حقن الصيغ. القيم عند الفتح أمثلة تعليمية موسومة. رسم canvas حي لكل وحدة، سجل أحداث، ومساعد صابونة AI يجيب محلياً من البيانات الحية والأسئلة العامة عبر نقطة صابونة (بلا حقل مفتاح API أبداً).

**Modules (English):** (1) Full FAO-56 Penman–Monteith ET0 with Ra/Rso/Rns/Rnl, Δ, γ, es/ea/VPD and labelled Ångström Rs estimation from sunshine when unmeasured. (2) Staged linear Kc, ETc, effective rain, NIR/GIR, leaching LR=ECw/(5·ECe−ECw), m³/ha/day and field volumes. (3) Soil-water TAW/RAW from FC/WP and root depth, irrigation depth/interval, daily simulation (labelled constant scenario) with Ks, deep percolation and irrigation days. (4) Drip q=q0(h/h0)^x, Hazen–Williams friction with Christiansen F, EU/CU from entered measurements, application rate and runtime. (5) Sprinkler/centre pivot: Cd nozzle flow, application rate, catch-can CU, labelled empirical drift k·u, pivot revolution time, runoff warning. (6) Pump/pipe/energy: Hazen–Williams friction, TDH components, power/energy/cost, labelled simplified solar kWp sizing. (7) Drainage/salinity/yield: labelled simplified Hooghoudt spacing with entered equivalent depth, leaching fraction and drainage EC, FAO Ky response and water productivity kg/m³. (8) Strict daily-weather CSV with exact header `date,Tmax,Tmin,RH,wind,Rs,rain`, strict date/value validation, daily ET0 series, totals, table and chart; bundled sample is labelled synthetic. CSV/JSON export with units, labelled data source and formula-injection hardening; values on open are labelled educational examples; live canvas chart per module, event log, and Sabouna AI answering locally from live data with general questions via the Sabouna endpoint (never an API-key field).

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة. / Open the live preview link.
2. غيّر أي قيمة في الأقسام الثمانية — اللوحة (18 مؤشراً) والرسوم تتحدث فوراً. القيم عند الفتح أمثلة تعليمية موسومة. / Change any value in the eight sections — the 18-indicator dashboard and charts update instantly. Values on open are labelled educational examples.
3. الصق CSV طقس يومي بالترويسة الدقيقة أو ارفع ملفاً (≤1MB) لحساب سلسلة ET0، أو استعد العيّنة الاصطناعية الموسومة. / Paste daily-weather CSV with the exact header or upload a file (≤1MB) for the ET0 series, or restore the labelled synthetic sample.
4. بدّل اللغة بزر English/العربية، وصدّر CSV/JSON من أعلى اللوحة، واسأل صابونة AI (الكرة الحمراء). / Switch language, export CSV/JSON from the dashboard, and ask Sabouna AI (red ball).

## التواصل | Contact

Instagram: [@hd34](https://instagram.com/hd34) · Phone/WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — MURTAZA ENGINEERING & TECHNOLOGY LABS
