# IC-3267 — مراجعة شاملة لـ PaymentOperation قبل التطبيق

التاريخ: 2026-12-17. **تحليل فقط: لم يتغيّر أي كود على D:.**

## ما الذي راجعته

- **الـ mockup** كاملاً: `bulk-invoice-payment-v3 1.html`، 1050 سطراً.
- **نص التاسك** كاملاً: 42 سطراً.
- **الكود الحالي على D:**
  - النماذج الأربعة.
  - الـ DTOs الستة.
  - الـ Controller.
  - الـ Helper.
  - الخدمة.
  - `InvoiceService.UpdatePaymentStatusesAsync`.
- **Finance 26.1211.3136 ومكتبات Organization:** من الكود المفكوك، والتقرير البحثي السابق، وتحقق جديد من صيغة سعر الصرف في `JournalEntryService.ResolveRateToLocalAsync`.
- **Commerce:** خدمات المشتريات، وإشعارات الدائن، و`DocumentConfiguration`، و`ActivityService`.

**ملاحظة مهمة:** الـ migration لم يُنشأ بعد، لأن `add-migration` توقف بسبب تحذير NU1903. لذلك أي تعديل على الجداول الآن لا يكلّف شيئاً.

---

## 0. الخلاصة وجدول القرارات

كل قرار له رقم. تستطيع أن ترد مثلاً: «Q5=أ، Q6=أ، والباقي كما اقترحت».

| # | الموضوع | اقتراحي | البديل |
|---|---|---|---|
| Q1 | اتجاه الرأس | enum جديد `PaymentOperationDirection { Incoming = 1, Outgoing = 2, Both = 3 }`، يُخزَّن، وتستعمله الواجهة للفلترة ولجلب المستندات | لا يوجد بديل جيد (القسم 3) |
| Q2 | اتجاه المجموعة | `FinancialPaymentDirection` (قيمتان)، **يُخزَّن** | — |
| Q3 | الحالة | enum جديد `PaymentOperationStatus` بتسع قيم. المستعمل الآن `Posted` و`Reversed` فقط | — |
| Q4 | العكس Reverse | ننفذه الآن، مع `ReversalDate` و`ReversalReason`. يؤجَّل `ReversalReasonId` | — |
| Q5 | القيود اليومية JE والدفعات المقدمة DP | **أ:** لا نجلبها، ونرفضها إن أُرسلت (التاسك يستبعدها صراحة) | **ب:** نجلبها صفوفاً معطّلة مع السبب، بلا استعلام إضافي |
| Q6 | `PaymentGatewayId` في طرق دفع الموظف | **أ:** العمود يبقى، والحقل اختياري في الطلب، ونتحقق منه إن أُرسل | **ب:** إلزامي كما هو الآن |
| Q7 | تعديل سعر الصرف المحلي من الموظف | نستقبل السعر، ونرفضه برسالة واضحة إن خالف السعر المحاسبي، لأن Finance لا يقبل سعراً مخصصاً | نتجاهل الحقل، وهذا يخالف نص التاسك |
| Q8 | رسوم البنك | نخزّن `BankCharges` و`ChargeBearer` في الطريقة، بلا ترحيل محاسبي الآن | نرفض أي رسوم أكبر من صفر حتى يدعمها Finance |
| Q9 | نوع «من يتحمّل الرسوم» | enum جديد `BankChargeBearer { Company = 1, BusinessPartner = 2 }` | `bool` |
| Q10 | الخصم النقدي | أعمدة `DiscountAmount` في السطر والمجموعة للجاهزية. الطلب نفسه غير مدعوم الآن، لأن شروط الخصم غير موجودة في النظام | نؤجّل الأعمدة |
| Q11 | فرق سعر الصرف | يُحسب في استجابة المعاينة فقط، بلا عمود | عمود مخزَّن |
| Q12 | سعر النظام | عمود `SystemExchangeRate` في المجموعة، من مصدر الأسعار | لا نخزّنه |
| Q13 | المبلغ الذي طلبه الموظف للمستند | عمود `RequestedAmount` في السطر (الفارغ يعني Auto) | لا نخزّنه |
| Q14 | تفصيل تخصيص الفاتورة | أعمدة `DiscountAmount` و`CreditAmount` و`CashAmount` في السطر، وإعادة تسمية `AllocatedAmount` في المجموعة إلى `CashAmount` | — |
| Q15 | الدائن المرتبط بفاتورة | `LinkedDocumentIds` في DTO المستندات فقط، والتخصيص «المرتبط أولاً» في الـ Helper | عمود |
| Q16 | `OpenItemId`، `InstallmentNumber`، الفهارس P10 وP20 | لا نضيفها. P10 مضمون بطريقة البناء، والباقي مؤجل | — |
| Q17 | طول `ReferenceNumber` | بلا طول في قاعدة البيانات (نمط المؤلف)، ونتحقق من ≤100 في الـ Helper | `[MaxLength(100)]` |
| Q18 | أسماء الـ endpoints | `open-documents` و`preview` و`{id}/reverse` و`payment-accounts`، ويبقى `AddPaymentOperation` | أسماء أخرى (القسم 20) |
| Q19 | `IsSelectable` و`StatusReason` | نبقيهما لأن الـ mockup يعرض الصفوف المعطّلة، مع تسمية أوضح اختيارية: `UnavailableReason` | نرسل الصالح فقط |
| Q20 | endpoint الإعدادات (D11) | نلغيه | — |
| Q21 | endpoint الحسابات (D10) | نضيفه، مع إعادة التحقق في الخلفية | نؤجله |
| Q22 | سجل التدقيق (D3) | نكتب `Activity` عند الحفظ وعند العكس، كما يفعل المؤلف في `CartServices` | نؤجله |
| Q23 | حالة دفع فاتورة الشراء | دالة صغيرة في `PurchaseInvoiceService`، مثل دالة `InvoiceService` | — |
| Q24 | ثغرة D15 لشركة التوكن | طبّقتَها بسطرك. نزيد عليها: توكن العميل يرى `Incoming` وفواتير البيع فقط | — |

---

## 1. ملاحظة جوهرية من نص التاسك قبل كل شيء

السطر 10 من التاسك:

> the mockup is a visual reference, not a required source of business rules

معناه: **الـ mockup مرجع للشكل والوظائف، والقواعد من نص التاسك.** حيث يتعارضان، يُقدَّم التاسك.

### نقاط التعارض التي وجدتها

| الموضوع | الـ mockup | التاسك | ما نفعله |
|---|---|---|---|
| القيود اليومية والدفعات المقدمة | تظهر في لوحة إعداد تجريبية. JE غير مفعّل افتراضياً، وDP معطّل | السطر 25: «Journal entries and down-payment documents are out of scope» | Q5 |
| المجموعات الفارغة في Both | يبني كل اتجاه × كل عملة، حتى الفارغ (`paymentGroupKeys`، الأسطر 462–471) | السطر 19: «do not create empty groups for other currencies» | لا نبني مجموعة فارغة أبداً |
| سعر النظام | حقل قابل للتعديل | السطر 21: «The system-currency rate is preview-only» | للعرض فقط |
| المستندات غير المرحّلة | تظهر صفاً معطّلاً «Not posted» | السطر 25: «only posted documents … can be selected» | نعرض فقط ما وصل إلى المحاسبة |
| لوحة أنواع المستندات | checkboxes تجريبية | السطر 25: «Do not add or change a document-type configuration feature» | لا نبني إعداداً |

**عن إعدادات أنواع المستندات:** بحثت عن إعداد موجود. `DocumentConfiguration` جدول مفتاح/قيمة لكل نوع مستند، ومفاتيحه الحالية لا تتعلق بالدفع (`CommerceFinancePostingEnabled` و`AllowedFileTypes` وغيرها). إذن لا يوجد إعداد يفعّل أو يعطّل أنواع الدفع. لذلك الأنواع في الإصدار الأول ثابتة في الكود: الفواتير، وإشعارات الدائن، والدفعات غير المخصّصة.

---

## 2. جرد كامل لوظائف الـ mockup، ومن ينفّذ كلاً منها

**معنى الأعمدة:**
- **الواجهة:** الواجهة تكفي وحدها، بلا endpoint.
- **موجود:** endpoint موجود في النظام.
- **جديد:** endpoint نضيفه نحن.
- **مؤجل:** نؤجله.

| # | الوظيفة في الـ mockup | ما تحتاجه الواجهة | المصدر |
|---|---|---|---|
| 1 | التبويبات: الموظف، العميل، السجل | — | الواجهة |
| 2 | Direction (ثلاثة خيارات) | قيم `PaymentOperationDirection` | الواجهة (enum) |
| 3 | البحث عن الشريك بالاسم أو الرمز | قائمة الشركات، مفلترة بالنوع حسب الاتجاه | موجود: Companies |
| 4 | التواريخ الثلاثة: إلزامية، والافتراضي اليوم | — | الواجهة، والخلفية تملأ اليوم إن جاءت فارغة |
| 5 | «Currency for on-account only» | قائمة العملات | موجود: Currencies. تُرسل الواجهة العملة في الطريقة |
| 6 | جدول المستندات | المستندات المفتوحة للشريك والاتجاه | **جديد بالاسم**، والموجود اليوم `documents` (القسم 20) |
| 7 | الأعمدة: رقم المستند/القسط، الاتجاه، النوع، الاستحقاق، الحالة، الرصيد المفتوح، الخصم النقدي، «Amount to apply / use» | حقول DTO المستندات (القسم 21) | القسط والخصم غير موجودين في النظام، فيرجعان فارغين |
| 8 | الصفوف المعطّلة مع شارة الحالة | `IsSelectable` + السبب | من الخلفية |
| 9 | «Select linked invoice first» | `LinkedDocumentIds` | من الخلفية، والواجهة تطبّق القاعدة، والخلفية تعيد التحقق |
| 10 | Select eligible / Select all / Clear selection | — | الواجهة، بالاعتماد على `IsSelectable` |
| 11 | لوحة «document-type configuration» | — | تخفيها الواجهة (القسم 1)، والخلفية تقرّر الأنواع |
| 12 | ملخص التحديد (المجموع لكل اتجاه·عملة) | — | الواجهة، من قائمة المستندات |
| 13 | إضافة وحذف طرق الدفع | — | الواجهة |
| 14 | نوع الطريقة: تحويل، نقد، بطاقة | `FinancialPaymentMethod` بلا `Check` | الواجهة (enum)، والخلفية ترفض Check |
| 15 | «Direction / currency group» لكل طريقة | `Direction` و`CurrencyId` في طلب الطريقة | من الخلفية: حقل `Direction` جديد في طلب الطريقة |
| 16 | «Account · default determined» | الحسابات الصالحة لكل طريقة | **جديد:** `payment-accounts` (Q21) |
| 17 | حقول التحويل: تاريخ التحويل، المرجع، رسوم البنك، من يتحمّلها | حقول الطريقة | من الخلفية: `TransferDate` موجود، و`BankCharges` و`ChargeBearer` جديدان |
| 18 | مرجع النقد/البطاقة | `ReferenceNumber` | موجود |
| 19 | «Fill remaining split amounts» و«Match payment amount in methods» | المبلغ المطلوب لكل مجموعة | الواجهة، بحساب بسيط من أرقام المعاينة. لا endpoint |
| 20 | المرجع (100 حرف)، والملاحظات | `ReferenceNumber` و`Notes` | موجود |
| 21 | المرفقات (pdf/png/jpg، حتى 10MB) | رفع الملفات بعد الحفظ | موجود: Storage `upload-assets` مع `AssetRelatedObject.PaymentOperation` |
| 22 | بطاقة «Allocation and currency summary» لكل مجموعة (12 سطراً) | أرقام المجموعة | من الخلفية: استجابة المعاينة (القسم 6) |
| 23 | سعر محلي قابل للتعديل | — | من الخلفية: نرفضه إن خالف (Q7) |
| 24 | سعر نظام قابل للتعديل | — | للعرض فقط (Q12) |
| 25 | رسائل التحقق | — | من الخلفية: استثناءات المؤلف، أول خطأ (D1 مؤجل) |
| 26 | نافذة Review: لكل فاتورة خصم/دائن/نقد، والدائن المستعمل، والطرق، وon-account، وفرق FX | التفصيل لكل سطر | من الخلفية: استجابة المعاينة بعد Q13–Q14 |
| 27 | «Confirm and post» | الحفظ والترحيل، وإرجاع رقم العملية | موجود: `AddPaymentOperation` |
| 28 | تبويب العميل والدفع الإلكتروني | — | **مؤجل** (D18) |
| 29 | تبويب السجل: القائمة، والحالة، والاتجاه، ومبالغ المجموعات | — | موجود: GET القائمة، بعد إضافة `Status` والاتجاه الجديد |
| 30 | زر Reverse | — | **جديد:** `{id}/reverse` (القسم 8) |
| 31 | Audit trail | قراءة الأنشطة | موجود: Activities، ونكتب الأنشطة نحن (Q22) |

**النتيجة:** تحتاج الواجهة **endpointين جديدين فقط**، هما العكس والحسابات، بالإضافة إلى تعديل الأربعة الموجودة. كل الباقي إما في الواجهة وحدها أو في endpoints موجودة في النظام.

---

## 3. الاتجاه: الرأس والمجموعة

### 3.1 ما الذي يتغير في الـ mockup مع كل اختيار

**في الكود:** `activeDirections()` تعطي `['sales']` أو `['purchase']` أو الاثنين.

**Incoming:**
- مستندات البيع فقط: فواتير العميل، وإشعاراته الدائنة، ومقبوضاته غير المخصّصة.
- المجموعات كلها «Incoming · عملة».
- الطرق تختار من مجموعات Incoming.

**Outgoing:**
- مستندات الشراء فقط: فواتير المورّد، وإشعاراته، ومدفوعاته غير المخصّصة.
- المجموعات «Outgoing · عملة».

**Both:**
- الجدول يعرض الجهتين معاً، مع عمود Direction لكل صف.
- المجموعات منفصلة لكل جهة، ولا صافي بينهما.
- يظهر تلميح: «Incoming and outgoing allocations are kept separate in one operation; they are not netted».
- عند المراجعة (السطور 729–739): كل جهة يجب أن تحتوي مستنداً أو مبلغ دفع.

### 3.2 الرأس: enum جديد (قرارك، وأوافقه)

```csharp
public enum PaymentOperationDirection { Incoming = 1, Outgoing = 2, Both = 3 }
```

- **الأرقام 1 و2** نفس أرقام `FinancialPaymentDirection`. لذلك تحويل الاتجاه المفرد آمن ومباشر، بلا جدول تحويل.
- **يُخزَّن في الرأس** ويُفلتر به (`[AllowFilter]`)، والواجهة ترسله إلى جلب المستندات.

### 3.3 القرار D-A: لماذا لا يصلح `CompanyType`

`CompanyType { Customer, Vendor, Both }` يصف **دور الشريك**، لا **اتجاه المال**. استعماله للاتجاه خلط بين مفهومين:
- **قد يختلف الاتجاه عن الدور:** شريك من نوع Both قد ندفع له عملية Incoming فقط. لو خزّنّا `CompanyType` لقرأنا «Customer» على عملية لشريك هو أصلاً Both. المعنى يتشوش.
- **الفلترة ستضلل:** فلترة السجل بـ «Customer» تعني «مقبوضات»، لكنها قد تُفهم «عمليات شركاء من نوع عميل».
- **الأرقام لا تتطابق:** أرقام `CompanyType` لا توافق 1 و2 في `FinancialPaymentDirection`، فكل تحويل يحتاج جدولاً، وهذا مصدر أخطاء.
- **سنستعمل `CompanyType` في مكانه الصحيح:** للتحقق من الشريك.
  - Incoming يتطلب Customer أو Both.
  - Outgoing يتطلب Vendor أو Both.
  - Both يتطلب Both، كما يقول التاسك: «a partner who is valid on both sides».

**النتيجة:** enum جديد بقيم الـ mockup الثلاث، وهذا ليس ترقيعاً ولا تكراراً.

### 3.4 المجموعة: هل يكفي `FinancialPaymentDirection`؟ نعم، ويُخزَّن

**يكفي، لأن:**
- **التاسك يجعل لكل مجموعة اتجاهاً واحداً:** «keyed by direction and document currency»، و«Never net … across directions».
- **Both ليس مجموعة.** هو مجموعات Incoming ومجموعات Outgoing داخل عملية واحدة. ونص التاسك: «it creates a linked incoming payment and outgoing payment under one operation identifier».
- **نفس enum الذي يستعمله Finance:**
  - يمر كما هو إلى `FinancialPaymentDto.Direction` لكل دفعة في المجموعة.
  - يحدد جهة البنود المفتوحة: Incoming ← `Receivable`، Outgoing ← `Payable`.
  - لا تحويل ولا enum إضافي.

**يُخزَّن ولا يكفي في الـ DTO، لأن:**
- **عملية Both:** الرأس يقول Both، فلا يُعرف منه اتجاه كل مجموعة.
- **مجموعة on-account بلا أسطر:** لا يمكن استنتاج اتجاهها من نوع المستندات.
- **الطرق:** اتجاه الدفعة محفوظ في Finance، وقراءته تعني استعلاماً إضافياً لكل عملية.
- **إذن هو مفتاح المجموعة وليس تكراراً.** للمؤلف مثال قريب في commit حديث: «Add header WarehouseId to documents and cart»، حيث الحقل في الرأس والأسطر معاً.

### 3.5 ماذا قصدت بعبارة «المجموعة ليس فيها اتجاه»

أنت محق: لكل مجموعة اتجاه واحد من اثنين، ولا توجد مجموعة Both.

قصدي أن **جدول** `PaymentOperationGroup` الحالي على D: ليس فيه عمود `Direction` أصلاً، بل `CurrencyId` فقط. لذلك في عملية Both:
- لا يمكن التمييز بين مجموعة «Incoming · EUR» ومجموعة «Outgoing · EUR».
- والدالة `GetGroup` الحالية مفتاحها العملة فقط، فستدمج المجموعتين في واحدة، وهذا ممنوع.

الحل: P9 (عمود `Direction`) + مفتاح `(Direction, CurrencyId)`.

### 3.6 القواعد التي ستُكتب، بدوال واضحة الأسماء

| القاعدة | المصدر | الدالة المقترحة |
|---|---|---|
| نوع الشريك يناسب الاتجاه | التاسك، السطر 13 | داخل `ValidateRequest`، بعد قراءة الشركة |
| نوع كل مستند يناسب اتجاه العملية | التاسك، السطر 25 | `ValidateRequest` |
| اتجاه الطريقة: في العملية المفردة = اتجاه الرأس، وفي Both إلزامي | الـ mockup، العمود «Direction / currency group» | `ValidateRequest` |
| اكتمال Both: كل جهة فيها فاتورة مسدَّدة أو مبلغ on-account موجب، والدائن وحده لا يكفي | التاسك، السطر 15 | `ValidateBothDirections(groups)` |
| لا صافي بين الجهتين: مجموعات منفصلة، وتسوية منفصلة لكل مجموعة | التاسك، السطران 13 و17 | بالبناء، في `GetGroup` |

---

## 4. دعم Outgoing: ما يعمل، وما يعطي رسالة خطأ

| العنصر | Finance | Commerce | الحكم |
|---|---|---|---|
| دفعة صادرة لمورّد (`FinancialPayment` Outgoing) | مدعوم (حدث `PaymentSent`) | — | **يعمل.** يحتاج فقط ربط TREASURY/PaymentSent لكل طريقة، وهذا إعداد مثل الوارد |
| تسوية جهة `Payable` | مدعوم: المطالبات هي البنود الدائنة على Payable | — | **يعمل** |
| دفعة صادرة غير مخصّصة (`OutgoingPayment`، المرحلة Final) | بند مفتوح | تُقرأ من `FinancialPaymentService` | **يعمل** |
| فاتورة الشراء (`PurchaseInvoice` = 2) | تنشئ بنداً مفتوحاً **إذا رُحّلت عبر PostingEngine مع الشريك** | `PurchaseInvoiceService.CreateJournalEntryForPurchaseInvoice` (السطر 363) يرحّل عبر `JournalEntryService.Add`، بحساب مورّد مكتوب في الكود (السطر 372)، وبلا شريك، ومن endpoint يدوي فقط | **لا بيانات اليوم.** كودنا سيجلبها ويسددها تلقائياً عندما يُصلَح ترحيل المشتريات. لا نكتب رسالة خطأ للجلب: الجدول يعود فارغاً فقط |
| إشعار دائن المورّد (`VendorCreditNote` = 12) | مدعوم | `APCreditNoteService` لا يرحّل إلى Finance إطلاقاً | **غير مدعوم.** لا نجلبه، وإن أُرسل نرمي: «Vendor credit notes are not posted to accounting yet.»، مع تعليق |
| حالة دفع فاتورة الشراء بعد التسوية | — | لا دالة | **Q23:** دالة صغيرة في `PurchaseInvoiceService` |
| دفعة مقدمة للمورّد (`PurchaseAdvance`، المرحلة Interim) | مدعوم | — | مستبعدة مع DP (Q5) |
| قيد `APAdjustment` | مدعوم | — | مستبعد مع JE (Q5) |

**الخلاصة لـ Outgoing:**
- **يعمل اليوم:** الدفع on-account للمورّد بالطرق الثلاث، واستعمال المدفوعات الصادرة غير المخصّصة.
- **يعمل الكود ولا توجد بيانات بعد:** تسديد فواتير الشراء، إلى أن يُصلح ترحيل المشتريات. هذه ملاحظة لمطوّر المشتريات، لا لـ Finance.
- **يُرفض برسالة واضحة:** إشعار دائن المورّد.

---

## 5. البنية والعلاقات، وكل طرق الدفع

### 5.1 هل المخطط الذي سألت عنه دقيق؟

```
PaymentOperation                      ← عملية واحدة = شريك واحد، اتجاه الرأس (ثلاثي)، الحالة
 └─ 1..N PaymentOperationGroup        ← مجموعة لكل (Direction + CurrencyId)
      │   └─ ReconciliationId ──→ تسوية واحدة في Finance لكل مجموعة (فارغ إن لم يكن هناك ما يُسوّى)
      ├─ 0..N PaymentOperationLine    ← المستندات المختارة من هذا الاتجاه وهذه العملة
      └─ 0..N PaymentOperationMethod  ← طرق الدفع لهذه المجموعة
                └─ FinancialPaymentId ──→ دفعة Finance واحدة لكل طريقة
```

**نعم، دقيق، وثابت في الكود:**
- **دفعة لكل طريقة:** `DatabaseAdd`، السطور 388–405. حلقة على الطرق، ولكل طريقة `FinancialPaymentService.Add`، ثم `method.FinancialPaymentId = financialPayment.Id`.
- **تسوية لكل مجموعة:** السطور 417–435. لكل مجموعة طلب `PostAsync` واحد من نوع `Reconciliation`، ثم `group.ReconciliationId = result.Reconciliation.ReconciliationId`. إن لم يوجد ما يُسوّى، كدفعة on-account فقط، يبقى فارغاً.

**لماذا «دفعة لكل طريقة» هو الصحيح الوحيد:**
- `FinancialPayment` في Finance يحمل طريقة واحدة، وحساباً واحداً، وعملة واحدة، وتاريخاً واحداً.
- تحويل 9000 ونقد 2000 لا يمكن أن يكونا دفعة واحدة، لأن كل واحد منهما يذهب إلى حساب مختلف (بنك أو صندوق).

**هل هو آمن؟** نعم:
- كل الدفعات والتسويات في **transaction واحدة**: `BeginTransactionAsync` / `CommitTransactionAsync` / `RollbackTransactionAsync`، بنمط المؤلف. وFinance ينضم إلى نفس الـ transaction عبر `SafeDatabaseFacade`.
- أي فشل يُرجع كل شيء.
- مسار فشل التسوية في Finance يمسح الـ ChangeTracker، لكننا نرمي استثناءً بعده مباشرة، فيحدث الإرجاع.
- لا endpoint للحذف أو التعديل.

### 5.2 كل ما يمكن الدفع به، كما يذكره التاسك والـ mockup

| # | مصدر السداد | التاسك | الـ mockup | كائن Finance | الآن |
|---|---|---|---|---|---|
| 1 | مال جديد بتحويل بنكي | ✓ | ✓ | `FinancialPayment` لكل طريقة | ✓ |
| 2 | مال جديد نقداً | ✓ | ✓ | نفسه | ✓ |
| 3 | مال جديد ببطاقة | ✓ | ✓ | نفسه (`CreditCard`) | ✓ |
| 4 | شيك | ✗ «checks are not supported» | ✗ | — | يُرفض |
| 5 | إشعار دائن للعميل | ✓ credit memos | ✓ | بند `CustomerCreditNote` مفتوح | ✓ |
| 6 | إشعار دائن للمورّد | ✓ | ✓ (VCN) | `VendorCreditNote` | ✗، لا يُرحَّل (القسم 4) |
| 7 | دفعة غير مخصّصة سابقة | ✓ unapplied payment balances | ✓ (RCPT) | بند `IncomingPayment`/`OutgoingPayment` مفتوح، المرحلة Final | ✓ |
| 8 | الدائن المرتبط بفاتورته أولاً | ✓ linked credits | ✓ «for INV-…» | — | ✓ في تخصيص Commerce (Q15) |
| 9 | خصم نقدي | ✓ eligible cash discount | ✓ | فرق تسوية Discount | ✗، لا بيانات شروط (Q10) |
| 10 | رصيد قيد يومي دائن | ✗ out of scope | معطّل افتراضياً | بند `ARAdjustment` | ✗ (Q5). Finance يدعمه تقنياً |
| 11 | دفعة مقدمة | ✗ excluded until approved | معطّل | بند المرحلة Interim | ✗ (Q5). Finance يدعمه تقنياً، بقيد تحويل |
| 12 | الزائد on-account | ✓ | ✓ | يبقى مفتوحاً على دفعة الطريقة نفسها | ✓ |
| 13 | رسوم البنك | تُسجَّل منفصلة، ولا تُنقص التسوية | ✓ | لا حقل | تُخزَّن، بلا ترحيل (Q8) |
| 14 | دفع العميل الإلكتروني | ✓ | تبويب العميل | بوابة + دفعة | مؤجل (D18) |

### 5.3 مثال كامل مختلط، من بيانات الـ mockup

**المدخلات:**
- مجموعة Incoming · TRY.
- **الفواتير:**
  - A = 6000، استحقاقها 12-10.
  - B = 7000، استحقاقها 12-15.
- **الدائن:**
  - CN-42 = 950، مرتبط بـ A.
  - CN-51 = 400.
  - مقبوض غير مخصّص RCPT = 500.
- **الطرق:** تحويل 9000 + نقد 2000.

**ترتيب التاسك:**
1. الخصم: لا شيء.
2. الدائن المرتبط: 950 تذهب إلى A، فيبقى منها 5050.
3. الدائن الآخر حسب الاستحقاق: 400 ثم 500، تذهبان إلى A لأنها الأسبق، فيبقى منها 4150.
4. النقد حسب الاستحقاق: الصافي المستحق = 13000 − 1850 = 11150. النقد المتاح 11000:
   - 4150 تذهب إلى A، فتُغلق.
   - 6850 تذهب إلى B، فيبقى منها 150.

**النتيجة:**

| السطر | دائن | نقد | المخصَّص | المتبقي |
|---|---|---|---|---|
| A | 1850 | 4150 | 6000 | 0 |
| B | 0 | 6850 | 6850 | 150 |
| CN-42 | — | — | 950 | — |
| CN-51 | — | — | 400 | — |
| RCPT | — | — | 500 | — |

**المجموعة:**
- Amount = 11000.
- Gross = 13000.
- Credit = 1850.
- NetDue = 11150.
- Cash = 11000.
- OnAccount = 0.
- Remaining = 150.

**ما يُرسل إلى Finance، في transaction واحدة:**
1. دفعتان: تحويل 9000، ونقد 2000.
2. تسوية واحدة:
   - المطالبات: A 6000، وB 6850. المجموع 12850.
   - المُسدِّدات: CN-42 950، وCN-51 400، وRCPT 500، والتحويل 9000، والنقد 2000. المجموع 12850.
   - المجموعان متساويان.

**لو كانت الطرق 9000 + 3000:**
- النقد المطبَّق 11150، وB تُغلق.
- يبقى 850 مفتوحاً على دفعة النقد، كدفعة غير مخصّصة (on-account).
- هذا ما يقوله التاسك: «Any payment cash exceeding … is unapplied/on-account».

### 5.4 كيف يختلف عن Bulk القديم

| الموضوع | Bulk القديم (`api/Invoices/payments`) | PaymentOperation الجديد |
|---|---|---|
| الاتجاه | فواتير بيع، Incoming | Incoming وOutgoing وBoth |
| التجميع | — | مجموعة لكل اتجاه + عملة |
| المال الزائد | يُنشئ مستند **دفعة مقدمة DP** | يبقى **مفتوحاً على دفعة الطريقة** كرصيد غير مخصّص، بلا مستند DP، لأن التاسك يستبعد DP |
| الأرصدة المستعملة | DP + إشعارات الدائن | إشعارات الدائن + الدفعات غير المخصّصة (DP مستبعد) |
| الطرق | عبر `PaymentGateway` (offline) | `FinancialPaymentMethod` + `GLAccountId`، والبوابة اختيارية (Q6) |
| السجل | يُرجع `bool`، ولا سجل للعملية | مستند `PaymentOperation` برقم سلسلة ومجموعات وأسطر وطرق وروابط Finance |
| المعاينة قبل الحفظ | لا يوجد | `preview` |
| العكس | لا يوجد | `{id}/reverse` |
| رؤية التخصيص لكل فاتورة (الموضوع 5) | `bool` فقط | تفصيل خصم/دائن/نقد لكل سطر |
| الـ transaction | واحدة | واحدة |

---

## 6. الحقول: موجودة أم جديدة؟ تُخزَّن أم تُحسب؟

### 6.1 القاعدة التي أقترحها

**نخزّن فقط:**
- مدخلات المستخدم التي تُعتبر سجلاً.
- المفاتيح.
- روابط Finance.
- المجاميع التي يحتاجها السجل والقائمة دون تحميل الأسطر. هذا نمط المؤلف:
  - `Document` يخزّن `GrandTotal` و`DiscountTotal`.
  - `Reconciliation` يخزّن `TotalMatchedAmount` و`TotalVarianceAmount`.

**نحسب في الـ DTO:** كل تقدير، وكل ما يُشتق من الأسطر أو الطرق عند تحميلها.

### 6.2 جدول PaymentOperation (الرأس)

| الحقل | الحالة | المصدر والمعنى |
|---|---|---|
| `Id`, `CreateDate`, `UpdateDate`, `CreatedBy`, `UpdatedBy`, `Version` | موجود (`Entity` الأساسي للمؤلف) | — |
| `SeriesId`, `SeriesNumber` | موجود | سلسلة المؤلف، مثل `Document` و`FinancialPayment` |
| `Direction` | **يتغير نوعه** إلى `PaymentOperationDirection` | Q1 |
| `Status` | **جديد**: `PaymentOperationStatus` | Q3 |
| `DocumentDate`, `PostingDate`, `DueDate` | موجود | التاسك (السطر 27) يطلب الثلاثة. `FinancialPayment` فيه تاريخ واحد فقط، فيأخذ `PostingDate` |
| `CompanyId`, `CompanyName`, `CompanyCode` | موجود | صورة الشريك، مثل `Document`. البحث في السجل بالاسم أو الرمز |
| `Notes` [100] | موجود | تذهب إلى `FinancialPayment.Remarks` |
| `ReferenceNumber` | موجود، بلا طول | Q17 |
| `ReversalDate` | **جديد** `DateTime?` | Q4 |
| `ReversalReason` | **جديد** `string?` | Q4 |

**لا يُضاف:**
- `IdempotencyKey`: مؤجل.
- `ErrorMessage`: مؤجل.
- `ReversalReasonId`: مؤجل.
- `ReversedBy`: يغطيه `UpdatedBy`، ومعه نشاط `Activity`.
- `Source`: مشتق.
- `OnAccountCurrencyId`: هو عملة المجموعة.

### 6.3 جدول PaymentOperationGroup

| الحقل | الحالة | معنى الـ mockup | ملاحظة |
|---|---|---|---|
| `Id`, `PaymentOperationId` | موجود | — | — |
| `Direction` | **جديد** `FinancialPaymentDirection` | `groupKey(direction, …)` | Q2 |
| `CurrencyId` + `Currency` | موجود (`Guid?`) | `groupKey(…, currency)` | **اقتراح:** يصبح `Guid` إلزامياً، لأن كل مجموعة لها عملة، وهو جزء من المفتاح. الكود اليوم مليء بـ `CurrencyId!.Value` |
| `ExchangeRate` | موجود | `exchangeRates` (Rate · TRY per EUR) | **حسابه الحالي خاطئ**، انظر 13.1 |
| `SystemExchangeRate` | **جديد** | `systemRates` | Q12 |
| `Amount` | موجود | `paymentAmount` = `methodTotal` | عندنا Amount = مجموع الطرق، فشرط الـ mockup «الطرق = مبلغ الدفع» متحقق بالبناء |
| `GrossAmount` | موجود | «Selected invoice amount» | — |
| `DiscountAmount` | **جديد** | «Cash discount» | Q10 |
| `CreditAmount` | موجود | `creditApplied` | — |
| `NetDueAmount` | موجود | `netDue` | — |
| `AllocatedAmount` | موجود ← **يُعاد تسميته `CashAmount`** | `cashApplied` («Applied to invoices») | `AllocatedAmount` في السطر يعني المجموع المطبّق كله، وفي المجموعة يعني النقد فقط. نفس الاسم بمعنيين، والأفضل توحيده الآن |
| `OnAccountAmount` | موجود | `onAccount` | — |
| `RemainingAmount` | موجود | «Remaining on selected invoices» | — |
| `ReconciliationId` | موجود | — | رابط Finance |

**محسوبة في الـ DTO فقط، بلا أعمدة:**
- `LocalAmount` = Amount × ExchangeRate. هو «Local payment estimate»، وأنت وافقت.
- `SystemAmount` = Amount × SystemExchangeRate. هو «System payment estimate».
- `BankChargesAmount` = مجموع `BankCharges` في الطرق. هو «Bank charges (separate)».
  - هذا تغيير عن P13: الرسوم ليست جزءاً من التخصيص، والتاسك يقول إنها «recorded separately».
  - مكانها الطبيعي في الطريقة، والمجموع يُحسب.
- `ExchangeDifferenceAmount`: تقدير، تغيير عن P14 (Q11).

**جدولك للمطابقة مع الـ mockup، بعد التصحيح:**

| في الـ mockup | عندنا | التصحيح |
|---|---|---|
| `group.paymentAmount` | `Amount` | ✓ |
| `exchangeRates.get(group.currency)` | `ExchangeRate` | ✓ الاسم صحيح، والحساب يُصلح (13.1) |
| `systemRates.get(group.currency)` | `SystemExchangeRate` | ✓ جديد |
| `group.creditApplied` | `CreditAmount` | ✓ |
| `group.cashApplied` | `AllocatedAmount` | ← `CashAmount` |
| `group.netDue` | `NetDueAmount` | ✓ |
| `group.methodTotal` | `Amount` | ✓، نفس paymentAmount عندنا |
| `group.onAccount` | `OnAccountAmount` | ✓ |
| `group.bankCharges` | P13 | ← محسوب `BankChargesAmount`، بلا عمود |
| `group.localPayment` | يُحسب | ✓ `LocalAmount` |
| `group.exchangeDifference` | P14 | ← محسوب `ExchangeDifferenceAmount` |
| (ناقص من جدولك) «Selected invoice amount» | `GrossAmount` | ✓ |
| (ناقص) «Cash discount» | `DiscountAmount` | جديد |
| (ناقص) «Remaining on selected invoices» | `RemainingAmount` | ✓ |
| (ناقص) `systemPayment` | يُحسب | ✓ `SystemAmount` |

### 6.4 جدول PaymentOperationLine

| الحقل | الحالة | المعنى |
|---|---|---|
| `Id`, `PaymentOperationGroupId` | موجود | — |
| `DocumentType` (`BaseDocumentType`) | موجود | نوع البند المفتوح في Finance. enum موجود، نعيد استعماله |
| `DocumentId`, `DocumentNumber`, `DueDate` | موجود | صورة المستند وقت الدفع |
| `OpenAmount` | موجود | الرصيد المفتوح وقت الدفع، بعملة المستند |
| `RequestedAmount` | **جديد** `decimal?` | ما كتبه الموظف في «Amount to apply / use». الفارغ يعني Auto (Q13) |
| `DiscountAmount` | **جديد** | الخصم النقدي المطبَّق على الفاتورة (Q10) |
| `CreditAmount` | **جديد** | ما سدّده الدائن من الفاتورة |
| `CashAmount` | **جديد** | ما سدّده المال الجديد من الفاتورة |
| `AllocatedAmount` | موجود | للفاتورة: المجموع (خصم + دائن + نقد). للدائن أو الدفعة: المبلغ المستعمل منه. هو المبلغ الذي يُرسل إلى Finance |
| `RemainingAmount` | موجود | المتبقي = OpenAmount − AllocatedAmount. صورة مثل مجاميع أسطر `Document` |

**لا يُضاف:**
- `LinkedDocumentId`: في الـ DTO.
- `OpenItemId`: يُستنتج عند العكس.
- `InstallmentNumber`: لا أقساط في النظام.
- فهرس `DocumentId`: مؤجل (القسم 12 والقسم 16).

### 6.5 جدول PaymentOperationMethod

| الحقل | الحالة | المعنى |
|---|---|---|
| `Id`, `PaymentOperationGroupId` | موجود | — |
| `PaymentGatewayId` | موجود `Guid?` | Q6 |
| `FinancialPaymentMethod` | موجود | التحويل والنقد والبطاقة. enum من Finance |
| `GLAccountId` | موجود | الحساب المختار (القسم 17) |
| `Amount` | موجود | مبلغ الطريقة، ويصبح مبلغ الدفعة |
| `ReferenceNumber` | موجود | مرجع البنك أو المعالج، ويذهب إلى `FinancialPayment.ReferenceNumber` |
| `TransferDate` | موجود | التاسك: إلزامي للتحويل، والافتراضي اليوم. لا حقل له في `FinancialPayment` |
| `BankCharges` | **جديد** `[Precision(18,2)] decimal` | Q8 |
| `ChargeBearer` | **جديد** `BankChargeBearer?` | Q9. يُملأ للتحويل فقط |
| `FinancialPaymentId` | موجود | رابط Finance |

### 6.6 ما نعيد استعماله، وما هو جديد فعلاً

**نعيد استعماله:**

| النوع | العناصر |
|---|---|
| enums | `FinancialPaymentDirection`، `FinancialPaymentMethod`، `BaseDocumentType`، `OpenItemStatus`، `CompanyType` (للتحقق فقط) |
| DTOs من Finance | `OpenItemDto`، `ReconcileDocumentsItemDto`، `PostingRequestDto`، `FinancialPaymentDto` |
| مساعدات موجودة | `RemainingAmountHelper.GetOpenItemsAsync` و`CalcRemainingAmount`، `SeriesHelper`، حلقة الصفحات 200 |
| استثناءات | `CustomInvalidDataException` |
| خدمات | `ActivityService`، Storage، `GLAccountService`، `FiscalYearService.EnsurePostingDateIsOpenAsync`، `ReconciliationCorrectionService.ReverseItemAsync`، `FinancialPaymentService.CancelAsync`، `ExchangeRateService.GetRatesForMonth` |

**الجديد فقط:** ثلاثة enums: الاتجاه، والحالة، ومن يتحمّل الرسوم.

---

## 7. الحالة Status (P1)

### 7.1 ماذا يطلبون

التاسك، السطر 37:
- **الموظف:** `posted`، `failed`، `compensation_required`، `reversed`.
- **العميل:** `initiated`، `pending`، `posted`، `failed`، `cancelled`، `expired`، `posting_failed`.
- **وأيضاً:** «A record is successful only at posted; a browser redirect never changes status».

الـ mockup يعرض ثلاث حالات: «Posted (demo)»، و«Reversed (demo)»، و«Online payment initiated (demo)». والعكس متاح فقط على Posted.

### 7.2 هل يكفي enum موجود؟

| الحالة المطلوبة | `DocumentStatus` | `FinancialPaymentStatus` | `JournalEntryStatus` | `ReconciliationStatus` | `PaymentRequestStatus` |
|---|---|---|---|---|---|
| posted | ✗ (Open؟) | ✓ Posted | ✓ Posted | ≈ Completed | ≈ Success |
| reversed | ≈ Cancel | ≈ Cancelled | ✓ Reversed | ✓ Reversed | ✗ |
| failed | ✗ | ✗ | ✗ | ✗ | ✓ Failed |
| compensation_required | ✗ | ✗ | ✗ | ✗ | ✗ |
| initiated | ✗ | ✗ | ✗ | ✗ | ✗ |
| pending | ≈ PendingPayment | ✗ | ✗ | ✗ | ✗ |
| cancelled | ✓ Cancel | ✓ Cancelled | ✗ | ✗ | ✗ |
| expired | ✗ | ✗ | ✗ | ✗ | ✗ |
| posting_failed | ✗ | ✗ | ✗ | ✗ | ✗ |

**لا يغطي أي enum أكثر من أربع حالات من التسع.**

**لماذا لا يصلح التحويل (Mapping):**
- العمود واحد ويجب أن يحمل كل الحالات. التحويل إلى enum تنقصه حالات **يفقد معلومات** يطلبها التاسك بالاسم.
- إضافة قيم إلى enum في Finance أو Payment تغيّر عقد وحدة أخرى، وهذا خطر عليها.
- `Cancel` في `DocumentStatus` لا يعني «reversed»: المستند الملغى غير المستند المعكوس محاسبياً.

### 7.3 الدفاع عن enum جديد

المؤلف نفسه يعطي كل كائن رئيسي enum حالة خاصاً به:
- `DocumentStatus`
- `FinancialPaymentStatus`
- `JournalEntryStatus`
- `ReconciliationStatus`
- `OpenItemStatus`
- `PaymentRequestStatus`
- `PaymentEventStatus`

لم يعد استعمال واحد منها لغيره. `PaymentOperationStatus` يتبع نفس النمط بالضبط.

### 7.4 القيم، ومتى تُستعمل

| القيمة | تُضبط متى | الآن؟ |
|---|---|---|
| `Initiated = 1` | العميل بدأ الدفع، قبل التحويل إلى المزوّد | لاحقاً (D18) |
| `Pending = 2` | المزوّد يعالج الدفع | لاحقاً (D18) |
| `Posted = 3` | الحفظ والترحيل نجحا | **الآن**، في `DatabaseAdd` |
| `Failed = 4` | فشل يُحفظ كسجل | لاحقاً. الآن أي فشل يُرجع الـ transaction كلها فلا يُحفظ شيء، والخطأ يذهب للواجهة كاستثناء |
| `PostingFailed = 5` | المزوّد نجح والترحيل في ERP فشل | لاحقاً (D18) |
| `Cancelled = 6` | العميل ألغى | لاحقاً (D18) |
| `Expired = 7` | انتهت جلسة الدفع | لاحقاً (D18) |
| `CompensationRequired = 8` | نجح جزء خارجي لا يمكن إرجاعه آلياً | لاحقاً. الآن لا يمكن أن تحدث، لأن كل شيء في transaction واحدة على نفس قاعدة البيانات |
| `Reversed = 9` | العكس نجح | **الآن**، في endpoint العكس |

**كل القيم معالجة أو مبرّرة.** قيمتان تعملان الآن، والسبع الباقية محجوزة لمراحل محددة بالاسم، وتعليق كل قيمة يقول متى تُضبط.

---

## 8. العكس Reverse (P3–P5)

### 8.1 الـ mockup والتاسك

**في الـ mockup (السطور 822–841):**
- زر «Reverse» يظهر على العمليات Posted فقط.
- **الشرط:** إذا استُعمل رصيد on-account الناتج عن العملية لاحقاً، يرفض العكس: «Apply or reverse the on-account balance before reversing this payment».
- الأرصدة تعود كما كانت، والسجل الأصلي يبقى، والحالة تصبح Reversed، ويُحفظ `reversedAt`.
- النص: «Production must use the SAP B1 cancellation/reversal process».

**التاسك:** الحالة `reversed` للموظف.

### 8.2 ما يدعمه Finance فعلاً، وقد تحققت منه

- **`ReconciliationCorrectionService.ReverseItemAsync(reconciliationId, openItemId, reason)`:**
  - يعكس كل الأسطر النشطة التي تمس بنداً واحداً.
  - **السبب نص إلزامي.**
  - ومعه `ReverseAsync(lineId, reason)` لسطر واحد.
- **`FinancialPaymentService.CancelAsync(id, cancellationDate)`:**
  - دالة خدمة فقط، بلا endpoint.
  - تعكس قيد الدفعة.
  - **ترفض إذا كان بند الدفعة مسوّى بتسوية أخرى**، وهذا هو شرط الـ mockup نفسه، يفرضه Finance.
- **قيود العكس تأخذ تاريخ اليوم**، فيجب أن تكون فترة اليوم مفتوحة.

### 8.3 المسار، في transaction واحدة بنمط المؤلف

1. قراءة العملية مع مجموعاتها وأسطرها وطرقها (tracked)، والتحقق أن حالتها `Posted`.
2. لكل مجموعة لها `ReconciliationId`: قراءة التسوية، وهي ترجع أسطرها ومعرّفات بنودها، ثم `ReverseItemAsync` لكل بند فاتورة.
   - **لذلك لا نحتاج تخزين `OpenItemId`.**
3. لكل طريقة: `CancelAsync(FinancialPaymentId, today)`.
4. قراءة بنود الفواتير مرة واحدة، ثم تحديث حالة الدفع عند المالك.
   - **تحتاج دالة الحالة فرعاً جديداً:** Open تعني `NotPaid`.
5. ضبط `Status = Reversed` و`ReversalDate` و`ReversalReason`، ثم الحفظ، ثم Activity، ثم الـ commit.
6. أي خطأ يُرجع كل شيء.

**عدد الاستعلامات تقريباً:**
- 1 لقراءة العملية.
- 1 لكل مجموعة لقراءة التسوية.
- 1 لكل فاتورة للعكس (داخل Finance).
- 1 لكل طريقة للإلغاء (داخل Finance).
- 1 لقراءة البنود.
- 1 للحفظ.

### 8.4 الحقول

| الحقل | القرار | السبب |
|---|---|---|
| `ReversalDate` `DateTime?` | **نضيفه** | تاريخ العكس المحاسبي لعرضه في السجل. عند المؤلف: `JournalEntry.ReversalDate` و`FinancialPayment.CancellationDate`. نحن نعكس تسوية ودفعات، فهو المقابل المباشر |
| `ReversalReason` `string?` | **نضيفه** | Finance **يشترط** نص سبب لعكس التسوية. عند المؤلف: `ReconciliationLine.ReversalReason`. نحفظ النص الذي أُرسل |
| `ReversalReasonId` + `FinancialReversalReason` | **مؤجل** | لا خدمة ولا endpoint في Finance لقائمة الأسباب، فالواجهة لا تستطيع جلبها. ودوال عكس التسوية تأخذ نصاً فقط |
| `ReversedBy` | لا نضيفه | `UpdatedBy` من الأساس يُضبط على من عكس، لأن العملية لا تُعدَّل إلا بالعكس. والنشاط يسجّله أيضاً |

**سبب العكس في الطلب:** الـ mockup لا يعرض حقلاً للسبب، وFinance يشترطه. أقترح أن يكون اختيارياً في الطلب، وإن جاء فارغاً نرسل نصاً ثابتاً: «Reversal of payment operation {SeriesNumber}».

---

## 9. Idempotency: ما هي، ولماذا طلبوها (للخطة والذاكرة فقط، لا تطبيق)

**ما هي:** ضمان أن الطلب نفسه يُنفَّذ مرة واحدة فقط، مهما أُرسل.
- الواجهة ترسل مفتاحاً فريداً مع طلب الدفع.
- إذا وصل الطلب مرة ثانية بنفس المفتاح، تُرجع الخلفية نتيجة المرة الأولى ولا ترحّل من جديد.

**أين ذكروها:**
- التاسك، السطر 39: «the backend is authoritative for … provider notifications, and duplicate requests».
- التاسك، السطر 41: «a retryable flag for transient failures». إعادة المحاولة تفترض أن التكرار آمن.
- الـ mockup لا يذكرها أبداً.

**لماذا يطلبونها:**
- ضغطة مزدوجة على «Confirm and post».
- انقطاع الشبكة بعد الترحيل وقبل وصول الرد، فتعيد الواجهة المحاولة.
- إعادة المحاولة الآلية عند الأخطاء المؤقتة (retryable).
- في مسار العميل: المزوّد الإلكتروني يرسل إشعار النجاح أكثر من مرة.

**النتيجة بدونها:** دفعات مكررة في Finance، وتسوية مزدوجة.

**أين تُستعمل لاحقاً:**
1. POST الحفظ للموظف.
2. بدء دفع العميل.
3. معالج إشعارات المزوّد (D18).

**كيف ستُكتب لاحقاً:**
- عمود `IdempotencyKey` بطول 200 + فهرس فريد مفلتر لغير الفارغ، كما في `OutboxJob.IdempotencyKey` عند المؤلف في Helpdesk.
- إذا وُجد المفتاح، نُرجع العملية الموجودة.
- Finance عنده أيضاً فحص تكرار خاص به لترحيل الدفعات (`DUPLICATE_DOCUMENT`).

**الحالة:** مؤجل (D2)، ومسجّل في الذاكرة والخطة.

---

## 10. الأخطاء: D1 وErrorMessage، مؤجلان

- **الآن:** نمط المؤلف فقط. `throw new CustomInvalidDataException("…")` وأول خطأ، كما في Bulk وFinance. لا شكل استجابة جديد.
- **D1 (مؤجل):** التاسك، السطر 41، يطلب لكل خطأ رمزاً ثابتاً، والحقل أو المستند المعني، وعلامة retryable.
- **`ErrorMessage` (مؤجل):** لا حاجة له الآن، لأن أي فشل يُرجع الـ transaction فلا يُحفظ سجل فاشل. يعود مع حالات `Failed` و`PostingFailed` في المراحل اللاحقة.

---

## 11. طول ReferenceNumber (P8)

| المكان | الطول |
|---|---|
| `Document.ReferenceNumber` (المؤلف) | بلا طول |
| `FinancialPayment.ReferenceNumber` (Finance) | بلا طول |
| `JournalEntry.Ref1`، حيث ينتهي المرجع | بلا طول |
| الـ mockup | `maxlength="100"` |

**القرار الآمن:**
- لا طول في قاعدة البيانات، بنمط المؤلف، فلا تعارض مع ما يقبله Finance.
- تحقق ≤100 في `ValidateRequest`، كما نفعل مع `Notes`.

---

## 12. التفرّد P10 والفهرس P20

**P10، التفرّد مضمون بالبناء:**
- الواجهة لا ترسل مجموعات أصلاً، بل أسطراً وطرقاً.
- الخدمة تبني المجموعات في `Dictionary` مفتاحه `(Direction, CurrencyId)` عبر `GetGroup(groups, direction, currencyId)`. وجود مجموعتين لنفس المفتاح مستحيل.
- لا endpoint للتعديل، ولا طريق آخر لإنشاء مجموعة غير المعاينة.
- **النتيجة:** لا فهرس، ولا دالة تحقق إضافية، وصفر استعلامات.

**P20، فهرس `Line.DocumentId`:**
- يفيد فقط لسؤال «أي العمليات دفعت هذه الفاتورة؟» في شاشة سجل الفاتورة، وهي ليست في الـ mockup ولا في التاسك الآن.
- العكس يقرأ الأسطر عبر العملية نفسها، وEF ينشئ فهرس المفتاح الأجنبي `PaymentOperationGroupId` تلقائياً.
- **القرار:** مؤجل، ومسجّل في الذاكرة.

---

## 13. أسعار الصرف (P11)، وخطأ في الكود الحالي

### 13.1 الخطأ

**الكود الحالي** (`PaymentOperationService.cs` السطور 177–185):
```csharp
group.ExchangeRate = (await servicesContext.ExchangeRateService.GetByCurrency(group.CurrencyId!.Value)).Rate;
```

- **ما يحفظه جدول الأسعار:** عدد وحدات العملة مقابل وحدة واحدة من عملة **النظام**، وأحدث سعر بلا تاريخ.
- **صيغة Finance الرسمية** (`JournalEntryService.ResolveRateToLocalAsync`، تحققت منها): السعر إلى المحلي = سعر(المحلية) ÷ سعر(العملة)، **بآخر سعر في تاريخ الترحيل أو قبله**، والبحث حتى 12 شهراً للخلف عبر `GetRatesForMonth`.
- **النتيجة:** `ExchangeRate` عندنا معكوس، ومقابل عملة النظام لا المحلية، ولا يتبع التاريخ.
  - **مثال:** النظام USD والمحلي USD. سعر EUR المخزَّن 0.9، أي EUR مقابل كل USD.
  - الصحيح: 1 ÷ 0.9 = 1.11 USD لكل EUR.
  - نحن نخزّن 0.9.
- **الأثر:**
  - الترحيل نفسه سليم، لأن Finance يحسب سعر الدفعة بنفسه ويتجاهل أي سعر نرسله.
  - السعر المخزَّن في المجموعة وتقديرات المبلغ المحلي خاطئة.

**الإصلاح:** دالة واحدة `GetExchangeRates`:
- تستدعي `GetRatesForMonth` لشهر تاريخ الترحيل، وما قبله فقط إذا نقص سعر.
- `ExchangeRate` = سعر(المحلية) ÷ سعر(العملة)، و1 إذا كانت العملة هي المحلية.
- `SystemExchangeRate` = 1 ÷ سعر(العملة)، و1 إذا كانت العملة هي عملة النظام.
- **الاستعلامات:** واحد لكل المجموعات معاً، بدل استعلام لكل مجموعة اليوم.

### 13.2 لماذا نخزّن SystemExchangeRate

- الـ mockup يحفظه في سجل العملية: `groups: [{ …, rate, systemRate }]` (السطر 775).
- يقابل `FinancialPayment.ExchangeRateToSystem` في Finance.
- عمود واحد يكفي لعرض «System payment estimate» في السجل دون حساب جديد.
- **«preview-only»:** الخلفية تأخذه من مصدر الأسعار فقط. أي تعديل في الواجهة هو للعرض فقط، ولا يدخل أي ترحيل.

### 13.3 تعديل السعر المحلي (Q7)

**التاسك، السطر 21:** يسمح للموظف بتعديل السعر المحلي، ويقول: «use it for the payment only if the existing ERP integration accepts it … If an entered rate is unsupported or rejected, show the backend error and do not silently substitute another rate».

**Finance لا يقبل سعراً مخصصاً:** القيد يكتب دائماً سعر الجدول فوق السعر المرسل.

**إذن الصحيح حسب نص التاسك:**
- طلب المعاينة والحفظ يستقبل `ExchangeRates` اختيارياً: قائمة `{ CurrencyId, ExchangeRate }`.
- إذا اختلف سعر عن السعر المحاسبي بعد التقريب إلى 6 منازل، نرمي: «A custom exchange rate is not supported yet. The accounting rate for X on {date} is Y.»، مع تعليق.

---

## 14. الخصم النقدي ورسوم البنك: شرح

### 14.1 الخصم النقدي (DiscountAmount)

**ما هو:** خصم مقابل الدفع المبكر. مثلاً 2% إذا دُفعت الفاتورة قبل تاريخ معيّن.

**في الـ mockup:**
- بجانب الفاتورة: checkbox «2% by 2026-12-05»، يظهر فقط إذا كان تاريخ الترحيل قبل ذلك التاريخ.
- الخصم = المبلغ المختار × النسبة.
- الخصم يسدّد جزءاً من الفاتورة **بلا مال**.

**في التاسك:** «Apply an eligible cash discount first».

**في نظامنا:**
- **لا بيانات شروط خصم:** `PaymentTerm` فيه `GeneralDiscount` و`DiscountCode`، لكن لا «نسبة حتى يوم كذا».
- Finance لا يقرأ `PaymentTerm`.
- البنود المفتوحة بلا حقول خصم.

**ترحيله في Finance:**
- يمر فقط كفرق تسوية من نوع `Discount` بسطر `FullClose`، مع رمز سبب DISC-AR أو DISC-AP، وقاعدة موافقة.
- مسار `PostAsync` الذي نستعمله يدعم `PartialApplication` فقط.

**القرار (Q10):** الأعمدة للجاهزية، وقيمها صفر الآن. لا نضيف حقل طلب للخصم: لا يوجد ما تعرضه الواجهة، فتخفي الـ checkbox.

### 14.2 رسوم البنك (BankCharges) ومن يتحمّلها (ChargeBearer)

**ما هي:** رسوم يأخذها البنك على التحويل.
- **من يتحمّلها؟** في التحويلات الدولية هناك ثلاثة أعراف:
  - على المرسل (OUR).
  - على المستفيد (BEN).
  - مشتركة (SHA).
- التاسك يذكر قيمتين: الشركة أو الشريك.

**في الـ mockup:**
- لكل طريقة تحويل حقلان: «Bank charges · separate» و«Charge bearer (Company / Business partner)».
- المجموعة تعرض «Bank charges (separate)».
- النص: «Charges are not included in invoice settlement».

**في التاسك:** «bank charges must be non-negative»، و«charge bearer is either company or business partner»، و«Bank charges are recorded separately and do not reduce invoice settlement».

**المطابق في Finance (بحثت عنه بالكامل):**
- **`FinancialPayment`:** بلا حقل رسوم.
- **`VarianceType.BankCharge`، مع رمز السبب BANKFEE والمفتاح BNK (الحساب 690100):**
  - فرق تسوية يُستعمل عندما يصل مبلغ العميل ناقصاً بسبب الرسوم وتتحمّلها الشركة.
  - **هذا الفرق يُنقص الفاتورة**، والتاسك يقول إن الرسوم **لا** تُنقص التسوية. إذن هو سيناريو مختلف ولا يصلح هنا.
- **`AccountDeterminationSchemaPurpose.BankCharges = 7`:** قيمة enum فقط، بلا مخطط مزروع.
- **لا enum لمن يتحمّل الرسوم:** بحثت عن Bearer وChargeBearer في كل OrgDb وFinance.

**القرار (Q8 وQ9):**
- نخزّن `BankCharges` (≥0) و`ChargeBearer` في الطريقة. هذا هو «recorded separately».
- `ChargeBearer` يُملأ للتحويل فقط، والافتراضي `Company` كما في الـ mockup.
- **لا ترحيل محاسبي الآن.** ترحيلها يعني بناء وظيفة مالية جديدة في Commerce، والتاسك يمنع ذلك في السطر 10. أضعها ملاحظة لمطوّر Finance.
- **enum بدل bool**، لأن:
  - قيمتان باسمين واضحين أوضح من `true/false` في الواجهة والـ API.
  - يمكن إضافة «مشتركة» لاحقاً دون تغيير العمود.
  - المؤلف يستعمل enum للخيارات، مثل `FinancialPaymentMethod`، لا bool.

---

## 15. فرق سعر الصرف (ExchangeDifferenceAmount): شرح

**ما هو:** تقدير ربح أو خسارة الصرف المحقَّقة بالعملة المحلية، عند سداد مستند أجنبي بسعر يختلف عن سعر قيده.

**صيغة الـ mockup (السطور 565–567):**
- (مبالغ الفواتير × سعر قيدها)
- − (الدائن المستعمل × سعر قيده)
- − (النقد × سعر اليوم)

**مثال:** فاتورة 1200 EUR قُيّدت بسعر 35.2، أي 42,240 TRY، ودُفعت اليوم بسعر 36.5، أي 43,800 TRY. الفرق 1,560 TRY.

**في مشاريعنا:**
- Finance فيه `VarianceType.FXGain` و`FXLoss`، ورمزا السبب FXG وFXL، والمفتاحان KDG (721000 «Realized FX Gain») وKDF (720000 «Realized FX Loss»).
- **لا حساب آلي:** الترحيل فقط عبر فرق `FullClose` مع رمز سبب وقاعدة موافقة.
- **سعر القيد متاح مجاناً:** `OpenItemDto.DocumentExchangeRate`، فلا حاجة لاستعلام إضافي.

**القرار (Q11):** يُحسب في استجابة المعاينة فقط، بلا عمود:
- هو **تقدير**، والتاسك يقول: «the ERP payment service remains authoritative for posted values».
- الـ mockup لا يحفظه في سجل العملية: السطر 775 يحفظ المبلغ والسعرين فقط.
- تخزين تقدير قد يُفهم خطأً أنه قيمة مرحّلة.

**قيد معروف، أذكّر به:**
- البنود المفتوحة بالعملة المحلية فقط.
- لذلك سداد فاتورة أجنبية بسعر مختلف قد يترك متبقياً محلياً صغيراً على الفاتورة أو على الدفعة.
- هذه فجوة في Finance، وهي D8.

---

## 16. حقول السطر: شرح كل حقل مقترح

**`RequestedAmount` (P15):**
- **في الـ mockup:** حقل «Amount to apply / use»، وفارغه «Auto».
- **في التاسك:** «the selected amount for an invoice is the maximum amount of that invoice to settle and defaults to its full open balance».
- **هو نفس فكرة `Amount` لكل فاتورة في Bulk القديم.**
- **موجود اليوم:** كحقل `Line.Amount` في الطلب، لكنه غير مخزَّن.
- **لماذا نخزّنه:** يفسّر لماذا سُدّدت فاتورة بأقل مما طُلب (لم يكفِ المال)، ويحفظ قصد الموظف.
- **الملء الافتراضي:**
  - إذا كان فارغاً، الحد هو الرصيد المفتوح كاملاً.
  - إذا لم يكن فارغاً، يجب أن يكون بين 0 والرصيد المفتوح.

**`DiscountAmount` و`CreditAmount` و`CashAmount` (P16):**
- **ليست تكراراً:** `AllocatedAmount` يقول «كم سُدّد»، وهذه الثلاثة تقول «بماذا سُدّد».
- **نافذة Review في الـ mockup تعرضها لكل فاتورة:** «Discount X · Credit Y · Cash Z» (السطر 751).
- **وهي جوهر الموضوع 5** الذي تركته معلقاً: «لا أرى التخصيص لكل فاتورة».
- تُملأ للفواتير فقط، وتبقى صفراً لأسطر الدائن والدفعات.

**`LinkedDocumentId` (P17) ← `LinkedDocumentIds` في DTO المستندات:**
- **ارتباط إشعار الدائن بفاتورته في Commerce** يأتي من أسطره: `BaseDocumentType == SalesInvoice` و`BaseDocumentId`. انظر `CreditNoteService.cs` السطر 475.
- **قد يرتبط إشعار واحد بأكثر من فاتورة**، فالعمود المفرد خاطئ أصلاً.
- **يُستنتج من الإشعار في أي وقت، فلا نخزّنه.** نرجعه قائمة في DTO المستندات، من نفس قراءة الإشعارات (توسيع الأسطر)، بلا استعلام إضافي.
- **الخلفية:**
  - تخصّص الدائن المرتبط لفاتورته أولاً.
  - ترفض الدائن المرتبط إذا لم تُختر فاتورته، وهي قاعدة الـ mockup.
- **ملاحظة صادقة:**
  - Finance قد يقرن البنود داخل تسويته بترتيب مختلف.
  - لكن مبلغ كل فاتورة يصل مضبوطاً، لأننا نرسل مبلغ كل مطالبة صراحة.

**`OpenItemId` (P18): لا نخزّنه.**
- يُستنتج عند العكس من أسطر التسوية.
- تخزينه يشبه تخزين مفاتيح بحث Finance، وهذا قرارك السابق ضد `TransactionId`.

**`InstallmentNumber` (P19): لا نضيفه الآن.**
- بند Finance فيه تاريخ استحقاق واحد.
- فواتير Commerce لا أقساط فيها.
- مؤجل.

**فهرس `DocumentId` (P20):** مؤجل (القسم 12).

---

## 17. GLAccountId، وD10 (الحسابات)، وD11 (الإعدادات)

**لماذا `GLAccountId`، وهو مطلوب:**
- **التاسك، السطر 29:** «The default account comes from existing account determination. The employee may select only accounts returned as valid by existing configuration for that method and payment group; the backend revalidates the choice».
- **الـ mockup:** «Account · default determined» لكل طريقة.
- **Finance:** `FinancialPayment.GLAccountId` هو حساب الصندوق أو البنك، ويصبح `CashAccountId` في الترحيل.

**آمن:**
- Finance يرفض حسابات الشركاء.
- وعند الترحيل يشترط أن يكون الحساب:
  - نشطاً وقابلاً للترحيل.
  - غير محظور.
  - من نفس مجموعة حساب الصندوق الافتراضي، أو `IsCashAccount`.
- **الفارغ** يعني أن Finance يأخذ الحساب الافتراضي من الربط. هذا هو «default from existing account determination».

**D10، endpoint الحسابات: مطلوب، وليس خروجاً عن النمط.**
- التاسك يطلب صراحة قائمة الحسابات الصالحة **وإعادة التحقق في الخلفية**.
- **Finance لا يملك endpoint للحسابات** في هذه الحزمة. قائمة الـ controllers فيها AccountDetermination وFinancialPayment وFiscalYear وJournalEntry وOpenItem وPosting وReconciliation وSettlementReasonCode فقط. لذلك لا تستطيع الواجهة جلبها من مكان آخر هنا.
- **الحل:** دالة واحدة `GetPaymentAccountsAsync(method, currencyId)` فوق `GLAccountService.Select`.
  - الفلاتر: `IsPostingAccount`، `IsBlockedForPosting = false`، `Status = Active`.
  - للنقد: `IsCashAccount`.
  - للتحويل والبطاقة: `ReconciliationType = Bank`.
  - نفس الدالة تُستعمل للتحقق عند الحفظ.
  - هي GET بسيط فوق خدمة موجودة، مثل `GetAvailablePaymentGateways`.

**حدود D10، ملاحظة لـ Finance:**
- `GLAccountDto` لا يسمح بالفلترة بالعملة، فشرط «for that payment group» من جهة العملة غير ممكن الآن.
- لا دالة تُرجع الحساب الافتراضي لكل طريقة. الواجهة تعرض «Default (accounting)» بقيمة فارغة.

**D11، endpoint الإعدادات: نلغيه.**
- كان يعطي الواجهة تاريخ العمل، والعملة المحلية وعملة النظام، والأنواع والطرق المسموحة، وحدود المرفقات.
- **كل ذلك متاح من مكان آخر:**
  - التواريخ: الخلفية تملأ اليوم.
  - العملات: endpoint `OrganizationDetails` الموجود.
  - الأنواع والطرق: ثابتة بنص التاسك.
  - الأسعار: تأتي في المعاينة.
  - المرفقات: تخص Storage.
- ليس في الـ mockup كـ endpoint، وإضافته اختراع منا.

---

## 18. جدول «ما لا يحتاج قاعدة البيانات»، مشروحاً بنداً بنداً

| البند | المعنى | الحكم الآن |
|---|---|---|
| D1 الأخطاء المنظّمة | رمز ثابت، والحقل، والمستند، وretryable (التاسك، السطر 41) | **مؤجل**، ونمط المؤلف الآن (القسم 10) |
| D3 سجل التدقيق | لوحة «Audit trail» في الـ mockup | `Activity` موجود ويربط بـ `EntityType.PaymentOperation = 153`. نكتب نشاطاً عند الحفظ والعكس عبر `servicesContext.ActivityService.Add`، كما في `CartServices.cs:3869`. الواجهة تقرأ بالـ endpoint الموجود (Q22) |
| D10 الحسابات | القسم 17 | endpoint جديد (Q21) |
| D11 الإعدادات | القسم 17 | يُلغى (Q20) |
| D12 المرفقات | حقل Attachments في الـ mockup | `Asset` + `AssetRelatedObject.PaymentOperation` (أضفناه). الواجهة ترفع بعد الحفظ عبر Storage `upload-assets`. Storage لا يتحقق من النوع والحجم، فالتحقق (pdf/png/jpg، 10MB) في الواجهة |
| D13 Outgoing | القسمان 3 و4 | P2 + P9 + كود |
| D14 فلترة المستندات | — | الاتجاه الآن من الخلفية. العملة والتاريخ والبحث في الواجهة، فقائمة شريك واحد صغيرة. الصفحات من الخلفية لاحقاً |
| D15 قيود العميل | ثغرة شركة التوكن | **طبّقتَها بسطرك.** نضيف: توكن العميل يرى `Incoming` وفواتير البيع فقط (Q24) |
| D16 توحيد FillAmounts | — | لم يعد له معنى. الـ Helper الجديد مستقل عن Bulk، وBulk سيُستغنى عنه |
| D17 تكرار تحويل حالة الدفع | Cleared ← Paid، PartiallyCleared ← PartiallyPaid | الدالة عند المالك (Invoice، PurchaseInvoice)، **مع فرع NotPaid للعكس** |
| Source (موظف/عميل) | — | يُعرف من المسار: endpoint الموظف أو endpoint العميل الإلكتروني لاحقاً. لا عمود |
| OnAccountCurrencyId | «Currency for on-account only» | هي عملة الطريقة، فتصبح عملة المجموعة التي بلا أسطر. لا عمود |
| جلسة الدفع الإلكتروني | — | `PaymentRequests.DocumentId = PaymentOperation.Id` (موجود) |
| فحص D18 | — | `PaymentRequests.DocumnetType` من نوع `DocumentType` وليس فيه PaymentOperation. يُفحص في المرحلة الإلكترونية قبل إضافة أي قيمة |

---

## 19. مجلد الـ Enums

**سابقة عند المؤلف:** `Enums/PeojectManagment/`، بالـ namespace `ITM.Core.Organization.Database.Enums.PeojectManagment`.

**المقترح:** `Enums/PaymentOperation/`، بالـ namespace `ITM.Core.Organization.Database.Enums.PaymentOperation`، وفيه:
- `PaymentOperationDirection.cs`
- `PaymentOperationStatus.cs`
- `BankChargeBearer.cs`

**يبقى في الجذر:** `EntityType` و`AssetRelatedObject`، لأنهما مشتركان مع وحدات أخرى.

---

## 20. الـ Controller: الأسماء والـ endpoints

| الحالي | المعنى | المقترح | السبب |
|---|---|---|---|
| `GET documents` ← `GetDocuments` | المستندات المفتوحة المرحّلة للشريك والاتجاه | `GET open-documents` ← `GetOpenDocuments` | المصطلح العالمي: SAP B1 يسمّيها «Open Documents» في الدفعات، وFinance عندنا يسمّي البنود `OpenItem`. `GetPaymentDocuments` أفضل من الحالي، لكنه قد يُفهم «المستندات التي هي دفعات». القرار لك |
| `POST calculate` ← `Calculate` | حساب ومعاينة **بلا حفظ**، وهو زر «Review payment» | `POST preview` ← `PreviewPaymentOperation`، والخدمة `PreviewAsync` | هذا مصطلح المؤلف في Finance لكل حساب بلا حفظ: `PreviewAsync`، `api/Posting/preview`، `preview-variance`. أما «Payments» كما في Bulk فتوحي بالترحيل، وهذا خطأ لخطوة لا تحفظ |
| `POST` ← `AddPaymentOperation` | إنشاء العملية وترحيلها: السلسلة، والدفعات، والتسويات، وحالات الفواتير، في transaction واحدة | **يبقى**، والخدمة `PostAsync` تصبح `AddPaymentOperationAsync` | تسمية المؤلف للإنشاء: POST `api/X` ← AddX. `FinancialPaymentController` يرحّل فوراً في POST أيضاً. وإعادة تسمية الخدمة تمنع الخلط مع `PostAsync` في Finance، وتشبه `AddBulkPaymentsAsync` |
| — | العكس | `POST {id}/reverse` ← `ReversePaymentOperation` | نمط المؤلف `{id}/cancel` و`{id}/close` في `InvoicesController`، و`lines/{id}/reverse` في Finance |
| — | الحسابات الصالحة | `GET payment-accounts?financialPaymentMethod=&currencyId=` ← `GetPaymentAccounts` | القسم 17 |
| `GET` و`GET {id}` | القائمة والعملية | تبقى | — |
| — | الدفع الإلكتروني | مؤجل (D18) | — |

**هل يكفي هذا الواجهة؟** نعم، مع الـ endpoints الموجودة في النظام: الشركات، والعملات، و`OrganizationDetails`، وStorage، والأنشطة. التفصيل في القسم 2.

---

## 21. الـ DTOs: شرح كل حقل

### 21.1 PaymentOperationDto (القائمة والعملية)

يرث `EntityDto` للمؤلف: `Id` وتواريخ الإنشاء والتعديل وغيرها.

| الحقل | المعنى | ملاحظة |
|---|---|---|
| `SeriesId` | السلسلة المستعملة | من `SeriesHelper` |
| `SeriesNumber` | رقم العملية | فرز وفلترة وبحث |
| `Direction` | اتجاه الرأس | ← `PaymentOperationDirection` |
| `DocumentDate`, `PostingDate`, `DueDate` | التواريخ الثلاثة | فرز وفلترة |
| `CompanyId`, `CompanyName`, `CompanyCode` | الشريك | فلترة وبحث |
| `Notes`, `ReferenceNumber` | الملاحظة والمرجع | — |
| `PaymentOperationGroups` | المجموعات | — |
| **جديد:** `Status`, `ReversalDate`, `ReversalReason` | — | `Status` بـ `[AllowFilter]` لتبويب السجل |

### 21.2 PaymentOperationGroupDto

الحقول المخزّنة شُرحت في 6.3. يضاف إليها:
- **مخزَّنة:** `Direction`، `SystemExchangeRate`، `DiscountAmount`، و`CashAmount` بدل `AllocatedAmount`.
- **محسوبة:** `LocalAmount`، `SystemAmount`، `BankChargesAmount`، `ExchangeDifferenceAmount`.

### 21.3 PaymentOperationLineDto

الحقول شُرحت في 6.4. يضاف إليها: `RequestedAmount`، `DiscountAmount`، `CreditAmount`، `CashAmount`.

### 21.4 PaymentOperationMethodDto

الحقول شُرحت في 6.5. يضاف إليها: `BankCharges`، `ChargeBearer`.

### 21.5 PaymentOperationDocumentDto (صف في جدول المستندات)

| الحقل | المعنى | المصدر |
|---|---|---|
| `DocumentType` | نوع البند (`BaseDocumentType`) | البند المفتوح |
| `DocumentId` | معرّف المستند في Commerce أو Finance | البند المفتوح |
| `DocumentNumber` | رقمه | المستند |
| `CompanyId` | الشريك | داخلي للتحقق، ومكرر للواجهة، لكنه غير ضار |
| `DocumentDate` | تاريخ المستند | المستند |
| `DueDate` | الاستحقاق | من البند المفتوح، أو من المستند إن لم يوجد |
| `CurrencyId` | عملة المستند | المستند |
| `GrandTotal` | إجمالي المستند | المستند |
| `RemainingAmount` | **الرصيد المفتوح بعملة المستند**، وهو «Open balance» في الـ mockup | `RemainingAmountHelper.CalcRemainingAmount`، نفس اسم Bulk |
| `Status` | Open أو PartiallyCleared | البند المفتوح |
| `IsSelectable` | هل يمكن اختياره | انظر أدناه |
| `StatusReason` | لماذا لا يمكن اختياره (فارغ إذا كان ممكناً) | اقتراح تسميته `UnavailableReason` |
| **جديد:** `Direction` (`FinancialPaymentDirection`) | عمود Direction في الـ mockup، ومن أي جهة المستند في Both | جهة البند: Receivable ← Incoming |
| **جديد:** `LinkedDocumentIds` | الفواتير المرتبطة بإشعار الدائن | أسطر الإشعار |

**عن `IsSelectable` و`StatusReason`، وسؤالك عن «لماذا لا نرسل الصالح فقط»:**
- **الـ mockup يعرض المستندات غير الصالحة صفوفاً معطّلة** مع شارة الحالة: `isSelectable(row)` و`tr.disabled-row`، والشارات «Closed» و«Unavailable» و«Select linked invoice first».
- **أمثلة لأسباب عدم الصلاحية:**
  - فاتورة ملغاة في Commerce وبندها ما زال مفتوحاً في Finance.
  - فرق تسوية ينتظر الموافقة.
  - دفعة ليست مرحّلة أو ملغاة.
- **الاسم `IsSelectable` هو اسم دالة الـ mockup نفسها.**
- **نفس القاعدة تُستعمل للتحقق عند الحفظ:** `CalculateAsync` يرمي إذا كان `!document.IsSelectable`. فلا تكرار منطق.
- **Bulk القديم** كان يحسب `isStatusValid` داخلياً ويرمي عند الإرسال (`BulkPaymentsHelper.cs:104-117`)، ولم تكن عنده قائمة مستندات للواجهة.
- **«Select linked invoice first»** حالة متغيّرة حسب ما اختاره الموظف، فتحسبها الواجهة من `LinkedDocumentIds`، والخلفية تعيد التحقق.

### 21.6 PaymentOperationRequestDto (طلب المعاينة والحفظ)

| الحقل | إلزامي؟ | المعنى |
|---|---|---|
| `Direction` | ✓ | ← `PaymentOperationDirection` |
| `CompanyId` | ✓ (توكن العميل يفرض شركته) | الشريك |
| `DocumentDate`, `PostingDate`, `DueDate` | لا (الافتراضي اليوم) | التواريخ. تاريخ الترحيل يُتحقق من فترته |
| `ReferenceNumber` (≤100), `Notes` (≤100) | لا | — |
| `Lines` | لا | المستندات المختارة |
| `PaymentMethods` | لا | الطرق |
| **جديد:** `ExchangeRates` | لا | Q7 |

**`Lines[]`:**
- `DocumentType`: إلزامي، لتحديد نوع البند.
- `DocumentId`.
- `Amount`: الفارغ يعني Auto، ويُخزَّن كـ `RequestedAmount`.

**`PaymentMethods[]`:**
- `CurrencyId`: إلزامي.
- **جديد:** `Direction`، إلزامي في Both.
- `FinancialPaymentMethod`: Cash أو BankTransfer أو CreditCard.
- `PaymentGatewayId`: يصبح `Guid?` إذا وافقت على Q6.
- `GLAccountId`: اختياري.
- `Amount`: أكبر من 0.
- `ReferenceNumber`.
- `TransferDate`: للتحويل، والافتراضي اليوم.
- **جديد:** `BankCharges` (≥0).
- **جديد:** `ChargeBearer`، للتحويل.

**هل يوجد DTO مكرر؟**
- `PaymentOperationMethodDto` للإخراج، فيه `Id` و`FinancialPaymentId`.
- `PaymentOperationRequestMethodDto` للإدخال، فيه `CurrencyId` و`Direction`.
- الفصل مقصود: الطلب يحمل مدخلات المستخدم فقط، ولا يستطيع العميل إرسال مبالغ محسوبة. هذا نفس ما فعله Bulk (`BulkPaymentsDto` و`BulkPaymentMethodDto`).

---

## 22. الـ Helper والخدمة والدالة في InvoiceService

### 22.1 الـ Helper الحالي

- **`ValidateRequest`:** فحوص المدخلات:
  - الاتجاه، ورفض Outgoing مؤقتاً.
  - الشريك.
  - طول الملاحظات.
  - وجود مستند أو طريقة.
  - أنواع الأسطر الثلاثة.
  - المبالغ موجبة.
  - لا تكرار مستند.
  - عملة كل طريقة.
- **`FillAmounts`:** التخصيص داخل المجموعة:
  - الفواتير حسب الاستحقاق تأخذ المطلوب أو الرصيد كاملاً.
  - الدائن المطلوب أولاً، ثم التلقائي حتى مجموع الفواتير.
  - المجاميع.
  - النقد المستعمل = أقل قيمة بين مجموع الطرق والصافي.
  - توزيع (الدائن + النقد) على الفواتير حسب الاستحقاق.
  - المتبقي، وon-account.
- **`GetLocalAmount`:** يحوّل مبلغاً بعملة المستند إلى مبلغ البند المحلي بالنسبة. السداد الكامل يأخذ البند المحلي كاملاً.
- **`GetReconcileItems`:** يبني بنود طلب التسوية لـ Finance:
  - المطالبات هي الفواتير، ثم الدائن، ثم دفعات الطرق بالقدر اللازم فقط، بالمبالغ المحلية.
  - يقص الزائد ليتساوى الطرفان كما يشترط Finance.
  - يُرجع قائمة فارغة إذا لم يكن هناك ما يُسوّى.

**ما سيتغير** (في كود جديد، مستقل عن `BulkPaymentsHelper` كما طلبت):
- `ValidateRequest` يتوسع للاتجاهات ولحقول الطريقة الجديدة، والمرجع ≤100.
- `ValidatePaymentGateway` و`GetFinancialPaymentMethod`: **نسخة خاصة بنا** مستوحاة من دالتي Bulk.
- `ValidateBothDirections` جديد.
- `FillAmounts` يُعاد كتابته بترتيب التاسك (خصم = 0، ثم المرتبط، ثم الدائن الآخر حسب الاستحقاق، ثم النقد حسب الاستحقاق)، ويملأ التفصيل.
- `GetReconcileItems` يعمل للجهتين: المطالبات فواتير بيع أو شراء.
- `GetExchangeRates` جديد (القسم 13).

### 22.2 الخدمة الحالية

| الدالة | ماذا تفعل |
|---|---|
| `InitialDbSet` | توكن العميل يقرأ عملياته فقط |
| `GetDocumentsAsync(companyId)` | يقرأ البنود المفتوحة للشريك بالصفحات (Receivable، Open/PartiallyCleared، 3 أنواع)، ثم يثريها |
| `GetDocumentsAsync(openItems)` (خاصة) | يقرأ الفواتير والإشعارات والدفعات بالمعرّفات، بالصفحات، ويحسب الصلاحية والسبب. 3 استعلامات مهما كان العدد |
| `CalculateAsync` | تحقق، الشركة، البنود للأسطر، الإثراء، المجموعات بالعملة، الطرق مع البوابات، التخصيص، السعر، ثم الرأس |
| `PostAsync` | المعاينة ثم `Add` |
| `GetGroup`, `GetByIdsQueryPayload`, `GetDocument` | مساعدات |
| `DatabaseSelect` / `DatabaseGetById` | القراءة بنمط المؤلف |
| `DatabaseAdd` | transaction: السلسلة، دفعة لكل طريقة، إعادة قراءة البنود، تسوية لكل مجموعة، حالات الفواتير، الحفظ، الـ commit |

**بعد التعديل:**
- `GetOpenDocumentsAsync(companyId, direction)`: الجهتان، وفواتير الشراء، والدفعات الصادرة.
- `PreviewAsync`.
- `AddPaymentOperationAsync`.
- `ReverseAsync`.
- `GetPaymentAccountsAsync`.
- `DatabaseAdd`: يضيف الحالة، واتجاه كل مجموعة، وحالات فواتير الشراء، والنشاط.

**الاستعلامات في المعاينة، تقريباً، ثابتة مهما كان عدد المستندات:**

| الاستعلام | العدد |
|---|---|
| الشركة | 1 |
| البنود (بالصفحات) | 1 |
| فواتير البيع | 1 |
| الإشعارات مع أسطرها | 1 |
| الدفعات | 1 |
| فواتير الشراء (للصادر) | 1 |
| البوابات (إن أُرسلت) | 0 أو 1 |
| الفترة | 1 |
| تفاصيل المنظمة | 1 |
| الأسعار | 1 |
| **المجموع** | 8–10 |

### 22.3 لماذا دالة جديدة في InvoiceService

`UpdatePaymentStatusesAsync` موجودة في `InvoiceService.cs:1006`.

**لماذا في InvoiceService:**
- قاعدتك «الخدمات فقط»: الفاتورة يملكها `InvoiceService`، فلا يكتب غيره في جدولها مباشرة.
- **استعلام واحد** (`Where Id in`) و`SaveChanges` واحد، بلا N+1.

**لماذا لا نعيد استعمال `RemainingAmountHelper.SyncAsync`:**
- `SyncAsync` يعيد قراءة البنود من Finance، وهذا استعلام إضافي.
- دالتنا تأخذ الحالات الجاهزة من رد التسوية نفسه.

**سيُضاف إليها:**
- فرع `NotPaid` للعكس.
- دالة مماثلة في `PurchaseInvoiceService` (Q23). الخدمتان ترثان `BusinessService` مباشرة، ولا أب مشترك يجمع الدالة.

---

## 23. أخطاء ونواقص في الكود الحالي على D: (تُصلح في التطبيق القادم)

1. **سعر الصرف** معكوس، ومقابل عملة النظام لا المحلية، ولا يتبع التاريخ (13.1).
2. **سبب المرحلة Interim خاطئ.** النص «The payment is waiting for confirmation.» (السطر 301) غير صحيح.
   - Interim هي حساب **الدفعة المقدمة**.
   - الصحيح: «Down payments are not supported yet.»، لأن التاسك يستبعد DP.
3. **`PaymentGatewayId` إلزامي للموظف.** هذا يخالف الـ mockup، ويخالف قرار الخطة D4 الذي وافقت عليه: طريقة الموظف = `FinancialPaymentMethod` + `GLAccountId` (Q6).
4. **لا فحص لفترة الترحيل:**
   - عملية فيها دائن فقط، بلا طرق، تمر بلا أي فحص للفترة، لأن التسوية الصافية لا تُفحص في Finance.
   - التاسك (السطر 27) يطلب الفحص.
   - الحل: `FiscalYearService.EnsurePostingDateIsOpenAsync(PostingDate)` في المعاينة، باستعلام واحد.
5. **الطرق بلا `Direction`**، فـ Both مستحيل.
6. **المستندات المفتوحة** من Receivable وثلاثة أنواع فقط، فـ Outgoing مستحيل.
7. **`FillAmounts` يخلط الدائن بالنقد:**
   - لا «مرتبط أولاً».
   - ولا تفصيل لكل فاتورة.
   - فنافذة Review لا تستطيع عرض خصم/دائن/نقد.
8. **`UpdatePaymentStatusesAsync` بلا فرع `NotPaid`.**
9. **`GetGroup` مفتاحه العملة فقط.**
10. **`TransferDate`** ليس إلزامياً للتحويل، ولا افتراضي له.
11. **طول المرجع** غير مُتحقق منه.
12. **ملاحظة Finance:** تاريخ التسوية في `PostAsync` هو اليوم دائماً، لأن الطلب لا يقبل تاريخاً، بينما الدفعات تأخذ `PostingDate`.

---

## 24. ملاحظات لمطوّر Finance (شرح بسيط، لا طلب دوال)

1. **تاريخ التسوية:** طلب التسوية بالبنود لا يقبل تاريخاً، فتاريخها اليوم دائماً حتى لو كان تاريخ الترحيل مختلفاً.
2. **فرق الصرف:**
   - البنود محلية فقط، فسداد مستند أجنبي بسعر مختلف يترك متبقياً صغيراً.
   - ولا ترحيل آلي للفرق.
3. **رسوم البنك:** لا حقل في الدفعة، ولا طريق لتسجيلها منفصلة عن التسوية.
4. **الخصم النقدي:**
   - لا شروط خصم (نسبة + أيام).
   - ولا خصم في طلب التسوية بالبنود.
5. **الحساب الافتراضي لكل طريقة:** لا دالة تُرجعه لعرضه في القائمة.
6. **حسابات الأستاذ:** لا فلترة بالعملة.
7. **قائمة أسباب العكس `FinancialReversalReason`:** لا خدمة لها.

---

## 25. قائمة المؤجل (للتذكير الدقيق)

| البند | الموضوع |
|---|---|
| D1 | الأخطاء المنظّمة: رمز، وحقل، ومستند، وretryable |
| D2 | `IdempotencyKey` + فهرس فريد (القسم 9) |
| — | `ErrorMessage` وحالات الفشل المخزّنة |
| — | `ReversalReasonId` |
| — | فهرس `Line.DocumentId` (P20) |
| — | `InstallmentNumber` |
| — | ترحيل الخصم النقدي وبيانات شروطه |
| — | ترحيل رسوم البنك |
| — | ترحيل فرق الصرف |
| — | قبول السعر المخصص (حين يدعمه Finance) |
| D18 | الدفع الإلكتروني للعميل وحالاته الخمس + اقتراح PaymentRequests متعدد المراجع |
| — | إشعار دائن المورّد (حين يُرحَّل) |
| — | القيود اليومية والدفعات المقدمة (حين يُعتمدان) |
| D14 | فلاتر الخلفية وصفحاتها للمستندات |
| الموضوع 5 | معلق حتى تغلقه، ومغطّى في الخدمة الجديدة عبر تفصيل الأسطر |

---

## 26. ما سيتغير عند موافقتك

**OrgDb:**
- 3 enums في `Enums/PaymentOperation/`.
- النماذج الأربعة:
  - الرأس: `Direction` وحالة وعكس.
  - المجموعة: `Direction` و`SystemExchangeRate` و`DiscountAmount`، وإعادة تسمية `CashAmount`، و`CurrencyId` إلزامي.
  - السطر: الأعمدة الأربعة.
  - الطريقة: العمودان.

**Commerce:**
- الـ DTOs الستة.
- الـ Controller: أسماء جديدة واثنان جديدان.
- الـ Helper: مستقل عن Bulk.
- الخدمة.
- `InvoiceService`: فرع `NotPaid`.
- `PurchaseInvoiceService`: دالة الحالة.
- `CommerceServiceContext` إن لزم.

**طريقة العمل كالعادة:**
1. أبني في نسخة البناء.
2. أشغّل الاختبارات.
3. آخذ نسخة احتياطية من D:.
4. أطبّق بعد «طبق»، وأعرض الـ diff والـ hashes.

**بعدها، خطواتك أنت:**
1. ثبّت إصدار `Microsoft.Bcl.Cryptography` 10.0.16.
2. `add-migration`.
3. انشر OrgDb.
4. حدّث رقم إصدار OrgDb في Commerce.
5. أضف صلاحيات الـ endpoints.
