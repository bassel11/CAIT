# IC-3267 — مقترح قاعدة بيانات PaymentOperation الكاملة

**التاريخ:** 2026-12-16
**الحالة:** مقترح فقط، لم يُطبَّق منه شيء. تختار البنود، ثم أطبّقها في الكود. الـ Migration تبقى عليك عبر add-migration.
**المصادر:**
- نص التاسك IC-3267.
- الـ mockup `bulk-invoice-payment-v3 1.html`.
- قائمة المؤجلات D1–D19.
- الكود الحالي على D:.

---

## 0. الخلاصة

1. **البنية الحالية صحيحة ومطلوبة:** رأس، تحته مجموعات، وتحت كل مجموعة أسطر وطرق دفع. التاسك يطلب «group» بالاسم، والـ mockup يبني بياناته بنفس الشكل. التفصيل والأدلة في القسم 1.
2. **ينقص البنية حتى تغطي التاسك والـ mockup والمؤجلات:** 22 بنداً (P1–P22) وقراران منك (D-A وD-B).
3. **enum جديد واحد لا يمكن تجنّبه:** `PaymentOperationStatus`. بحثت في كل enums المؤلف (القسم 3.1)، ولا يوجد ما يغطي حالات التاسك. قد يُضاف enum ثانٍ لمن يتحمّل الرسوم، حسب قرارك D-B.
4. **أثر البنود على الكود الحالي:** كلها إضافية لا تكسر شيئاً، ما عدا ثلاثة تحتاج بضعة أسطر في Commerce:
   - P2: نوع الاتجاه في الرأس.
   - P9: اتجاه المجموعة.
   - P1: الحالة Posted عند الحفظ.

---

## 1. بنية الجداول والعلاقات (الإجابة عن سؤالك)

### 1.1 الشكل

```
PaymentOperation                      ← عملية واحدة = شريك واحد = رقم واحد (SeriesNumber)
 │   ├─ Asset      (RelatedObjectId = Id، RelatedObjectType = AssetRelatedObject.PaymentOperation)   موجود
 │   └─ Activity   (ActivityLinkedObjectId = Id، ActivityLinkedObjectType = EntityType.PaymentOperation) موجود
 │
 └─ 1..N  PaymentOperationGroup       ← مجموعة لكل (اتجاه + عملة)
           │   └─ ReconciliationId ──→ تسوية واحدة في Finance لكل مجموعة
           ├─ 0..N PaymentOperationLine    ← المستندات المختارة في هذه العملة وهذا الاتجاه
           └─ 0..N PaymentOperationMethod  ← طرق الدفع لهذه المجموعة
                     └─ FinancialPaymentId ──→ دفعة Finance لكل طريقة
```

| الجدول الابن | المفتاح إلى الأب | عند حذف الأب | الفهرس |
|---|---|---|---|
| `PaymentOperationGroup` | `PaymentOperationId` (إلزامي) | Cascade | موجود تلقائياً |
| `PaymentOperationLine` | `PaymentOperationGroupId` (إلزامي) | Cascade | موجود تلقائياً |
| `PaymentOperationMethod` | `PaymentOperationGroupId` (إلزامي) | Cascade | موجود تلقائياً |
| `PaymentOperationGroup` → `Currency` | `CurrencyId` (اختياري، مثل Document) | ClientSetNull، بلا Cascade | موجود تلقائياً |

تحققت من كل ذلك في اختبار نموذج EF (القسم 9).

### 1.2 لماذا المجموعة بين الرأس والأسطر؟ الدليل من التاسك

نص التاسك يذكر المجموعة صراحة في أربعة مواضع:
- «calculations, method totals, and payment amounts are keyed by direction and document currency»: المبالغ والحسابات مفتاحها **الاتجاه + العملة**، لا المستند.
- «create a group for each selected-document direction/currency pair»: **أنشئ مجموعة** لكل زوج اتجاه/عملة.
- «do not create empty groups for other currencies»: المجموعة كيان له وجود، ولا تُنشأ فارغة.
- «accounts returned as valid … for that method and payment group»: الحساب يُتحقق منه لكل **طريقة ضمن مجموعة الدفع**.

ونص آخر يمنع الخلط: «Never add amounts in different currencies or directions».

### 1.3 الدليل من الـ mockup

- يبني المجموعات بمفتاح `groupKey(direction, currency)`.
- **المستندات:** كل صف يدخل مجموعته بالمفتاح `groupKey(row.direction, row.currency)`.
- **طرق الدفع:** كل طريقة تدخل مجموعتها بالمفتاح `groupKey(method.direction, method.currency)`، وقائمة اختيار المجموعة في الطريقة تعرض «اتجاه · عملة».
- **بطاقة لكل مجموعة** بعنوان «… payment group»، وفيها:

| في الـ mockup | عندنا |
|---|---|
| `group.paymentAmount` | `Amount` |
| `exchangeRates.get(group.currency)` | `ExchangeRate` |
| `systemRates.get(group.currency)` | P11 |
| `group.creditApplied` | `CreditAmount` |
| `group.cashApplied` | `AllocatedAmount` |
| `group.netDue` | `NetDueAmount` |
| `group.methodTotal` | `Amount` |
| `group.onAccount` | `OnAccountAmount` |
| `group.bankCharges` | P13 |
| `group.localPayment` | يُحسب، ولا عمود |
| `group.exchangeDifference` | P14 |

**النتيجة:** الـ mockup نفسه بثلاثة مستويات: مجموعة، تحتها مستندات وطرق دفع.

### 1.4 مقارنة: الأسطر مباشرة تحت الرأس، أم تحت المجموعة؟

| المعيار | الأسطر والطرق مباشرة تحت الرأس | تحت المجموعة (الحالي) |
|---|---|---|
| سعر الصرف لكل عملة، ويعدّله الموظف | يتكرر في كل سطر وكل طريقة، وقد يختلف بينها | مرة واحدة في المجموعة |
| دفعة on-account فقط (عملة بلا مستندات) | لا يوجد سطر يحمل السعر والمجاميع | مجموعة بلا أسطر، فيها الطريقة والسعر |
| رقم التسوية في Finance (تسوية لكل عملة) | يتكرر في كل سطر | مرة واحدة في المجموعة |
| بطاقة المجاميع لكل عملة | تُعاد حسابها في كل قراءة | محفوظة كما رآها الموظف عند الترحيل |
| خطر خلط عملتين أو اتجاهين | ممكن، ولا يمنعه إلا الكود | **مستحيل بنيوياً**: عملة السطر هي عملة مجموعته |
| اتجاهان في عملية واحدة (Both) | الاتجاه يتكرر في كل سطر | اتجاه لكل مجموعة (P9) |
| قراءة كل أسطر العملية | join واحد | join عبر المجموعة (`Include` ثم `ThenInclude`، كما في `DatabaseGetById`) |
| سابقة عند المؤلف | `Document → DocumentLines` | `Delivery → DeliveryLine → DeliveryLineWarehouses`، و`FinancialPayment → FinancialPaymentAllocations` |

**الحكم:** الأسطر مباشرة تحت الرأس ممكنة تقنياً، لكنها تخالف التاسك، وتكرر السعر والتسوية، ولا تدعم on-account بلا مستندات. المجموعة هي المطابقة للتاسك والـ mockup.

### 1.5 هل البنية آمنة؟ وهل فيها خرق؟

**ليست خرقاً.** وهي أكثر أماناً من البنية المسطّحة للأسباب التالية:
1. **لا خلط بين العملات:** السطر والطريقة يرثان العملة من المجموعة، فلا يمكن جمع مبلغين بعملتين.
2. **لا حذف عبر الـ API:** `IsAuthorizedToDelete = false`، و`Delete` يرمي خطأ. الـ Cascade يعمل فقط إن حذف أحد الرأس من قاعدة البيانات مباشرة.
3. **عملية واحدة:** كل الحفظ وترحيل Finance في transaction واحدة، تُلغى كلها عند أي خطأ.
4. **العميل:** يُفرض عليه شركة التوكن في أول `CalculateAsync` (السطر الذي أضفته أنت).

**ثلاث ثغرات حقيقية في البنية الحالية** (حلولها ضمن المقترح):
- المجموعة ليس فيها اتجاه، فلا تكفي لـ Both أو Outgoing ← **P9**.
- لا شيء يمنع مجموعتين لنفس الاتجاه والعملة في عملية واحدة ← **P10** (فهرس فريد).
- لا فهرس على `Line.DocumentId`، وهو لازم لسؤالين: «ما العمليات التي دفعت هذه الفاتورة؟» و«هل يمكن العكس؟» ← **P20**.

---

## 2. ما طُبّق اليوم: `PaymentGatewayId` كما في BulkPayment

النسخة الاحتياطية: `_backups\IC-3267-PaymentOperation-GatewayId-BEFORE-20261216-173510`، وفيها before وdiff.txt والـ hashes.

| الملف | التعديل |
|---|---|
| OrgDb `Models/PaymentOperation/PaymentOperationMethod.cs` | `public Guid? PaymentGatewayId`، مثل `Document.PaymentGatewayId` (بلا navigation) |
| `DTOs/PaymentOperations/PaymentOperationRequestDto.cs` | `public Guid PaymentGatewayId`، مثل `BulkPaymentMethodDto`؛ و`FinancialPaymentMethod?` صار اختيارياً كما في bulk |
| `DTOs/PaymentOperations/PaymentOperationMethodDto.cs` | `public Guid? PaymentGatewayId` |
| `Helpers/PaymentOperationHelper.cs` | حُذف فحص الطريقة (Cash/BankTransfer/CreditCard)، لأن دالة bulk تقوم به الآن |
| `Services/PaymentOperationService.cs` | `PaymentServiceContext` في الـ constructor مثل InvoiceService؛ وقراءة البوابات مرة واحدة؛ ثم `BulkPaymentsHelper.ValidatePaymentMethod` و`GetFinancialPaymentMethod` كما هما |
| `CommerceServiceContext.cs` | تمرير `paymentServiceContext` |

---

## 3. المقترح الكامل، جدولاً جدولاً

**مفتاح الأعمدة:**
- **المصدر:** من أين جاءت الحاجة (التاسك، أو الـ mockup، أو بند مؤجل D#).
- **نمط المؤلف:** الاسم والنوع منقولان منه.
- **الأثر:** ما يحتاجه كود Commerce الحالي إن طُبّق البند.

### 3.1 `PaymentOperation` (الرأس)

**الموجود:** SeriesId، SeriesNumber، Direction، DocumentDate، PostingDate، DueDate، CompanyId، CompanyName، CompanyCode، Notes، ReferenceNumber.

| # | الحقل المقترح | النوع | المصدر | نمط المؤلف | الأثر |
|---|---|---|---|---|---|
| P1 | `Status` | `PaymentOperationStatus` (enum جديد، انظر أدناه) | التاسك «Payment statuses»، وD4 | مثل `FinancialPayment.Status` | سطر واحد: `entity.Status = PaymentOperationStatus.Posted` في `DatabaseAdd` |
| P2 | `Direction` يدعم Both | **قرار D-A** (القسم 4) | التاسك «both is one operation…»، والـ mockup (Incoming / Outgoing / Both) | — | حسب الخيار |
| P3 | `ReversalDate` | `DateTime?` | D5، وزر Reverse في الـ mockup | `JournalEntry.ReversalDate` | لا شيء |
| P4 | `ReversalReasonId` + `FinancialReversalReason` | `Guid?` + navigation | D5 | `JournalEntry.ReversalReasonId` + `FinancialReversalReason?` | لا شيء |
| P5 | `ReversalReason` | `string?` | D5 (نص حر للسبب) | `ReconciliationLine.ReversalReason` | لا شيء |
| P6 | `IdempotencyKey` + فهرس فريد | `[MaxLength(200)] string?` | التاسك «duplicate requests»، وD2 | `OutboxJob.IdempotencyKey` (MaxLength 200 + فهرس فريد في HelpdeskConfiguration) | لا شيء |
| P7 | `ErrorMessage` | `string?` | الحالات Failed وPostingFailed وCompensationRequired | الاسم الأكثر استعمالاً عند المؤلف (13 جدولاً) | لا شيء |
| P8 | `ReferenceNumber` بطول 100 | `[MaxLength(100)]` | الـ mockup: `id="reference" maxlength="100"` | `Document.ReferenceNumber` بلا طول؛ **اختياري** | لا شيء |

**لماذا enum جديد للحالة؟** التاسك يطلب هذه الحالات:
- للموظف: posted، failed، compensation_required، reversed.
- للعميل: initiated، pending، posted، failed، cancelled، expired، posting_failed.

ولا يوجد enum عند المؤلف يغطيها:

| enum المؤلف | قيمه | ما ينقصه |
|---|---|---|
| `DocumentStatus` | Open، Close، Cancel، PartialOpen، PendingPayment، Draft | Failed، Expired، PostingFailed، CompensationRequired، Reversed |
| `FinancialPaymentStatus` | Draft، Posted، Cancelled، Reconciled | معظمها |
| `ReconciliationStatus` | Draft، Completed، PartiallyReversed، Reversed | معظمها |
| `PaymentRequestStatus` | Failed، Success | معظمها |
| `OpenItemStatus` | حالات البند المفتوح | ليست حالات عملية |

**المقترح:** `PaymentOperationStatus { Initiated = 1, Pending = 2, Posted = 3, Failed = 4, Cancelled = 5, Expired = 6, PostingFailed = 7, CompensationRequired = 8, Reversed = 9 }`، يبدأ من 1 مثل `FinancialPaymentStatus`.

### 3.2 `PaymentOperationGroup`

**الموجود:** CurrencyId، ExchangeRate، Amount، GrossAmount، CreditAmount، NetDueAmount، AllocatedAmount، OnAccountAmount، RemainingAmount، ReconciliationId.

| # | الحقل المقترح | النوع | المصدر | نمط المؤلف | الأثر |
|---|---|---|---|---|---|
| P9 | `Direction` | `FinancialPaymentDirection` | التاسك «keyed by direction and document currency»، والـ mockup `groupKey(direction, currency)` | enum Finance الموجود | سطران: `GetGroup` يضع الاتجاه، ودفعة Finance تأخذ `group.Direction` |
| P10 | فهرس فريد `(PaymentOperationId, Direction, CurrencyId)` | فهرس | التاسك «a group for each … pair» | `HasIndex(...).IsUnique()` inline، مثل DownPayment | لا شيء؛ يمنع التكرار بنيوياً |
| P11 | `SystemExchangeRate` | `[Precision(38,18)] decimal` | التاسك «system-currency rate is preview-only»، والـ mockup `systemRates` | نفس دقة `ExchangeRate` | لا شيء (يبقى 0 حتى مرحلة FX) |
| P12 | `DiscountAmount` | `[Precision(18,2)] decimal` | الخصم النقدي في الـ mockup، وD7 | — | لا شيء |
| P13 | `BankChargesAmount` | `[Precision(18,2)] decimal` | الـ mockup `group.bankCharges`، وD6 | — | لا شيء |
| P14 | `ExchangeDifferenceAmount` | `[Precision(18,2)] decimal?` | الـ mockup `group.exchangeDifference`، وD8 (تقدير بالعملة المحلية) | لا اسم عند المؤلف؛ أخذته من الـ mockup | لا شيء |

**لا أعمدة لتقديرات الدفع المحلية والنظامية** (`localPayment`): تُحسب من `Amount × ExchangeRate` و`Amount × SystemExchangeRate`.

### 3.3 `PaymentOperationLine`

**الموجود:** DocumentType، DocumentId، DocumentNumber، DueDate، OpenAmount، AllocatedAmount، RemainingAmount.

| # | الحقل المقترح | النوع | المصدر | الأثر |
|---|---|---|---|---|
| P15 | `RequestedAmount` | `[Precision(18,2)] decimal?` | الـ mockup «Amount to apply / use (Auto)»: الفارغ يعني Auto. التاسك: «defaults to its full open balance» | لا شيء |
| P16 | `DiscountAmount`، `CreditAmount`، `CashAmount` | `[Precision(18,2)] decimal` | ترتيب التاسك (خصم، ثم دائن مرتبط، ثم دائن آخر، ثم نقد)، ومراجعة كل فاتورة في الـ mockup، والموضوع 5 | لا شيء؛ `AllocatedAmount` يبقى المجموع |
| P17 | `LinkedDocumentId` | `Guid?` | التاسك «linked credits»، وD9، والـ mockup «for INV-…» | لا شيء |
| P18 | `OpenItemId` | `Guid?` | العكس: `ReverseItemAsync(reconciliationId, openItemId)` (D5). رابط فقط، ليس TransactionId | لا شيء |
| P19 | `InstallmentNumber` | `int?` | الـ mockup «Document / installment»، وD7. **اختياري: لا مصدر بيانات له اليوم** | لا شيء |
| P20 | فهرس على `DocumentId` | فهرس | سجل الفاتورة، وفحص العكس | لا شيء |

### 3.4 `PaymentOperationMethod`

**الموجود:** PaymentGatewayId (اليوم)، FinancialPaymentMethod، GLAccountId، Amount، ReferenceNumber، TransferDate، FinancialPaymentId.

| # | الحقل المقترح | النوع | المصدر | الأثر |
|---|---|---|---|---|
| P21 | `BankCharges` | `[Precision(18,2)] decimal` | التاسك «bank charges must be non-negative»، والـ mockup، وD6 | لا شيء |
| P22 | من يتحمّل الرسوم | **قرار D-B** (القسم 4) | التاسك «charge bearer is either company or business partner»، والـ mockup (company / partner) | لا شيء |

---

## 4. القراران المطلوبان منك

### D-A: كيف نحفظ Both في الرأس؟

`FinancialPaymentDirection` في Finance فيه قيمتان فقط (Incoming وOutgoing)، ولا يجوز أن نضيف إليه Both لأنه enum دفعات Finance نفسها. الاتجاه الحقيقي لكل مجموعة يُحفظ في P9 أياً كان الخيار.

| الخيار | الوصف | مع | ضد |
|---|---|---|---|
| **A (اقتراحي)** | الرأس `Direction` من النوع `CompanyType` (Customer = وارد، Vendor = صادر، Both) | enum موجود؛ قيمه الثلاث تطابق خيارات الـ mockup حرفياً؛ ونص التاسك «partner valid on both sides» هو `CompanyType.Both` | اسم الـ enum يصف نوع الشريك لا الاتجاه؛ وتعديل نحو 5 أسطر في Commerce |
| B | الرأس `FinancialPaymentDirection?`، والفارغ يعني Both | بلا enum جديد؛ أقل تعديل | معنى مخفي في null؛ والفلترة على Both أصعب |
| C | enum جديد `PaymentOperationDirection { Incoming = 1, Outgoing = 2, Both = 3 }` | الأوضح | enum جديد (طلبت تجنّب ذلك) |
| D | حذف الاتجاه من الرأس، واستنتاجه من المجموعات | لا تكرار | فلترة السجل على الاتجاه تصبح عبر جدول المجموعات |

### D-B: من يتحمّل رسوم البنك؟

بحثت عن Bearer وChargeBearer في كل OrgDb، ولا يوجد enum لذلك. الموجود فقط `VarianceType.BankCharge` و`AccountDeterminationSchemaPurpose.BankCharges`، وهما ليسا «من يتحمّل».

| الخيار | الوصف |
|---|---|
| **أ (اقتراحي)** | enum جديد `PaymentChargeBearer { Company = 1, BusinessPartner = 2 }`. التحويلات البنكية عادة فيها ثلاث قيم (على الشركة، على المستفيد، مشتركة)، فقد تُضاف قيمة ثالثة لاحقاً دون تغيير العمود |
| ب | `bool` باسم `IsBankChargesOnBusinessPartner`، بلا enum. يكفي ما دام التاسك يذكر قيمتين فقط |

---

## 5. ما لا يحتاج قاعدة البيانات (موجود أو كود فقط)

| البند | لماذا لا عمود |
|---|---|
| D1 الأخطاء المنظمة | شكل استجابة الـ API |
| D3 سجل التدقيق | `Activity` موجود ويربط بـ `EntityType.PaymentOperation` |
| D10 الحسابات وشروطها | endpoint وتحقق؛ `GLAccountId` موجود |
| D11 الإعدادات | endpoint |
| D12 المرفقات | `Asset` + `AssetRelatedObject.PaymentOperation` موجودان |
| D13 Outgoing | يغطّيه P2 وP9، والباقي كود |
| D14 فلترة المستندات | endpoint |
| D15 قيود العميل | كود (طُبّق بسطرك) |
| D16 وD17 | كود |
| Source (موظف / عميل) | يُعرف من البوابة: الإلكترونية تعني عميلاً. والواجهة تحدد التاب (قرارك السابق). أقرب enum موجود في Helpdesk، ولا يناسب الدفع |
| OnAccountCurrencyId | عملة on-account هي عملة مجموعة بلا أسطر |
| جلسة الدفع الإلكتروني | `PaymentRequests.DocumentId = PaymentOperation.Id` (موجود) |
| **للتحقق في مرحلة D18** | `PaymentRequests.DocumnetType` من النوع `DocumentType`، وليس فيه قيمة PaymentOperation. يجب أن نرى في المرحلة الإلكترونية هل يحتاج معالج نجاح الدفع هذا النوع، قبل إضافة أي قيمة |

---

## 6. أثر التطبيق على كود Commerce الحالي

إذا طبّقت البنود كلها، هذا كل ما يلزم في Commerce حتى يبقى يعمل كما هو اليوم:

| البند | التعديل |
|---|---|
| P1 | `entity.Status = PaymentOperationStatus.Posted;` في `DatabaseAdd` |
| P2 (خيار A) | نوع `Direction` في الطلب والـ DTO يصبح `CompanyType`. التحقق: Vendor وBoth تُرفض مؤقتاً «not supported yet» |
| P9 | `GetGroup` يضع `Direction = Incoming`، ودفعة Finance تأخذ `group.Direction` |
| الباقي | لا شيء. الأعمدة تبقى 0 أو فارغة حتى تصل مرحلتها |

**اختياري:** إضافة الحقول نفسها إلى DTOs الإخراج، حتى يرجعها `GET`. هذا من مراحل Commerce، لا من قاعدة البيانات.

---

## 7. ما عليك بعد التطبيق

1. add-migration: الأعمدة الجديدة، والفهرسان، وFK سبب العكس.
2. نشر OrgDb.
3. رفع النسخة في Commerce (D: ما زال على `26.1215.3160`).
4. صلاحيات endpoints الـ PaymentOperations.
5. تشغيل SeedSeries.

---

## 8. كيف تطلب التطبيق

اكتب البنود والقرارين، مثلاً:
- «طبق P1–P22 مع A وأ».
- «طبق P1، P3–P7، P9–P18، P20–P22 مع B وب».

سأطبّق في OrgDb، ومعه أقل تعديل لازم في Commerce (القسم 6). بعدها أختبر نموذج EF والـ mapping والـ probes، ثم أنسخ إلى D: بعد نسخة احتياطية، مع diff وhashes.

---

## 9. ما تحققت منه

- **probes بعد إضافة `PaymentGatewayId`: 74/74 نجحت.**
  - نموذج EF: 4 جداول، وCascade من الأب إلى الأبناء، والعملة بلا Cascade، والفهرس الفريد للسلسلة، وعمود البوابة uniqueidentifier NULL بلا FK.
  - قواعد البوابة من bulk كما هي.
  - الـ mapping في الاتجاهين.
- **أسماء المؤلف المنقولة:**
  - `JournalEntry.ReversalDate` و`ReversalReasonId` و`FinancialReversalReason`.
  - `ReconciliationLine.ReversalReason`.
  - `OutboxJob.IdempotencyKey` (طول 200 وفهرس فريد).
  - `ErrorMessage` (13 جدولاً).
  - `Document.PaymentGatewayId` و`Delivery → DeliveryLine → DeliveryLineWarehouses`.
- **لم يُختبر:** API حي أو قاعدة بيانات حقيقية.
