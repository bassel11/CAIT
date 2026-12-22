# IC-3267 — الدفع الإلكتروني للعميل وجدول `PaymentTransactionLines` (مقترح)

**التاريخ:** 2026-12-21. **النوع:** تحليل ومقترح فقط. لا كود ولا تغيير على D: قبل «طبق». الـ Migration تنفّذها أنت.

**ما قرأته اليوم (بالإصدارات الموجودة على D:):**
- Payment: المصدر على D: عند `c8bf24f`. Commerce يستعمل الحزمة `ITM.Core.Payment 26.1212.3147`.
- OrgDb: المصدر على D: عند `2aa416e`، والحزمة `26.1218.3193`.
- Commerce: `main` عند `d7db701`، مع تعديلاتك الحالية على `PaymentOperationService.cs` (`62f028a5aa8c`) و`PaymentOperationHelper.cs` (`3ac7c52719ed`).
- Finance `26.1218.3199` (أسماء الأنواع والقيم فقط).
- نص التاسك (قسم Customer flow وما بعده)، والـ mockup (تاب العميل ودالة `submitCustomer`).

---

## 0. الخلاصة

1. **الجدول الجديد `PaymentTransactionLines` عام، ويعيش في Payment، لا في Commerce.**
   - معناه: «هذه الدفعة الإلكترونية تغطي هذه المستندات بهذه المبالغ».
   - هذا هو مفهوم «remittance lines» في المعايير العالمية، ويقابل جدول `RCT2` في SAP B1.
2. **السبب:** `PaymentTransactions` و`PaymentRequests` عند المؤلف تحملان مستنداً واحداً فقط (`DocumentId` واحد). دفعة العميل تغطي عدة فواتير، فلا يمكن وصفها بلا أسطر.
3. **التوافق مع الموجود:** الطلبات (Orders) تبقى تعمل كما هي بلا أسطر. الأسطر اختيارية، ولا يتغيّر أي سلوك قديم.
4. **التوزيع المحاسبي يبقى في Commerce** (`PaymentOperation` وأسطرها)، **والترحيل في Finance** بنفس طريق الموظف: `FinancialPayment` ثم تسوية.
5. **ننسخ مسار المؤلف للطلبات حرفياً** (`complate-order-payment`): Commerce يسأل Payment، وPayment يسأل المزوّد من الخادم، ثم Commerce يرحّل. نصلح فيه ثلاث نقاط خطرة لا ننسخها (القسم 2.4).
6. **عودة المتصفح لا تغيّر الحالة.** هي فقط تطلب من خادمنا أن يسأل المزوّد. الحالة تتغيّر بجواب المزوّد وحده.
7. **عملة واحدة لكل عملية دفع إلكتروني**، لأن المزوّد يقبض بعملة واحدة في الجلسة (قرار D1).
8. **المال المقبوض لا يضيع أبداً:** إن تغيّر رصيد فاتورة قبل التأكيد، نرحّل الدفعة ونترك الفرق رصيداً غير مخصّص (on-account)، كما يفعل SAP.
9. **منع الترحيل المزدوج** عند وصول تأكيدين معاً (عودة المتصفح + webhook) بقفل على سطر العملية نفسها (القسم 4.8).
10. **نقاط محجوبة عند غيرنا، مكتوبة كشرح لا كطلب دوال:**
    - Payment: الـ webhook الحقيقي، وأخطاء المبالغ في Stripe، وتكرار المعاملات.
    - Finance: أي ربط حسابات تستعمله دفعة البوابة، وهل يمكن فحصه قبل الدفع.

---

## 1. ما يطلبه التاسك والـ Mockup لمسار العميل

| # | القاعدة | المصدر |
|---|---|---|
| R1 | العميل المسجَّل يدفع **فواتير المبيعات الخاصة به فقط** والمؤهلة | التاسك: Customer flow |
| R2 | الدفع **عبر المزوّد الإلكتروني المُعدّ فقط**. لا تحويل بنكي ولا نقد ولا اختيار حساب ولا رفع إيصال ولا موافقة موظف | التاسك + الـ mockup السطر 255 |
| R3 | **لا تُخفَّض أرصدة الفواتير** قبل أن يؤكد المزوّد النجاح **وقبل أن تُرحَّل دفعة الـ ERP** | التاسك |
| R4 | **لا تُخزَّن بيانات البطاقة** في الـ ERP | التاسك |
| R5 | الترحيل يستعمل **ربط المزوّد بالـ ERP الموجود**. إن لم يكن معدّاً: خطأ إعداد واضح **قبل الدفع** | التاسك: Customer settlement configuration |
| R6 | العميل لا يُدخل تواريخ. نستعمل **تاريخ اليوم للمؤسسة** عند ترحيل الدفعة المؤكَّدة | التاسك: Customer dates |
| R7 | الحالات: `initiated`، `pending`، `posted`، `failed`، `cancelled`، `expired`، `posting_failed`. النجاح فقط عند `posted` | التاسك: Payment statuses |
| R8 | **عودة المتصفح لا تغيّر الحالة أبداً** | التاسك: Payment statuses |
| R9 | الخادم هو المرجع في الهوية والأهلية والأرصدة والمبالغ وإشعارات المزوّد و**الطلبات المكررة** | التاسك: Validation and failures |
| R10 | أخطاء بكود ثابت ورسالة آمنة، بلا أسرار المزوّد ولا stack trace | التاسك: Error responses |
| R11 | العميل يختار فواتير (أو أقساطاً)، ويُدخل **مبلغاً لكل عملة**، الافتراضي مجموع المفتوح، ويجب أن يكون موجباً | الـ mockup: `renderCustomer` و`submitCustomer` |
| R12 | الطريقة الوحيدة: «Online payment». الإرسال ينشئ سجلاً بحالة «initiated» ولا يغيّر الأرصدة | الـ mockup: `submitCustomer` |

**ملاحظة:** الـ mockup يعرض كلمة «installment» بجانب الفاتورة. لم أتحقق هل بنود Finance المفتوحة فيها أقساط. إن كانت فيها، يلزم حقل للقسط في السطر (القسم 10).

---

## 2. ما هو موجود اليوم

### 2.1 Payment (المصدر على D:)

**الجداول (في OrgDb):**

| الجدول | ماذا يحمل | ملاحظة |
|---|---|---|
| `PaymentGateway` | نوع البوابة، والاسم، و`ProdMode`، و`IsActive`، وبيانات الاعتماد المشفّرة `Authentication1..5` | `PaymentGatewayType`: Square، PayPal، Stripe، Offline، Mollie، IKhokha |
| `PaymentRequests` | جلسة الدفع: `GatewayId`، `DocumentId`، `CartId`، `DocumnetType`، `Amount`، `Currency`، `Response`، `SessionId`، `RequestStatus` (Failed/Success)، روابط النجاح والإلغاء | **مستند واحد فقط** |
| `PaymentTransactions` | الدفعة المؤكدة من المزوّد: `TransactionId` (رقم المزوّد)، `Amount`، `Currency`، `State`، `DocumentId`، `DocumentNo`، `DocumnetType`، `PayerId` | **مستند واحد فقط** |
| `PaymentLogs` | سجل الطلبات | — |

**المسار عند المؤلف:**
1. `PaymentGatewayService.ProcessRequest` (`PaymentGatewayService.cs:173`):
   - يعيد استعمال جلسة ناجحة لنفس المستند خلال 23 ساعة (السطر 185)، وإلا ينشئ طلباً جديداً.
   - يستدعي `GeneratePaymentLink` عند المزوّد، ويحفظ `SessionId`، ويرجع رابط الدفع.
2. `PaymentGatewayService.CheckSuccessPayment(gatewayId, documentId)` (السطر 306):
   - يجد آخر طلب للمستند، ويسأل المزوّد عن الجلسة **من الخادم**.
   - عند النجاح **يضيف `PaymentTransactions` جديداً** (السطر 368).
3. مزوّد Stripe يضع في بيانات الجلسة: `gatewayId` و`orgDb` **مشفّرين**، و`document_id` و`document_no` و`document_type` (`StripeProvider.cs:149-163`). هذا تجهيز من المؤلف لمعرفة المؤسسة عند وصول webhook بلا توكن.

### 2.2 مسار المؤلف لدفع الطلب في Commerce (القالب الذي ننسخه)

`OrderService.ComplateOrderPayment` (`OrderService.cs:1184`)، والنقطة `POST api/Order/complate-order-payment` (`OrderController.cs:172`):
1. الواجهة تستدعيها بعد عودة العميل من المزوّد، ومعها `documentId` و`paymentMethodId`.
2. يستدعي `CheckSuccessPayment`، أي يسأل المزوّد من الخادم.
3. عند النجاح يتحقق أن الطلب `PendingPayment` وأن البوابة نفسها، ثم يفتح الطلب وينشئ الفاتورة داخل معاملة.
4. بعدها يرحّل في Finance حدث `PaymentReceived` بنوع فرعي `GATEWAY` (السطر 1239).

`CancelOrderPayment` (السطر 1288) يتحقق من المزوّد أن الدفع لم يتم، ثم يلغي.

### 2.3 PaymentOperation اليوم

- **الدفع الإلكتروني ممنوع:** `ValidatePaymentGateway` يرمي «Online payments are not supported yet.» (`PaymentOperationHelper.cs:202-203`).
- **كل الحالات المطلوبة موجودة** في `PaymentOperationStatus`: Initiated=1، Pending=2، Posted=3، Failed=4، PostingFailed=5، Cancelled=6، Expired=7.
- **الترحيل:** لكل طريقة `FinancialPaymentService.Add`، ثم تسوية واحدة لكل مجموعة عبر `PostingEngineService.PostAsync(Reconciliation)`، كله داخل معاملة واحدة.
- **طرق Finance:** `FinancialPaymentMethod` = Cash، BankTransfer، Check، CreditCard. لا توجد قيمة «Online». الأقرب للبوابة هو `CreditCard`.
- **أحداث Finance:** يوجد `FinanceEventType.GatewaySettlement = 7`، وهو حدث تسوية المزوّد مع البنك لاحقاً (payout).

### 2.4 أخطاء ونواقص وجدتها (لا ننسخها)

| # | المكان | المشكلة | الأثر علينا |
|---|---|---|---|
| G1 | `PaymentTransactions` و`PaymentRequests` | مستند واحد فقط | **سبب الجدول الجديد** |
| G2 | `PaymentGatewayService.cs:368` | `CheckSuccessPayment` يضيف معاملة جديدة **في كل استدعاء**، بلا فحص `TransactionIsExist` الموجود أصلاً | تأكيدان = معاملتان، وخطر ترحيل مزدوج |
| G3 | `StripeProvider.cs:231` | `Amount = paymentIntent.Amount` بالسنت، بلا قسمة على 100 | مقارنة المبلغ عندنا ستفشل دائماً مع Stripe |
| G4 | `StripeProvider.cs:131` | `UnitAmount = Price * 100` ثابت | خطأ لعملات بلا كسور (JPY) أو بثلاث خانات (KWD) |
| G5 | `PaymentGatewayController.cs:202` | الـ webhook `cp-payment` نسخة أولية: سر ثابت وهمي، وخلف `[Authorize]`، ولا يفعل شيئاً | لا تأكيد من خادم المزوّد بعد |
| G6 | `OrderService.cs:1239-1277` | ترحيل Finance **خارج المعاملة**، والأخطاء **تُبلع** (`catch` فارغ) | طلب مدفوع بلا قيد. **لا ننسخ هذا الجزء** |
| G7 | `StripeProvider.cs:195` | `PaymentCheckout` غير منفّذ | نستعمل `GenerateURL` فقط |
| G8 | `PaymentGatewayService.cs` (ProcessRequest) | رسالة الخطأ تحمل نص المزوّد كما هو | قد تصل تفاصيل داخلية للعميل (R10) |
| G9 | `PaymentGatewayController.cs:180` | مفتاح Stripe تجريبي مكتوب في الكود | أمني، خارج نطاقنا، للعلم |
| G10 | `CheckSuccessPayment` | `Enum.TryParse` لنوع المستند كنص | يعمل، لكنه هشّ مع الأنواع الجديدة |

---

## 3. ماذا نأخذ من الأنظمة العالمية وSAP B1

| المفهوم | Stripe / Adyen | SAP B1 | ISO 20022 | عندنا |
|---|---|---|---|---|
| نية الدفع | `PaymentIntent` / Checkout Session، بعملة واحدة ومبلغ ثابت | — | — | `PaymentRequests` (موجود) |
| الدفعة المؤكدة | Charge / PaymentIntent succeeded | مستند الدفع الوارد `ORCT` | — | `PaymentTransactions` (موجود) |
| ما تغطيه الدفعة | `metadata` على النية منذ إنشائها | أسطر الفواتير `RCT2` (نوع المستند، رقمه، المبلغ المطبَّق، القسط) | `RmtInf/Strd/RfrdDocInf` + `RfrdDocAmt` | **`PaymentTransactionLines` (جديد)** |
| وسيلة البطاقة | المزوّد يحفظ البطاقة | أسطر البطاقة `RCT3`: نوع البطاقة، آخر 4 أرقام، رقم القسيمة | — | `PaymentOperationMethod` بـ `PaymentGatewayId` (موجود)، بلا أي بيانات بطاقة |
| ربط المزوّد بالحساب | — | كل نوع بطاقة (`OCRC`) مربوط بحساب **مقاصة** | — | ربط Finance الموجود (القسم 8) |
| التسوية مع البنك | Payout | إيداع البطاقات `ODPS` من المقاصة إلى البنك مع العمولة | — | `GatewaySettlement` لاحقاً (خارج النطاق) |
| التأكيد | webhook موقّع هو المرجع، مع سؤال المزوّد عند العودة | — | — | السؤال من الخادم الآن، والـ webhook في المرحلة 2 |
| التكرار | Idempotency-Key، وحدث واحد يُعالَج مرة واحدة | — | — | قفل على العملية + فحص المعاملة الموجودة |
| المبالغ | بالوحدة الصغرى حسب خانات العملة (ISO 4217) | — | — | إصلاح G3 وG4 في Payment |
| البطاقة | PCI DSS: صفحة الدفع عند المزوّد، لا نرى البطاقة | — | — | لا نخزّن شيئاً من البطاقة (R4) |

**ملاحظة مفيدة:** قيم `DocumentType` عند المؤلف تطابق رموز كائنات SAP B1:
- `SalesInvoice = 13` (OINV)
- `Delivery = 15` (ODLN)
- `Order = 17` (ORDR)
- `Quotation = 23` (OQUT)

لذلك استعمال `DocumentType` في الأسطر يقابل `RCT2.InvType` في SAP مباشرة.

---

## 4. التصميم المقترح

### 4.1 من يفعل ماذا

| الطبقة | المسؤولية | لا تفعل |
|---|---|---|
| **Payment** (عام لكل الوحدات) | الجلسة عند المزوّد، والتحقق من المزوّد، وتسجيل المعاملة المؤكدة **وأسطرها**، ومنع تكرار المعاملة | لا يعرف المحاسبة ولا الأرصدة |
| **Commerce** (`PaymentOperation`) | الأهلية، والتوزيع على الفواتير، والسجل والحالات، واستدعاء Payment ثم Finance | لا يتكلم مع المزوّد مباشرة |
| **Finance** | الدفعة والتسوية والقيد | — |

اتجاه الاعتماد يبقى كما هو: Commerce يستدعي Payment، وPayment لا يعرف Commerce. هذا نفس ترتيب المؤلف في `ComplateOrderPayment`.

### 4.2 الجدول الجديد `PaymentTransactionLines` (في OrgDb، بجانب `PaymentTransactions`)

```csharp
public class PaymentTransactionLines
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public Guid Id { get; set; }

    public Guid PaymentRequestId { get; set; }
    public virtual PaymentRequests PaymentRequest { get; set; } = null!;

    public Guid? PaymentTransactionId { get; set; }
    public virtual PaymentTransactions? PaymentTransaction { get; set; }

    public int LineNumber { get; set; }

    public DocumentType DocumentType { get; set; }

    public Guid DocumentId { get; set; }

    [MaxLength(50)]
    public string? DocumentNumber { get; set; }

    [Precision(18, 2)]
    public decimal Amount { get; set; }
}
```

| الحقل | لماذا | متى يُكتب |
|---|---|---|
| `PaymentRequestId` | السطر يولد مع نية الدفع، مثل `metadata` في Stripe. هكذا يعرف Payment ماذا يُدفع حتى لو وصل التأكيد من webhook أو من مزامنة `FetchTransactions` | عند إنشاء الجلسة |
| `PaymentTransactionId` | يثبّت أي دفعة مؤكدة من المزوّد سدّدت هذه الأسطر. فارغ حتى التأكيد | عند التأكيد، في نفس الحفظ الذي يضيف المعاملة |
| `LineNumber` | ترتيب ثابت للعرض والإيصال | عند الإنشاء |
| `DocumentType` | نفس الـ enum الذي يستعمله المؤلف في `PaymentTransactions` و`PaymentRequests`، وقيمه رموز SAP | عند الإنشاء |
| `DocumentId` / `DocumentNumber` | المستند المدفوع ورقمه للعرض | عند الإنشاء |
| `Amount` | المبلغ المخصّص لهذا المستند، **بعملة الجلسة** | عند الإنشاء |

**ما لا نضيفه، ولماذا:**
- **لا عملة في السطر:** الجلسة بعملة واحدة (المعيار العالمي)، والسطر يرثها.
- **لا بيانات بطاقة ولا رقم المزوّد في السطر:** رقم المزوّد موجود مرة واحدة في `PaymentTransactions.TransactionId` عند المؤلف (R4).
- **لا enum جديد:** نستعمل `DocumentType` الموجود.
- **لا فهارس:** حسب قاعدتك. منع التكرار يكون في الخدمة (القسم 4.8).
- **لا حقل جديد في `PaymentOperationMethod`:** نعرف دفعة المزوّد للعملية من `PaymentTransactions.DocumentId = PaymentOperation.Id`.

**تعديلات صغيرة على كيانات المؤلف وDTOs في Payment:**

| المكان | الإضافة |
|---|---|
| `PaymentRequests` | `IEnumerable<PaymentTransactionLines> PaymentTransactionLines` (navigation فقط، بلا عمود) |
| `PaymentTransactions` | `IEnumerable<PaymentTransactionLines> PaymentTransactionLines` (navigation فقط) |
| `OrganizationDbContext` | `DbSet<PaymentTransactionLines> PaymentTransactionLines` |
| Payment/DTOs | `PaymentTransactionLineDto` بنفس الحقول (DTO واحد للإدخال والإخراج) |
| `PaymentRequestsDto` و`PaymentTransactionsDto` | `List<PaymentTransactionLineDto> PaymentTransactionLines = []` |
| Payment/Profiles | ربط AutoMapper بين الكيان والـ DTO |

**لماذا هو عام وليس لحالتنا فقط:**

| الاستعمال | كيف |
|---|---|
| دفعة العميل لعدة فواتير (حالتنا) | رأس الطلب = العملية، والأسطر = الفواتير |
| طلب واحد (مسار المؤلف الحالي) | **بلا أسطر**، ويعمل كما هو اليوم |
| عدة طلبات في جلسة واحدة | سطر لكل طلب `DocumentType.Order` |
| دفعة مقدمة | سطر `DocumentType.DownPayment` |
| POD: تحصيل عدة فواتير من السائق | نفس الأسطر، من خادم POD الذي يستضيف Payment أيضاً |
| Portal: رابط دفع لعدة مستندات | نفس الأسطر |
| شاشة الفاتورة: «دُفعت إلكترونياً بالمعاملة X» | بحث في الأسطر بـ `DocumentType` + `DocumentId` |

### 4.3 رأس الطلب لعملية متعددة المستندات

- `PaymentRequests.DocumentId = PaymentOperation.Id`، و`DocNum = SeriesNumber`.
- **`DocumnetType` يحتاج قيمة** (القرار D3):
  - **(أ)** إضافة `DocumentType.PaymentOperation` (يحتاج موافقة المؤلف، فالـ enum مشترك).
  - **(ب)** بلا تغيير في الـ enum، مع قيمة لا تصف الرأس بدقة.

### 4.4 دورة حالات عملية العميل

```
Initiated ──(أنشأ المزوّد الجلسة)──► Pending ──(المزوّد: مدفوع + Finance نجح)──► Posted
    │                                   │
    │                                   ├──(المزوّد: مدفوع + Finance فشل)──► PostingFailed ──(إعادة المحاولة)──► Posted
    │                                   ├──(المزوّد: فشل)──► Failed
    │                                   ├──(العميل ألغى، والمزوّد يؤكد أنه لم يُدفع)──► Cancelled
    │                                   └──(انتهت الجلسة، والمزوّد يؤكد أنه لم يُدفع)──► Expired
    └──(فشل إنشاء الجلسة عند المزوّد)──► Failed
```

- **من يغيّر الحالة:** جواب المزوّد فقط، عبر خادمنا (R8).
- **`Reversed` و`CompensationRequired`** ليستا لمسار العميل (R7).

### 4.5 الدفع (Checkout) خطوة بخطوة

داخل `DatabaseAdd` نفسه: إن كانت الطريقة بوابة إلكترونية، تُستدعى دالة واحدة لمسار العميل. هذا نمط المؤلف: دالة جديدة داخل دالة الدخول، بلا طبقة جديدة.

1. **`PreviewAsync` كما هو:** الأهلية، والملكية من التوكن، والتوزيع حسب تاريخ الاستحقاق، وفحص البوابة.
2. **قواعد العميل الإضافية:**
   - مجموعة واحدة، أي عملة واحدة (D1).
   - طريقة واحدة فقط، وهي البوابة الإلكترونية المُعدّة والنشطة.
   - مبلغ الطريقة = المبلغ المحسوب على الخادم. لا نثق بمبلغ الواجهة للمزوّد.
   - لا رصيد غير مخصّص عند الدفع (D2).
   - لا فاتورة موجودة في عملية أخرى `Pending` لم تنتهِ (D7).
3. **حفظ العملية `Initiated`** مع المجموعة والأسطر والطريقة، ثم commit. **لا Finance، ولا تتغيّر الأرصدة** (R3).
4. **خارج أي معاملة قاعدة بيانات:** `PaymentGatewayService.ProcessRequest(gatewayId, request)`:
   - `RequestType = GenerateURL`.
   - `Amount` = المجموع، و`Currency` = رمز العملة.
   - `PaymentTransactionLines` = الأسطر (فاتورة + مبلغ).
   - `PaymentRequestLines` (للعرض عند Stripe) = سطر لكل فاتورة.
   - `SuccessUrl` و`CancelUrl` يبنيهما الخادم من `FrontEndUrl` في الإعدادات، لا من الواجهة، لمنع إعادة التوجيه إلى موقع غريب.
5. **إن نجح المزوّد:** الحالة `Pending`، ونرجع `PaymentUrl` في الرد.
6. **إن فشل المزوّد:** الحالة `Failed`، ونرجع رسالة آمنة بلا نص المزوّد (G8).

**الحقل الجديد في `PaymentOperationDto`:** `string? PaymentUrl` للإخراج فقط، مثل `OrderDto.PaymentUrl` عند المؤلف. بلا عمود في قاعدة البيانات.

### 4.6 التأكيد (Confirm) خطوة بخطوة

نقطة جديدة `POST api/PaymentOperations/{id}/confirm`، نسخة من `complate-order-payment` عند المؤلف. تستدعيها:
- الواجهة عند عودة العميل من المزوّد.
- لاحقاً الـ webhook (المرحلة 2).

الخطوات:
1. قراءة العملية. إن لم تكن `Pending` أو `PostingFailed`، نرجعها كما هي بلا أي عمل (تأكيد مكرر).
2. `CheckSuccessPayment` يسأل المزوّد من الخادم.
3. **إن لم يُدفع:** تبقى `Pending`، أو `Failed` إن قال المزوّد فشل.
4. **إن دُفع:** نتحقق أن المبلغ والعملة يساويان ما طلبناه. إن اختلفا: `PostingFailed` مع السبب في `Activity`، ولا ترحيل تلقائي.
5. **القفل (القسم 4.8)**، ثم داخل معاملة واحدة:
   - إعادة التوزيع على **الأرصدة الحالية** بنفس القواعد.
   - المبلغ المدفوع هو مبلغ الطريقة.
   - إن صار رصيد فاتورة أقل، أو أُغلقت، **يبقى الفرق on-account على الدفعة** (لا رفض بعد قبض المال).
   - `PostingDate` و`DocumentDate` و`DueDate` = تاريخ اليوم للمؤسسة، وسعر الصرف بتاريخ اليوم (R6).
   - `FinancialPayment` (Incoming، `CreditCard`، الحساب من الربط الموجود)، ثم التسوية، ثم حالات دفع الفواتير، ثم `Posted`، ثم `Activity`.
6. **إن فشل Finance** (فترة مغلقة، ربط حساب ناقص، خطأ تقني): rollback، ثم الحالة `PostingFailed` في حفظ مستقل، ويبقى المال مسجّلاً في `PaymentTransactions`. **لا نبلع الخطأ** (عكس G6).
7. **إعادة المحاولة:** نفس النقطة `confirm` تعمل على `PostingFailed`. لا تسأل المزوّد مرة ثانية إن كانت المعاملة مسجّلة.

**تنبيه:** لا بد من التحقق عند التطبيق أن فحص «تغيّر الرصيد» (`PaymentOperationHelper.cs` السطر ~334) لا يرمي عند التأكيد. المال مقبوض، وإعادة التوزيع يجب أن تقبل الرصيد الجديد.

### 4.7 الإلغاء والانتهاء

- **`POST api/PaymentOperations/{id}/cancel`:** نسخة من `cancel-order-payment`. يسأل المزوّد. إن لم يُدفع: `Cancelled`. إن دُفع: يكمل كتأكيد.
- **الانتهاء:** كسول، مثل المؤلف (23 ساعة في `ProcessRequest`). عند قراءة عملية `Pending` قديمة أو عند دفع جديد لنفس الفواتير: نسأل المزوّد أولاً، فإن لم يُدفع: `Expired`. بلا عامل خلفي في المرحلة 1.

### 4.8 التكرار والتزامن

| الخطر | الحل |
|---|---|
| ضغط زر الدفع مرتين | نفس الفواتير بنفس المبالغ ولها عملية `Pending` لم تنتهِ: نرجع نفس الرابط. وفواتير متداخلة بمبالغ مختلفة: رفض (D7) |
| عودة المتصفح مرتين | الخطوة 1 في 4.6: غير `Pending`، فلا عمل |
| تأكيدان في نفس اللحظة (عودة + webhook) | **قفل على سطر العملية:** داخل المعاملة، تحديث مشروط `Status` من `Pending` إلى `Posted` **قبل** Finance. من يحصل على 0 صفوف ينتظر، ثم يرى `Posted` فيرجع. الـ rollback يعيدها `Pending` تلقائياً (D5) |
| معاملة مكررة في Payment | `CheckSuccessPayment` يفحص `TransactionIsExist(gateway, transactionId)` الموجود قبل الإضافة (إصلاح G2) |
| نفس الفاتورة في جلستين | قاعدة التداخل في الخطوة 2 من 4.5 |

### 4.9 الأمان

1. **الملكية:** `CompanyId` من التوكن (موجود في `PreviewAsync`)، وفواتير المبيعات فقط (موجود).
2. **المبلغ للمزوّد** يحسبه الخادم دائماً.
3. **لا بيانات بطاقة:** صفحة الدفع عند المزوّد، ونحفظ فقط رقم المعاملة عند المؤلف (PCI DSS، R4).
4. **روابط العودة** من الإعدادات، لا من الواجهة.
5. **الـ webhook (المرحلة 2):**
   - توقيع المزوّد بسرّ محفوظ مشفّراً في `PaymentGateway`.
   - المؤسسة من `orgDb` المشفّر في بيانات الجلسة (موجود عند المؤلف).
   - بلا `[Authorize]`، مع رفض أي طلب بتوقيع غير صحيح.
6. **الأخطاء:** رسائل آمنة بلا نص المزوّد ولا أسرار (R10).
7. **الإلغاء العكسي:** يُمنع `reverse` لعملية دفعت عبر بوابة إلكترونية. العكس في الـ ERP لا يعيد المال للبطاقة، والاسترداد يجب أن يمر عبر المزوّد (D9).

### 4.10 عدد الاستعلامات (تقدير)

| المرحلة | الاستعلامات |
|---|---|
| الدفع | تكلفة `PreviewAsync` الحالية، + 1 فحص التداخل، + 1 Series، + 1 حفظ `Initiated`. ثم في Payment: 1 البوابة، + 1 البحث عن طلب سابق، + 1 حفظ الطلب مع أسطره، + **1 طلب HTTP للمزوّد**، + 1 تحديث الطلب. ثم 1 تحديث `Pending` |
| التأكيد | 1 قراءة العملية. ثم في Payment: 1 البوابة، + 1 الطلب النشط، + **1-2 طلب HTTP للمزوّد**، + 1 فحص المعاملة، + 1 حفظ المعاملة وربط الأسطر. ثم 1 القفل، + تكلفة ترحيل Finance الحالية للموظف، + 1 حفظ |
| القائمة | **0 إضافي**، بلا أسطر Payment ولا HTTP |
| `GET {id}` | **0 إضافي** في المرحلة 1 |

---

## 5. كل الحالات

| # | الحالة | المتوقع |
|---|---|---|
| CS1 | فاتورة واحدة، المبلغ كامل، الدفع نجح | `Pending` ثم `Posted`، والفاتورة مغلقة |
| CS2 | ثلاث فواتير بعملة واحدة، المبلغ كامل | سطر لكل فاتورة في `PaymentTransactionLines`، وتسوية واحدة |
| CS3 | مبلغ جزئي | التوزيع حسب تاريخ الاستحقاق، والباقي يبقى مفتوحاً على الفاتورة الأخيرة |
| CS4 | فواتير بعملتين في دفعة واحدة | رفض: «اختر فواتير بعملة واحدة» (D1) |
| CS5 | مبلغ أكبر من المفتوح | رفض عند الدفع (D2) |
| CS6 | فاتورة ليست للعميل، أو ليست مرحّلة، أو ليست فاتورة مبيعات | رفض (موجود) |
| CS7 | البوابة غير نشطة، أو Offline، أو ليست إلكترونية | رفض قبل الدفع |
| CS8 | ربط حساب البوابة في Finance غير موجود | رفض قبل الدفع برسالة إعداد واضحة (R5). **محجوب عند Finance** (F2)؛ حتى ذلك الحين يظهر عند التأكيد كـ `PostingFailed` |
| CS9 | المزوّد رفض إنشاء الجلسة | `Failed`، ورسالة آمنة |
| CS10 | ضغط الدفع مرتين بنفس الاختيار | نفس الرابط ونفس العملية |
| CS11 | دفع ثانٍ لفاتورة في عملية `Pending` أخرى | رفض (D7) |
| CS12 | العميل عاد من صفحة النجاح | `confirm` يسأل المزوّد، و`Posted` |
| CS13 | العميل عاد إلى صفحة النجاح بلا دفع فعلي (تلاعب بالرابط) | المزوّد يقول لم يُدفع، فتبقى `Pending` (R8) |
| CS14 | `confirm` مرتين | الثانية ترجع `Posted` بلا ترحيل جديد |
| CS15 | عودة المتصفح + webhook في نفس اللحظة | ترحيل واحد فقط (القفل) |
| CS16 | المزوّد: الدفع فشل | `Failed`، والأرصدة لم تتغير |
| CS17 | العميل ألغى عند المزوّد | `cancel` يتحقق، ثم `Cancelled` |
| CS18 | الجلسة انتهت ولم يُدفع | `Expired` عند أول قراءة أو دفع جديد |
| CS19 | الجلسة قريبة من الانتهاء ودُفعت في آخر لحظة | السؤال قبل `Expired` يكتشف الدفع، فـ `Posted` |
| CS20 | دفع الموظف الفاتورة نفسها قبل تأكيد العميل | `Posted`، والمبلغ كله on-account للعميل (المال لا يضيع) |
| CS21 | فاتورة أُلغيت قبل التأكيد | نفس CS20 |
| CS22 | مبلغ المزوّد أو عملته تختلف عن الطلب | `PostingFailed` مع السبب، بلا ترحيل تلقائي |
| CS23 | Finance فشل (فترة مغلقة اليوم، ربط ناقص، خطأ تقني) | `PostingFailed`، والمعاملة مسجّلة في Payment |
| CS24 | إعادة المحاولة بعد CS23 | `confirm` يرحّل بلا سؤال المزوّد مرة ثانية، ثم `Posted` |
| CS25 | موظف يحاول بوابة إلكترونية | رفض: «Online payments are not supported yet.» (يبقى كما هو) |
| CS26 | عكس عملية إلكترونية | رفض (D9) |
| CS27 | زبون يحاول إرفاق ملفات | رفض (مطبَّق اليوم) |
| CS28 | طلب Order عادي بلا أسطر | يعمل كما هو اليوم بالضبط |
| CS29 | Stripe (قبل إصلاح G3) | مقارنة المبلغ تفشل، فـ `PostingFailed`. **لا يُستعمل Stripe قبل إصلاح Payment** |
| CS30 | العميل أغلق المتصفح بعد الدفع ولم يعد | يبقى `Pending` حتى أول قراءة، أو حتى الـ webhook (المرحلة 2). هذا حدّ المرحلة 1 |

---

## 6. ما في Commerce (مراحل صغيرة، كل مرحلة بعد «طبق»)

| المرحلة | العمل | الملفات |
|---|---|---|
| S1 | السماح بالبوابة الإلكترونية **للعميل فقط**، مع قواعد العميل (عملة واحدة، طريقة واحدة، لا on-account، لا تداخل) | Helper: `ValidatePaymentGateway` و`ValidatePaymentOperation` |
| S2 | مسار الدفع داخل `DatabaseAdd`: حفظ `Initiated`، ثم `ProcessRequest` خارج المعاملة، ثم `Pending` أو `Failed`، و`PaymentUrl` في الرد | Service + DTO |
| S3 | `confirm`: سؤال المزوّد، ثم القفل، ثم الترحيل، ثم `Posted` أو `PostingFailed` | Service + Controller |
| S4 | `cancel`، والانتهاء الكسول | Service + Controller |
| S5 | منع `reverse` للعمليات الإلكترونية | Service |
| S6 | (المرحلة 2) نقطة webhook في Commerce تتحقق عبر Payment ثم تستدعي نفس `confirm` | Controller، بعد Payment P5 |

---

## 7. ما في Payment (بطريقة المؤلف)

| # | العمل | السبب |
|---|---|---|
| P1 | الكيان `PaymentTransactionLines`، وnavigation في `PaymentRequests` و`PaymentTransactions`، و`DbSet` في OrgDb | الجدول (القسم 4.2)، والـ Migration منك |
| P2 | `PaymentTransactionLineDto`، والقوائم في `PaymentRequestsDto` و`PaymentTransactionsDto`، والـ Profile | حفظ الأسطر مع الطلب عبر `PaymentRequestsService.Add` الموجود |
| P3 | `CheckSuccessPayment`: فحص `TransactionIsExist` قبل الإضافة، وربط أسطر الطلب بالمعاملة الجديدة في نفس الحفظ | G2 + ربط الأسطر |
| P4 | Stripe: قسمة المبلغ حسب خانات العملة، و`UnitAmount` حسب خانات العملة | G3، G4 |
| P5 | (المرحلة 2) webhook حقيقي: توقيع، والمؤسسة من `orgDb` المشفّر، ونتيجة موحّدة يقرؤها Commerce | G5 |
| P6 | رسالة خطأ آمنة في `ProcessRequest`، مع حفظ نص المزوّد في `PaymentLogs` فقط | G8، R10 |

**ملاحظة عملية:** Commerce يستعمل Payment كحزمة NuGet (`26.1212.3147`). الاستعمال المحلي (`<Reference>`) معلّق في `ITM.Core.Commerce.csproj:51`. أي تغيير في Payment أو OrgDb يحتاج نشر حزمة جديدة، أو تفعيل المرجع المحلي مؤقتاً للتجربة.

---

## 8. ملاحظات لمطوّر Finance (معلّقة، شرح بسيط، بلا طلب دوال)

- **F1:** أي ربط حسابات يجب أن تستعمله دفعة البوابة الإلكترونية؟
  - (أ) `FinancialPayment` بطريقة `CreditCard` وحسابها الافتراضي، كطريق الموظف.
  - (ب) حدث `PaymentReceived` بنوع `GATEWAY`، كطريق الطلبات.

  نحن نحتاج (أ)، لأنها تعطي بنداً مفتوحاً للتسوية على عدة فواتير، ولرصيد on-account. مسار الطلبات (ب) يسوّي فاتورة واحدة.
- **F2:** التاسك يطلب رفض الدفع **قبل** الذهاب للمزوّد إن لم يكن الربط معدّاً. هل توجد طريقة لمعرفة الحساب الافتراضي لـ `CreditCard` (أو للبوابة) بلا ترحيل؟
- **F3:** في SAP B1 تذهب دفعة البطاقة إلى حساب **مقاصة**، ثم تُنقل إلى البنك عند التحويل من المزوّد مع العمولة. يوجد `FinanceEventType.GatewaySettlement` لذلك. هذا خارج نطاقنا الآن.

---

## 9. القرارات المطلوبة منك

| # | القرار | توصيتي |
|---|---|---|
| D1 | عملة واحدة لكل دفع إلكتروني؟ (الـ mockup يعرض مبلغاً لكل عملة) | **نعم.** جلسة المزوّد بعملة واحدة، وعدة جلسات تعني عدة دفعات وحالات نصف ناجحة |
| D2 | يُسمح للعميل بمبلغ جزئي؟ وبمبلغ أكبر من المفتوح؟ | **الجزئي نعم** (الـ mockup)، **والأكبر لا** (التاسك: «فواتيره فقط») |
| D3 | نوع رأس الطلب لعملية متعددة المستندات | **إضافة `DocumentType.PaymentOperation`** بموافقة المؤلف |
| D4 | الأسطر مربوطة بالطلب والمعاملة، أم بالمعاملة فقط؟ | **بالاثنين.** Payment يعرف ماذا يُدفع حتى مع الـ webhook والمزامنة |
| D5 | منع الترحيل المزدوج: تحديث مشروط، أم فهرس فريد؟ | **التحديث المشروط** (قاعدة «لا فهارس») |
| D6 | المرحلة 1 بلا webhook، مع التأكيد عند العودة، والتأكيد الكسول عند القراءة؟ | **نعم**، والـ webhook في المرحلة 2 بعد P5 |
| D7 | فاتورة في عملية `Pending` أخرى | **رفض** حتى تنتهي أو تُلغى، مع إعادة نفس الرابط لنفس الاختيار |
| D8 | طريقة Finance للبوابة | **`CreditCard` + الحساب الافتراضي**، بانتظار جواب F1 |
| D9 | عكس عملية إلكترونية | **منع** حتى يوجد استرداد عبر المزوّد |
| D10 | من ينفّذ تعديلات Payment (P1-P6)؟ | أنا على D: بعد «طبق»، أو مطوّر Payment |

---

## 10. خارج النطاق (مذكور حتى لا يُنسى)

- الاسترداد (Refund)، والاعتراض على الدفع (Chargeback)، وتسوية المزوّد مع البنك (`GatewaySettlement`).
- البطاقات المحفوظة، والدفع المتكرر.
- عامل خلفي للانتهاء والمزامنة (`FetchTransactionsAndSave` موجود عند المؤلف ويصلح لاحقاً).
- الأقساط، إن كانت بنود Finance فيها أقساط. يُضاف حينها حقل للقسط في `PaymentTransactionLines` وفي `PaymentOperationLine`.
- الدفع الإلكتروني للموظف نيابة عن العميل (رابط دفع يُرسَل للعميل).
