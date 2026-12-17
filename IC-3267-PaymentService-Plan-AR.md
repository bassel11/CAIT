# IC-3267 — خطة خدمة الدفع الجديدة في Commerce (PaymentOperation)

**التاريخ:** 2026-12-16. **النوع:** خطة للنقاش فقط. لا كود ولا تغيير على D: قبل «طبق». الـ Migration تنفّذها أنت.

**المصادر (قرأتها اليوم بالإصدارات المستعملة فعلاً):**
- Commerce على D:، فرع `Start-BulkPayment-Modification` عند `b95eae3`.
- OrgDb: المصدر على D: (`75f7826`) والحزمة `26.1215.3160`.
- Finance `26.1211.3136`. فككت كود: OpenItem، Reconciliation، FinancialPayment، PostingEngine، FiscalYear، AccountDetermination.
- Storage `26.1211.3128`، وPayment `26.1212.3147` (المصدر على D:)، وOrganization `26.1215.3162`.
- الـ mockup `bulk-invoice-payment-v3 1.html` (1050 سطراً)، ونص القصة، وملف التحليل `IC-3267-BulkPayment-Analysis-AR.md`.

**الرموز:** ✅ في المرحلة 1 · 🟡 في المرحلة 2 · ⛔ محجوب بالبيانات أو بطرف آخر · 🖥 في الواجهة فقط.

---

## 0. الخلاصة

1. **بنية المستندات العامة لا تصلح للدفعة** (القسم 2).
   - المقترح: أربعة جداول صغيرة خاصة، بنفس نمط الكاتب (`Entity` + `BusinessService<Dto,Entity>`).
   - مع إعادة استعمال كل الموجود: Finance للمحاسبة، و`Activity` للتدقيق، و`Asset` للمرفقات، و`Series` للترقيم.
2. **الاسم `PaymentOperation` لا `Payment`.**
   - `ITM.Core.Payment` اسم namespace. أي كلاس اسمه `Payment` داخل `ITM.Core.*` سيُقرأ كـ namespace، ولن يُبنى الكود.
   - و«payment operation» هو لفظ القصة والـ mockup نفسه.
3. **خدمة واحدة ومتحكم واحد `api/PaymentOperations`** للتابات الثلاثة: الموظف، والعميل، والسجل.
   - العميل يستعمل نفس النقاط.
   - النطاق يُحدَّد من `CompanyId` في التوكن، كما في كل Commerce.
4. **المحاسبة كلها في Finance.** لكل مجموعة (اتجاه + عملة):
   - دفعة `FinancialPayment` لكل طريقة.
   - وتسوية واحدة.
   - **الباقي (on-account) يبقى مفتوحاً على الدفعة نفسها** كرصيد غير مخصّص، بلا DownPayment.
5. **منطق IC-2973 الحالي يُنقل إلى الخدمة الجديدة، ولا يُكرَّر** (القسم 12).
6. **حل الموضوع 5 (رؤية التوزيع):**
   - عملية `calculate` تُرجع التوزيع سطراً سطراً قبل الحفظ.
   - والدفعة المحفوظة تحمله بعد الحفظ.
7. **ثلاثة أشياء محجوبة بالبيانات لا بالكود:** الخصم النقدي، والأقساط، وجهة المورّد (القسم 14).
   - نبني حقولها ومنطقها، وتبقى فارغة حتى تتوفر البيانات.
8. **الواجهة تستطيع البدء فوراً** على العقد في القسم 6.

---

## 1. حقائق جديدة وجدتها اليوم وتغيّر التصميم

**N1 — بنود Finance المفتوحة بالعملة المحلية فقط.**
- المصدر: `OpenItemDto`، الأسطر 61-102.
- لا عملة على البند. يوجد فقط `DocumentCurrencyCode` و`DocumentExchangeRate`، مأخوذان من القيد.
- **الأثر:** كل مبلغ نرسله للتسوية يجب أن يكون بالمحلية. **الكود الحالي يرسله بعملة المستند** (القسم 13، B1).

**N2 — `PostAsync(ReconcileItems)` بتاريخ اليوم دائماً وبلا فروق.**
- المصدر: `PostingEngineService`، الأسطر 2095-2140.
- يبني داخلياً `ReconciliationDto{ IsAutoLink = true, ReconciliationDate = ClearingDate = UtcNow }`، ثم `ConfirmAsync`.
- يعمل بنوع `PartialApplication` فقط.
- **الأثر:** تاريخ الترحيل المختار لا يصل إلى التسوية، والخصم وفرق العملة غير ممكنين بهذا المسار.

**N3 — المسار المباشر يقبل التاريخ والأزواج والفروق.**
- المسار: `ReconciliationService.Add` ثم `ReconciliationSettlementService.ConfirmAsync`.
- المصدر: `ReconciliationSettlementService`، الأسطر 59-60، و`VarianceType`.
- يقبل التاريخ، وأزواجاً صريحة (دائن ← فاتورة)، و`FullClose` مع فرق من نوع Discount / FXGain / FXLoss / BankCharge.
- **الأثر:** هذا المسار يحقق ربط الإشعار بفاتورته، والخصم النقدي، وفرق العملة، ورسوم البنك.

**N4 — الفروق تحتاج إعداداً في Finance.**
- المصدر: تقرير Finance، القسمان 2 و9.
- المطلوب: رموز الأسباب (DISC-AR/AP، FXG/FXL)، ومخطط SETTLEMENT (ينقصه `Purpose = Settlement` في البذرة)، وقاعدة الموافقة.
- **بلا قاعدة موافقة يُطلب الاعتماد،** فيُعلَّق الفرق ويُحجب البند.
- **الأثر:** ملاحظة لمطوّر Finance.

**N5 — `FinancialPaymentService.Add` يحتاج ربطاً لكل طريقة دفع.**
- المصدر: `FinancialPaymentService` و`EventToJEMappingService`.
- يرحّل حدث TREASURY، و`EventSubType` = اسم الطريقة (`CASH`، `BANKTRANSFER`، `CREDITCARD`).
- يحتاج `EventToJournalMapping` مطابقاً تماماً. البذرة فيها فقط `PaymentSent` بلا نوع فرعي.
- **الأثر:** خطر على الكود الحالي أيضاً، لأنه لم يُجرَّب على الـ API. يجب التأكد من الإعداد.

**N6 — حدود دفعة Finance.**
- المصدر: `FinancialPayment`.
- طريقة واحدة، وحساب واحد، وعملة واحدة لكل دفعة.
- `PaymentDate` = تاريخ الترحيل = تاريخ المستند.
- لا رسوم بنك، ولا تاريخ تحويل.
- **الأثر:** الحقول الإضافية تُحفظ عندنا.

**N7 — Finance يتجاهل سعر الصرف المرسل.**
- المصدر: `JournalEntryService.ResolveRateToLocalAsync`.
- يستعمل دائماً `rate(local) / rate(currency)`، من آخر سعر ≤ تاريخ الترحيل، ويبحث حتى 12 شهراً إلى الوراء.
- **الأثر:** «السعر المحلي القابل للتعديل» لا يقبله الـ ERP اليوم. ولا نستبدله بصمت (القسم 7.4).

**N8 — ترتيب العكس.**
- المصدر: تقرير Finance، القسمان 2 و3.
- `CancelAsync(id, date)` للدفعة موجودة في الخدمة فقط.
- ترفض الإلغاء إذا سُوّي بند الدفعة بتسوية غير تلقائية.
- يجب أولاً عكس أسطر التسوية: `ReconciliationCorrectionService.ReverseItemAsync` أو `ReverseAsync`.
- **الأثر:** يحدد ترتيب العكس (القسم 9).

**N9 — تمييز الـ DP عن الدفعة غير المخصّصة جزئي.**
- المصدر: تقرير Finance، القسمان 1 و3.
- الدفعة المقدمة بند `IncomingPayment` بمرحلة `Interim` **فقط إذا كانت مربوطة بطلب**.
- غير ذلك تكون `Final`، مثل الدفعة غير المخصّصة.
- **الأثر:** التمييز بالمرحلة جزئي، ومشكلة P2 باقية.

**N10 — لا بيانات لجهة الصادر.**
- المصدر: Commerce على D:، `PurchaseInvoiceService.cs:372`.
- ترحيل فاتورة الشراء ما زال قيداً يدوياً، بحساب مورّد مكتوب في الكود، وبلا شريك.
- إشعار المورّد لا يُرحَّل.
- **الأثر:** الاتجاه Outgoing وBoth بلا بيانات.

**N11 — `Activity` يصلح للتدقيق.**
- المصدر: `Models/Activity.cs`.
- فيه: `ActivityType`، و`ActivityLinkedObjectType` (`EntityType`)، و`ActivityLinkedObjectId`، و`Description`، و`AdditionalDetails`، و`Result`، و`OutcomeCode`.
- **الأثر:** لا حاجة لجدول تدقيق جديد.

**N12 — حدود Storage.**
- المصدر: تقرير Storage.
- لا حد لحجم الملف، ولا نطاق شركة.
- `IsPrivate` و`DisplayName` مهملان.
- `LinkAssetToEntity` يربط فقط إذا كان `RelatedObjectId` فارغاً.
- **الأثر:** فحص الحجم والنوع يكون عندنا.

**N13 — لا تأكيد دفع إلكتروني من الخادم.**
- المصدر: Payment على D:.
- لا webhook حقيقي: `cp-payment` نسخة أولية، وخلف `[Authorize]`.
- `CheckSuccessPayment` يضيف معاملة جديدة في كل استدعاء.
- **الأثر:** PAY-18 محجوب عند مطوّر Payment.

**N14 — `PaymentGroup` غير موجود في أي مكان.**
- المصدر: بحث كامل في المصدر والحزم.
- «Payment group» في الـ mockup تعني مجموعة (اتجاه + عملة).
- **الأثر:** لا علاقة له بأي جدول قديم.

---

## 2. هل نستعمل بنية المستندات العامة؟

### 2.1 كيف تُخزَّن المستندات اليوم

- **كل نوع مستند = 5 جداول:**
  - `Document<L,A,E,C>` كلاس عام مفتوح.
  - الجداول: رأس، وأسطر، وعناوين، ومصاريف، وأسطر خاصة.
  - بلا جدول مشترك ولا discriminator.
- **السطر مبني للمنتجات:** `DocumentLine<D>` فيه كمية وأسعار وضريبة وكفالة، و`WarehouseId` **غير قابل للفراغ**.
- **`Notes` في الرأس 100 حرف فقط.**
- **التفرّع على `DocumentType`:**
  - أكثر من 260 إشارة في أكبر أربعة ملفات: DocumentTypeExtensions (95)، وCartServices (87)، وDocumentService (51)، وDocumentCopyHelper (28).
  - بعضها يعامل النوع المجهول كـ Quotation بصمت (`DocumentHelper.cs:678-697`).
- **السابقة:** الـ DownPayment كنوع مستند اضطر لملء أعمدة لا معنى لها، ونسخ أسطر الفاتورة (`DownPaymentService.cs:262-376`).

### 2.2 مقارنة الخيارات

| المعيار | A: نوع مستند جديد | B: Finance فقط، بلا جداول | **C: جداول خاصة بنمط الكاتب (مقترح)** |
|---|---|---|---|
| عدد الجداول | 5، وأغلب أعمدتها فارغة | 0 | 4 |
| الاتجاه Both، والمجموعات، والطرق المتعددة | لا مكان لها | لا. Reconciliation بلا عملة ولا مرجع ولا ملاحظات | نعم |
| التواريخ الثلاثة، والمرجع، والملاحظات الطويلة، والمرفقات | جزئياً (Notes 100) | لا | نعم |
| سجل المحاولات الفاشلة، وجلسات العميل قبل الترحيل | لا | لا. لا شيء في Finance قبل الترحيل | نعم |
| خطر كسر الموجود | عالٍ (أكثر من 260 موضع تفرّع) | لا شيء | لا شيء |
| التكرار | أسطر منتجات وهمية | — | لقطات صغيرة فقط: الرقم والمبالغ |
| السرعة | قراءة 5 جداول | عدة قراءات من Finance لكل سجل | رأس + 3 جداول أبناء |

### 2.3 ما نأخذه من نمط الكاتب في الخيار C

- **الأساس `Entity`:** Guid Id، و`CreateDate`، و`UpdateDate`، و`CreatedBy`، و`UpdatedBy`، و`Version`.
- **`BusinessService<Dto,Entity>`:**
  - `Select(QueryPayload)` بالفلاتر والترتيب والصفحات، و`Get`، و`Add`.
  - الصلاحيات `[ActionMetadata]`.
  - سجل `EventRegistry` يُكتب تلقائياً.
- **التسجيل والمتحكم:**
  - الخدمة خاصية lazy في `CommerceServiceContext`.
  - المتحكم على `ITMControllerBase`، مع `[Authorize]` و`[Authorize(Policy = "XApiKeyScheme")]`.
- **الترقيم:** `SeriesHelper.GetSeriesNumber(..., EntityType.PaymentOperation)`، كما `FinancialPayment` (`EntityType 122`).
- **الـ enums:** في `OrgDb/Enums`، وتُخزَّن int.

---

## 3. الجداول (كيانات فقط؛ الـ Migration منك)

**المكان:** مصدر OrgDb على D:. بعدها تُنشر حزمة OrgDb جديدة، وتُرفع نسختها في Commerce.

### 3.1 `PaymentOperation` (الرأس = «Payment details» + السجل)

| الحقل | النوع | العنصر في الـ mockup | ملاحظة |
|---|---|---|---|
| `SeriesId`, `SeriesNumber` | Guid?, string(50) | رقم السجل | مثل PAY-… |
| `Source` | `PaymentOperationSource` | التاب | Employee / Customer |
| `Direction` | `PaymentOperationDirection` | Direction | Incoming / Outgoing / Both |
| `Status` | `PaymentOperationStatus` | Status | القسم 3.5 |
| `CompanyId` | Guid | Business partner | اسم Commerce؛ Finance تسميه `BusinessEntityId` |
| `CompanyName`, `CompanyCode` | string | — | لقطة مثل المستندات، لسرعة السجل |
| `PostingDate` | DateTime | Posting date | = `FinancialPayment.PaymentDate` |
| `DueDate` | DateTime | Due date | يُحفظ عندنا فقط (Q32) |
| `DocumentDate` | DateTime | Document date | يُحفظ عندنا فقط |
| `OnAccountCurrencyId` | Guid? | Currency for on-account only | |
| `ReferenceNumber` | string(100)? | Reference | |
| `Notes` | string(1000)? | Notes | الطول للنقاش (D13) |
| `IdempotencyKey` | string(100)? | ترويسة الطلب | فريد؛ يمنع الترحيل مرتين |
| `ErrorMessage` | string? | — | لحالتي Failed وPostingFailed |
| `ReversedBy`, `ReversedAt`, `ReversalReason` | Guid?, DateTime?, string? | Reverse | |
| `Groups` | قائمة | — | |

### 3.2 `PaymentOperationGroup` (مجموعة الاتجاه + العملة = «payment group» في الـ mockup)

| الحقل | النوع | ملاحظة |
|---|---|---|
| `PaymentOperationId` | Guid | |
| `Direction` | `FinancialPaymentDirection` (من Finance) | Incoming=1 / Outgoing=2؛ إعادة استعمال |
| `CurrencyId` | Guid | |
| `PaymentAmount` | decimal | Cash/payment amount |
| `ExchangeRate` | decimal | سعر الـ ERP إلى المحلية، المستعمل فعلاً |
| `SystemExchangeRate` | decimal | للعرض فقط |
| `GrossAmount`, `DiscountAmount`, `CreditAmount`, `NetDueAmount`, `AppliedAmount`, `OnAccountAmount`, `RemainingAmount`, `BankChargesAmount` | decimal | لقطة من نتيجة الحساب |
| `FxDifferenceEstimate` | decimal? | بالمحلية؛ تقديري |
| `ReconciliationId` | Guid? | التسوية في Finance |
| `Lines`, `Methods` | قوائم | |

### 3.3 `PaymentOperationLine` (المستندات المختارة والتوزيع = الموضوع 5)

| الحقل | النوع | ملاحظة |
|---|---|---|
| `PaymentOperationGroupId` | Guid | |
| `Kind` | `PaymentDocumentKind` | Invoice / CreditMemo / UnappliedPayment / JournalCredit / DownPayment |
| `DocumentId` | Guid | = `OpenItem.SourceDocumentId`: فاتورة، أو إشعار، أو دفعة Finance، أو قيد |
| `OpenItemId` | Guid? | بند Finance؛ فارغ قبل الترحيل في جلسة العميل |
| `DocumentNumber` | string | لقطة للعرض |
| `DueDate` | DateTime? | |
| `OpenAmount` | decimal | الرصيد عند الاختيار، لكشف التغيّر |
| `RequestedAmount` | decimal? | فارغ = تلقائي |
| `DiscountAmount`, `CreditAmount`, `CashAmount` | decimal | للفواتير |
| `UsedAmount` | decimal | للدائنات والأرصدة |
| `RemainingAmount` | decimal | الرصيد بعد الدفعة |
| `LinkedDocumentId` | Guid? | الفاتورة المرتبطة بالإشعار |

### 3.4 `PaymentOperationMethod` (تقسيمات طرق الدفع)

| الحقل | النوع | ملاحظة |
|---|---|---|
| `PaymentOperationGroupId` | Guid | |
| `FinancialPaymentMethod` | enum من Finance | Cash / BankTransfer / CreditCard؛ Check مرفوض |
| `GLAccountId` | Guid? | الحساب |
| `Amount` | decimal | |
| `ReferenceNumber` | string(100)? | Bank reference / Method reference / Processor reference |
| `TransferDate` | DateTime? | إلزامي للتحويل |
| `BankCharges` | decimal | ≥ 0، ومنفصلة |
| `ChargeBearer` | `PaymentChargeBearer?` | Company / BusinessPartner |
| `PaymentGatewayId` | Guid? | للعميل (الدفع الإلكتروني) |
| `FinancialPaymentId` | Guid? | دفعة Finance بعد الترحيل |

**لماذا نحفظ الطريقة والمبلغ والحساب رغم وجودها في Finance؟**
- المحاولة الفاشلة، وجلسة العميل قبل النجاح، **لا دفعة Finance لهما**. والسجل يجب أن يعرضهما.
- هذا الجدول هو «الطلب» نفسه، وFinance هو «النتيجة».

### 3.5 الـ enums الجديدة (في OrgDb/Enums)

| enum | القيم |
|---|---|
| `PaymentOperationDirection` | Incoming=1, Outgoing=2, Both=3 (نفس أرقام Finance، مع Both) |
| `PaymentOperationSource` | Employee=1, Customer=2 |
| `PaymentOperationStatus` | Initiated=1, Pending=2, Posted=3, Failed=4, Cancelled=5, Expired=6, PostingFailed=7, CompensationRequired=8, Reversed=9 |
| `PaymentDocumentKind` | Invoice=1, CreditMemo=2, UnappliedPayment=3, JournalCredit=4, DownPayment=5 |
| `PaymentChargeBearer` | Company=1, BusinessPartner=2 |

**قيم تُضاف إلى enums موجودة:**
- `EntityType.PaymentOperation = 153`: للترقيم ولربط `Activity`، مع سطر Series مثل FinancialPayment.
- `AssetRelatedObject.PaymentOperation = 24`: للمرفقات.

**الحالات حسب القصة:**
- الموظف: Posted / Failed / CompensationRequired / Reversed.
- العميل: Initiated / Pending / Posted / Failed / Cancelled / Expired / PostingFailed.
- enum واحد يجمع القائمتين بلا تكرار.

### 3.6 ما لا ننشئه (نعيد استعماله)

| الحاجة | نستعمل | لماذا لا جدول جديد |
|---|---|---|
| سجل التدقيق (Audit trail) | `Activity` مع `ActivityLinkedObjectType = PaymentOperation` | فيه النوع، والوصف، والتفاصيل، والنتيجة، والوقت، والمستخدم |
| المرفقات | `Asset` مع `AssetRelatedObject.PaymentOperation` | يربط بالمعرّف والنوع |
| أزواج (دائن ← فاتورة) | أسطر `Reconciliation` في Finance | تُقرأ بـ `ReconciliationId` |
| جلسة المزوّد | `PaymentRequests` في Payment، مع `DocumentId = PaymentOperation.Id` | موجودة ومستعملة للطلبات |
| أحداث المزوّد | الحالة في الرأس، وفحص «مرحّلة مسبقاً» | يكفي لمنع الترحيل مرتين |
| الأقساط والخصم النقدي | لا شيء (محجوب) | لا بيانات مصدر لهما |

---

## 4. ماذا يحدث في Finance لكل عملية

لكل مجموعة (اتجاه + عملة):

1. **دفعة `FinancialPayment` لكل طريقة دفع، بالمبلغ الكامل للطريقة.**
   - الحقول: `Direction`، و`BusinessEntityId = CompanyId`، و`PaymentDate = PostingDate`، و`Amount`، و`CurrencyId`، و`FinancialPaymentMethod`، و`GLAccountId`، و`ReferenceNumber`، و`Remarks = Notes`.
   - **بلا allocations**، كي لا يسوّي Finance تلقائياً.
2. **تسوية واحدة للمجموعة:**
   - تضم الفواتير المدفوعة، والدائنات المستعملة، والدفعات الجديدة.
   - **بالمبالغ المحلية** (N1).
3. **الباقي (on-account):**
   - يبقى مفتوحاً على بند الدفعة نفسها.
   - يظهر لاحقاً في البحث كـ «Unapplied payment balance».
   - **لا DownPayment.** هذا يغيّر سلوك IC-2973 (القرار D3).
4. **حالات الفواتير** من نتيجة التسوية، بمنطق `SettleAsync` الحالي:
   - Cleared ← Paid.
   - PartiallyCleared ← PartiallyPaid.
5. **الاتجاه Both:**
   - مجموعتان أو أكثر، لكل واحدة تسويتها.
   - لا صافٍ بين الاتجاهين. Finance أصلاً يرفض خلط Receivable وPayable في تسوية واحدة.

**مسار التسوية:**
- المرحلة 1: `PostAsync(ReconcileItems)`، وهو الموجود في `SettleAsync`.
- المرحلة 2: المسار المباشر (N3) للتاريخ والأزواج والفروق.
- القرار D5.

**المعاملة:** كل شيء في معاملة واحدة. Commerce وFinance يتشاركان الـ dbContext (`SafeDatabaseFacade`)، فأي فشل يُرجع كل شيء.

---

## 5. نقاط الـ API (متحكم واحد `api/PaymentOperations`)

| # | النقطة | التاسك | العمل | الاستعلامات |
|---|---|---|---|---|
| E1 | `GET settings` | — | تاريخ العمل، والعملة المحلية وعملة النظام، والأنواع المفعّلة، والطرق، وقواعد المرفقات | 1 (OrganizationDetails) |
| E2 | `GET documents` | PAY-02 | البحث (القسم 5.1) | Finance 1/200 + 1 لكل نوع/200 |
| E3 | `GET accounts?method=&currencyId=` | PAY-10 | الحسابات المسموحة للطريقة | 1 (GLAccount) |
| E4 | `POST calculate` | PAY-05/06/07/08/10 | تحقق + توزيع + مجموعات + أسعار. **لا يكتب شيئاً** | مثل E2 + أسعار 1 + فترة 1 + حسابات 1 |
| E5 | `POST` | PAY-14 | نفس E4، ثم ترحيل وحفظ. يُرجع الدفعة كاملة مع التوزيع | E4 + الكتابات |
| E6 | `POST attachments` | PAY-12B | فحص النوع والحجم، ثم `AssetService.UploadAssets`. يُرجع المعرّفات | 1 |
| E7 | `GET` | PAY-19 | السجل عبر `Select` الأساسية: الشريك، والاتجاه، والحالة، والمصدر، والتاريخ، والرقم | 1 لكل صفحة |
| E8 | `GET {id}` | PAY-19 | الدفعة + المجموعات + الأسطر + الطرق + المرفقات + التدقيق | 3-4 |
| E9 | `POST {id}/reverse` | PAY-21 | العكس (القسم 9) | — |
| E10 | `POST checkout` | PAY-16 | جلسة دفع العميل | — |
| E11 | `GET {id}/status` | PAY-18 | حالة جلسة العميل | 1 |

**العميل والموظف بنفس النقاط:**
- النطاق من `_user.CompanyId`، كما في كل Commerce (F1).
- العميل: `Incoming` وفواتير البيع فقط. إذا أرسل `companyId` يخالف توكنه، يُرفض الطلب.
- النقاط E3 وE4 وE5 وE9 للموظف فقط (`_user.CompanyId` فارغ).

**الشريك والعملات:** لا نقاط جديدة. الواجهة تستعمل `Companies` (مع فلتر `Type`) و`Currencies` الموجودة.

### 5.1 E2 — نقطة المستندات بالتفصيل

**المعاملات:**
- `companyId`: إلزامي للموظف.
- `direction`: Incoming / Outgoing / Both.
- `kinds[]`، و`currencyId`، و`dueDateFrom` / `dueDateTo`، و`statuses[]`.
- `search` (بالرقم)، و`page`، و`pageSize`.
- `includeNotPosted`: اختياري.

**الربط: النوع × الاتجاه ← بند Finance ← خدمة Commerce:**

| Kind | Incoming (Receivable) | Outgoing (Payable) | الإثراء من Commerce |
|---|---|---|---|
| Invoice | `SalesInvoice=6` | `PurchaseInvoice=2` | `InvoiceService` / `PurchaseInvoiceService` |
| CreditMemo | `CustomerCreditNote=11` | `VendorCreditNote=12` (لا يُرحَّل اليوم) | `CreditNoteService`، مع ربط الفاتورة من الأسطر |
| UnappliedPayment | `IncomingPayment=9` بمرحلة `Final` | `OutgoingPayment=10` بمرحلة `Final` | `FinancialPaymentService` |
| DownPayment | `IncomingPayment=9` بمرحلة `Interim` | `OutgoingPayment=10` بمرحلة `Interim` | `DownPaymentService`. **معطّل افتراضياً** (القصة) |
| JournalCredit | `ARAdjustment=20` أو debit notes | `APAdjustment=21` | لا شيء. **معطّل افتراضياً** (القصة) |

**الحالات المرجعة:**

| Status | من أين | قابل للاختيار |
|---|---|---|
| `Open` | `OpenItemStatus.Open` | نعم |
| `PartiallyOpen` | `PartiallyCleared` | نعم |
| `Closed` | `Cleared` | لا |
| `NotPosted` | مستند Commerce بلا بند (فقط مع `includeNotPosted`) | لا |
| `Unavailable` | `HasPendingApproval`، أو نوع معطّل، أو عملة غير نشطة، أو مستند Commerce ملغى أو مسودة أو مدفوع | لا، مع `StatusReason` |

- حالة «Select linked invoice first» تقررها الواجهة: الخادم يُرجع `LinkedDocumentIds`.

**فلترة الشريك والاتجاه:**
- Incoming يتطلب `CompanyType` Customer أو Both.
- Outgoing يتطلب Vendor أو Both.
- Both يتطلب Both (Q28).
- **انتبه:** Commerce اليوم يقارن بـ `==` في بعض الأماكن، فيرفض Both (مثل `DraftDocumentService.cs:203`).

**الخطوات (بأسرع ترتيب):**
1. **Finance:** `OpenItemService.Select` صفحة صفحة (200)، بالفلاتر:
   - `BusinessEntityId`.
   - `Side`، أو بدونه في حالة Both.
   - `Status In [Open, PartiallyCleared]`.
   - `SourceType In [...]`.

   **ملاحظة:** `TotalCount` هنا = عدد عناصر الصفحة لا المجموع. لذلك تتوقف الحلقة عند أول صفحة فيها أقل من 200.
2. **Commerce:** لكل نوع، `Select` بفلتر `Id In` (200).
3. **الدفعات غير المخصّصة:** `FinancialPaymentService.Select` بفلتر `Id In`.
4. **الدمج والترتيب:** الدمج بـ `Dictionary` على `SourceDocumentId`. الترتيب بالاستحقاق ثم المعرّف. ثم التقسيم إلى صفحات في الذاكرة.

**الرصيد بعملة المستند:**
- بنسبة `RemainingAmountHelper` الموجودة: `GrandTotal × Outstanding / Original`.
- ونُرجع الرصيد المحلي أيضاً.

**شكل السطر:** القسم 6.1.

---

## 6. العقد للواجهة (تستطيع البدء عليه فوراً)

### 6.1 سطر المستند (E2)

```json
{
  "documentId": "guid", "openItemId": "guid",
  "kind": "Invoice", "direction": "Incoming", "documentType": "SalesInvoice",
  "documentNumber": "INV-…", "documentDate": "2026-12-01", "dueDate": "2026-12-10",
  "currencyId": "guid", "currencyCode": "TRY",
  "grandTotal": 6000.00, "openAmount": 6000.00, "openAmountLocal": 6000.00,
  "status": "Open", "statusReason": null, "isSelectable": true,
  "linkedDocumentIds": [], "linkedDocumentNumbers": [],
  "installment": null, "cashDiscountRate": null, "cashDiscountUntil": null
}
```

### 6.2 طلب الحساب والترحيل (E4 وE5 بنفس الجسم)

```json
{
  "direction": "Incoming",
  "companyId": "guid",
  "postingDate": "2026-12-16", "dueDate": "2026-12-16", "documentDate": "2026-12-16",
  "onAccountCurrencyId": null,
  "referenceNumber": "…", "notes": "…", "attachmentIds": ["guid"],
  "lines": [
    { "documentId": "guid", "kind": "Invoice", "amount": null, "applyCashDiscount": false, "openAmount": 6000.00 },
    { "documentId": "guid", "kind": "CreditMemo", "amount": 950.00, "openAmount": 950.00 }
  ],
  "groups": [
    { "direction": "Incoming", "currencyId": "guid", "paymentAmount": 5050.00, "exchangeRate": null }
  ],
  "methods": [
    { "direction": "Incoming", "currencyId": "guid", "financialPaymentMethod": "BankTransfer",
      "glAccountId": "guid", "amount": 5050.00, "referenceNumber": "…",
      "transferDate": "2026-12-16", "bankCharges": 0, "chargeBearer": "Company" }
  ]
}
```

- `amount` الفارغ = تلقائي: الدائن يُستعمل رصيده كاملاً، والفاتورة تأخذ حسب التوزيع.
- `openAmount` = الرصيد الذي رأته الواجهة. إن اختلف عن الرصيد الحالي، نُرجع خطأ «balance changed after selection».
- `paymentAmount` الفارغ = `netDue`.
- ترويسة `Idempotency-Key` للترحيل. اسمها يُحسم في Q1.

### 6.3 استجابة الحساب (E4)

```json
{
  "isValid": false,
  "errors": [ { "code": "AMOUNT_EXCEEDS_OPEN", "message": "…", "field": "lines[0].amount", "documentId": "guid", "retryable": false } ],
  "warnings": [],
  "groups": [ {
    "direction": "Incoming", "currencyId": "guid", "currencyCode": "TRY",
    "paymentAmount": 5050.00, "exchangeRate": 1, "systemExchangeRate": 0.0307,
    "grossAmount": 6000.00, "discountAmount": 0, "creditAmount": 950.00, "netDueAmount": 5050.00,
    "methodsTotal": 5050.00, "appliedAmount": 5050.00, "onAccountAmount": 0, "remainingAmount": 0,
    "bankChargesAmount": 0, "localPaymentEstimate": 5050.00, "systemPaymentEstimate": 155.04,
    "fxDifferenceEstimate": 0,
    "lines": [ { "documentId": "guid", "kind": "Invoice", "documentNumber": "INV-…", "dueDate": "…",
                 "openAmount": 6000.00, "discountAmount": 0, "creditAmount": 950.00, "cashAmount": 5050.00,
                 "usedAmount": 0, "remainingAmount": 0 } ],
    "methods": [ { "financialPaymentMethod": "BankTransfer", "glAccountId": "guid", "amount": 5050.00 } ]
  } ]
}
```

- هذه الحقول هي بالضبط حقول بطاقة «Allocation and currency summary» الاثنا عشر، ومحتوى نافذة المراجعة.
- **E5** يُرجع نفس الشكل، محفوظاً، مع `id` و`seriesNumber` و`status`.
- إن فشل التحقق في E5، يُرجع 400 بنفس قائمة `errors`.

### 6.4 السجل (E7) وتفصيل الدفعة (E8)

- **E7:** صفوف بالشكل:
  `{ id, seriesNumber, companyName, direction, source, postingDate, status, methods: ["BankTransfer"], groups: [{direction, currencyCode, paymentAmount}], canReverse }`.
- **E8:** الرأس كاملاً، و`groups[].lines[]`، و`groups[].methods[]`، و`attachments[]`، و`audit[] { time, user, type, message, outcome }`.

---

## 7. قواعد الحساب (PAY-05، 06، 07، 08، 10)

- **دالة واحدة** يستدعيها E4 وE5، من داخل دالة الكاتب، بلا طبقة جديدة.
- **تجمع كل الأخطاء**، بدل التوقف عند أول خطأ.

### 7.1 التحقق الأساسي (PAY-05)

- **الشريك:** موجود، ونوعه يناسب الاتجاه.
- **كل مستند:** للشريك نفسه، وللاتجاه نفسه، ونوعه مفعّل، ومرحّل (له بند)، ورصيده > 0، وغير مكرر.
- **المبلغ:** > 0، أي لا صفر (M4)، و≤ الرصيد.
- **لقطة الرصيد:** مطابقة للرصيد الحالي.
- **التواريخ:**
  - التواريخ الثلاثة موجودة.
  - `EnsurePostingDateIsOpenAsync(postingDate)`؛ إن فشل، فالخطأ على الحقل `postingDate`.
- **اكتمال Both:** لكل جهة فاتورة قابلة للدفع أو on-account موجب. الدائن وحده لا يكفي (M6).
- **لا مجموعات فارغة** (M1).

### 7.2 الترتيب والتوزيع (PAY-06 + PAY-07)

لكل مجموعة، والفواتير مرتّبة بالاستحقاق ثم بالمعرّف (Q34):

1. **الخصم النقدي:** إن وُجدت بياناته. اليوم = صفر.
2. **الدائنات المرتبطة** لفواتيرها.
3. **الدائنات الأخرى** بترتيب الاستحقاق.
4. **النقد:** `min(paymentAmount, netDue)`، بترتيب الاستحقاق.
5. **الزائد** = on-account.

- الدائن ذو المبلغ الصريح الذي لا يمكن تطبيقه كاملاً ← خطأ. لا قصّ صامت (M12).
- هذا امتداد لحلقة `FillAmounts` الحالية (min ثم طرح بالاستحقاق)، إلى مستوى المصدر والمجموعة.

### 7.3 الطرق (PAY-10)

- **الطريقة:** BankTransfer / Cash / CreditCard. Check مرفوض.
- **الحساب:** من قائمة E3، ويُعاد التحقق منه عند الترحيل.
- **التحويل البنكي:**
  - `transferDate` إلزامي.
  - `bankCharges ≥ 0`.
  - `chargeBearer` إلزامي إذا وُجدت رسوم.
- **المجموع:** مجموع طرق المجموعة = `paymentAmount`.
- **طريقة بلا مجموعة نشطة** مرفوضة.

### 7.4 الأسعار والمجموعات (PAY-08)

- **سعر الـ ERP:** نفس معادلة Finance: `rate(local) / rate(currency)`، من آخر سعر ≤ تاريخ الترحيل (`ExchangeRateService`).
- **السعر المحلي المُدخل:**
  - Finance يتجاهله (N7).
  - إن اختلف عن سعر الـ ERP، نُرجع خطأ واضحاً: «سيُرحَّل بسعر X».
  - **ولا نستبدله بصمت** (D8).
- **سعر النظام:** للعرض فقط. يجب أن يكون للقراءة في الواجهة (M7).
- **فرق العملة التقديري:**
  - المعادلة: `Σ الفواتير المسوّاة بالمحلي من Finance − Σ الدائنات بالمحلي − النقد × سعر الـ ERP`.
  - للعملة المحلية = 0.
  - يُعرض كتقدير؛ الـ ERP هو المرجع.
- **الدقة:** `CurrencyService.RoundAmountByCurrencyId`، لا منزلتين ثابتتين (M10).

### 7.5 شكل الخطأ (PAY-01)

- الشكل: `{ code, message, field, documentId, retryable }`.
- الأكواد ثابتة بالإنجليزية، مثل:
  - `DOCUMENT_NOT_ELIGIBLE`، `AMOUNT_EXCEEDS_OPEN`، `BALANCE_CHANGED`، `POSTING_PERIOD_CLOSED`.
  - `METHODS_TOTAL_MISMATCH`، `ACCOUNT_NOT_ALLOWED`، `TRANSFER_DATE_REQUIRED`، `RATE_NOT_ACCEPTED`.
- بلا أسرار، وبلا stack trace.

---

## 8. الترحيل (PAY-14) خطوة خطوة

1. إن وُجد `Idempotency-Key` سابق للمستخدم نفسه، نُرجع الدفعة المحفوظة.
2. الحساب الكامل (القسم 7). أي خطأ ← 400 بالقائمة.
3. بداية المعاملة.
4. لكل مجموعة: دفعات Finance (القسم 4، البند 1)، ثم التسوية (البند 2).
5. تحديث حالات الفواتير (البند 4)، بمنطق `SettleAsync`.
6. حفظ `PaymentOperation` بحالة Posted، مع المجموعات والأسطر والطرق ومعرّفات Finance.
7. ربط المرفقات: `LinkAssetToEntity(assetId, operationId, PaymentOperation)`.
8. سطر `Activity` (النوع Add، النتيجة «Posted»).
9. Commit.
   - عند الفشل: Rollback.
   - ثم (D11) نحفظ رأساً بحالة Failed مع الرسالة، خارج المعاملة.

---

## 9. السجل والعكس (PAY-19، PAY-21)

**السجل:**
- E7 وE8 يقرآن من جداولنا، ومن `Activity` و`Asset`.
- لا قراءة من Finance إلا عند طلب التفصيل المحاسبي (أسطر التسوية).

**العكس (E9، للدفعات Posted فقط):**
1. **يُرفض** إذا استُعمل رصيد on-account الناتج عن الدفعة.
   - الفحص: `AppliedAmount` لبند دفعة Finance أكبر مما طبّقته تسويتنا.
   - الرسالة: «Apply or reverse the on-account balance before reversing».
2. عكس أسطر التسوية: `ReconciliationCorrectionService.ReverseItemAsync(reconciliationId, openItemId, reason)` لكل بند.
3. إلغاء كل دفعة: `FinancialPaymentService.CancelAsync(id, date)`.
4. تحديث حالات الفواتير من Finance (`RemainingAmountHelper.SyncAsync`).
5. الحالة Reversed، مع `ReversedBy` و`ReversedAt` و`ReversalReason`. الأصل يبقى.
6. سطر `Activity`.

- **العكس ليس استرداداً عند مزوّد الدفع.**

---

## 10. مسار العميل (PAY-16، PAY-18)

**E2 بنطاق self:** فواتير البيع المرحّلة المفتوحة لشركة العميل فقط.

**E10 checkout:**
1. التحقق:
   - الفواتير فواتيره، والمبالغ صحيحة.
   - عملة واحدة لكل جلسة (Q27).
   - البوابة الإلكترونية المُعدّة (Q18).
2. حفظ `PaymentOperation` (Source = Customer، Status = Initiated)، مع الأسطر، وطريقة تحمل `PaymentGatewayId`.
3. `PaymentGatewayService.ProcessRequest(gatewayId, PaymentRequestsDto{ DocumentId = operation.Id, ... })` يُرجع الرابط. الحالة تصبح Pending.
4. **لا تتغير الأرصدة.**

**PAY-18:**
- التأكيد يجب أن يأتي من خادم المزوّد.
- **محجوب:** الـ webhook في Payment نسخة أولية، وخلف `[Authorize]` (N13).
- عند النجاح: نفس ترحيل القسم 8 (دفعة Finance + تسوية)، والحالة Posted.
- إن فشل ترحيل الـ ERP: الحالة PostingFailed.
- عودة المتصفح لا تغيّر الحالة.

**أخطاء المزوّدين التي وجدتها (لمطوّر Payment):**
- Stripe يحفظ المبلغ بالسنت.
- Square لا يؤكد الدفع أبداً.
- فحص PayPal يقبض المال.
- `CheckSuccessPayment` يكرر المعاملات.

---

## 11. خريطة الـ mockup كاملة

### 11.1 تاب الموظف — Payment details

| العنصر | في الخطة | الحالة |
|---|---|---|
| Direction (Incoming / Outgoing / Both) | الرأس `Direction` + المجموعات | ✅ Incoming؛ ⛔ Outgoing وBoth (N10) |
| Business partner (بحث) | `Companies` الموجودة بفلتر Type | ✅ |
| Posting date | `PostingDate` ← `PaymentDate`، مع فحص الفترة | ✅ (تاريخ التسوية = اليوم حتى المرحلة 2) |
| Due date / Document date | الرأس فقط | ✅ |
| Currency for on-account only | `OnAccountCurrencyId` | ✅ |
| تلميح فترات الترحيل | خطأ `POSTING_PERIOD_CLOSED` على الحقل | ✅ |

### 11.2 لوحة المستندات

| العنصر | في الخطة | الحالة |
|---|---|---|
| Select eligible / Clear / Select all | `isSelectable` | 🖥 |
| خانات الأنواع: Invoices، Credit memos، Unapplied | `kinds[]` + E1 | ✅ |
| Journal credit balances (تحتاج اعتماداً) | `JournalCredit` معطّل | ⛔ القصة تستبعده |
| Down payments (معطّل) | `DownPayment` معطّل | ⛔ القصة (Q39) |
| Document / installment / for linkedTo | `documentNumber`، و`installment = null`، و`linkedDocumentNumbers` | ✅ (الأقساط ⛔ Q3) |
| Direction، Type، Due date | `direction`، `kind`، `dueDate` | ✅ |
| Status | `status` + `statusReason` | ✅ |
| Open balance | `openAmount` (+ `openAmountLocal`) | ✅ |
| Cash discount (x% by date) | `cashDiscountRate` و`cashDiscountUntil` + `applyCashDiscount` | ⛔ لا بيانات (F7، Q7) |
| Amount to apply / use (Auto) | `lines[].amount` | ✅ |
| ملخص الاختيار لكل اتجاه/عملة | في الواجهة، أو من مجموعات E4 | ✅ |

### 11.3 لوحة طرق الدفع

| العنصر | في الخطة | الحالة |
|---|---|---|
| Add method / حذف | `methods[]` | ✅ |
| Fill remaining split amounts | في الواجهة، من `paymentAmount − methodsTotal` | 🖥 |
| النوع transfer / cash / card | `financialPaymentMethod` | ✅ |
| اختيار مجموعة الاتجاه/العملة | `methods[].direction` + `currencyId` | ✅ |
| Account | E3 + `glAccountId` | ✅ (يعتمد على إعداد الحسابات، Q12) |
| Amount | `amount` | ✅ |
| Transfer date، Bank reference | `transferDate`، `referenceNumber` | ✅ |
| Bank charges + المتحمّل | `bankCharges`، `chargeBearer` | ✅ الحفظ؛ 🟡 الترحيل (D7) |
| Method / Processor reference | `referenceNumber` | ✅ |

### 11.4 المرجع والملاحظات والمرفقات

| العنصر | في الخطة | الحالة |
|---|---|---|
| Reference (100 حرف) | `ReferenceNumber` | ✅ |
| Attachments (pdf/png/jpg/jpeg حتى 10MB) | E6 + `attachmentIds` + الربط بعد الحفظ | ✅ |
| Notes | `Notes` | ✅ |

### 11.5 بطاقة Allocation and currency summary (لكل مجموعة)

| العنصر | الحقل | الحالة |
|---|---|---|
| Payment amount | `paymentAmount` | ✅ |
| Rate · local | `exchangeRate` (سعر الـ ERP) | ✅ (التعديل ⛔ N7) |
| Rate · system | `systemExchangeRate` | ✅ للعرض |
| Selected invoice amount | `grossAmount` | ✅ |
| Cash discount | `discountAmount` | ✅ (= 0 حتى تتوفر البيانات) |
| Credits applied | `creditAmount` | ✅ |
| Net due before payment | `netDueAmount` | ✅ |
| Payment methods total | `methodsTotal` | ✅ |
| Applied to invoices | `appliedAmount` | ✅ |
| Unapplied / on account | `onAccountAmount` | ✅ |
| Remaining on selected invoices | `remainingAmount` | ✅ |
| Bank charges (separate) | `bankChargesAmount` | ✅ |
| Local / System payment estimate | `localPaymentEstimate`، `systemPaymentEstimate` | ✅ |
| Estimated FX difference | `fxDifferenceEstimate` | ✅ التقدير؛ 🟡 الترحيل |
| سطر التحقق (أول خطأ + عدد الباقي) | `errors[]` كاملة | ✅ |
| Match payment amount in methods | في الواجهة | 🖥 |

### 11.6 المراجعة والتأكيد

| العنصر | في الخطة | الحالة |
|---|---|---|
| نافذة المراجعة: لكل فاتورة الخصم والدائن والنقد، ولكل مصدر، ولكل طريقة | استجابة E4 | ✅ (= الموضوع 5) |
| الفحوص المسبقة | `errors[]` | ✅ |
| Confirm | E5 | ✅ |
| رقم السجل PAY-… | `SeriesNumber` | ✅ |
| مستندات on-account | باقي دفعة Finance | ✅ |
| إنقاص الأرصدة | Finance | ✅ |

### 11.7 تاب العميل

| العنصر | في الخطة | الحالة |
|---|---|---|
| فواتيره المرحّلة المفتوحة | E2 بنطاق self | ✅ |
| مبلغ الدفع لكل عملة | E10 (Q27: لكل فاتورة أم لكل عملة؟) | 🟡 |
| طريقة «Online payment» | البوابة المُعدّة | 🟡 (Q18) |
| Submit ← Initiated، بلا تغيير في الأرصدة | E10 | 🟡 |
| التأكيد وترحيل الـ ERP | PAY-18 | ⛔ الـ webhook (N13) |

### 11.8 تاب السجل والتدقيق

| العنصر | في الخطة | الحالة |
|---|---|---|
| الصفوف: الرقم، والشريك، والاتجاه، والطريقة، والتاريخ، ومبالغ المجموعات، والحالة | E7 | ✅ |
| Reverse (للدفعات Posted فقط) | E9 | 🟡 |
| منع العكس إذا استُعمل on-account | القسم 9، البند 1 | 🟡 |
| إعادة الأرصدة وإزالة on-account | Finance | 🟡 |
| الحالة Reversed، والأصل يبقى | الرأس | 🟡 |
| Audit trail (رسالة + وقت) | `Activity` | ✅ |

---

## 12. الموجود والجديد والمكرر

| الموجود اليوم | مصيره في الخطة | تكرار؟ |
|---|---|---|
| `POST api/Invoices/payments` + `AddBulkPaymentsAsync` | **يُنقل** منطقها إلى `PaymentOperationService`. النقطة القديمة تُحذف، أو تستدعي الجديدة (D2) | لا تبقى نسختان |
| `BulkPaymentsHelper` (`ValidateLines`، `ValidatePayment`، `ValidateInvoiceToPay`، `ValidateBalance`، `ValidatePaymentMethod`، `GetFinancialPaymentMethod`، `FillAmounts`) | **يُنقل** إلى الخدمة الجديدة. الفحوص تجمع الأخطاء بدل الرمي، و`FillAmounts` يصبح توزيع المجموعة | لا |
| الكلاسات الداخلية `InvoiceToPay`، `Balance`، `PaymentMethod` | تُستبدل بـ DTOs الحساب (القسم 6.3) | لا |
| `BulkPaymentsDto`، `BulkPaymentLinesDto`، `BulkPaymentBalancesDto`، `BulkPaymentMethodDto` | تُستبدل بطلب القسم 6.2. الأرصدة تصبح `lines` بنوعها | لا |
| `RemainingAmountHelper` | **يُستعمل كما هو**، مع التحويل للمحلي عند التسوية | لا |
| `SettleAsync` | **يُنقل**، ويعمل لكل مجموعة وبالمبالغ المحلية | لا |
| إنشاء DownPayment للباقي | **يُلغى.** الباقي يبقى على دفعة Finance (D3) | — |
| `DownPaymentService` ونقاطه | لا يُمس | — |
| مسار الطلب الإلكتروني في `OrderService` | لا يُمس. مسار العميل يستعمل نفس `PaymentGatewayService.ProcessRequest` | لا |
| `Activity`، `Asset`، `Series`، `ExchangeRateService`، `FiscalYearService`، `CurrencyService`، `CompanyService` | **إعادة استعمال** | لا |
| `FinancialPayment`، `Reconciliation`، `OpenItem` | **إعادة استعمال.** نحفظ عندنا الروابط ولقطات صغيرة فقط | لقطات الرقم والمبالغ، مقصودة للسرعة |
| `InvoiceService.Get` و`Select` (RemainingAmount) | لا يُمس | — |

**ما سيكون مكرراً لو لم ننتبه:**
- نقطتا دفع (القديمة والجديدة) بمنطقين مختلفين ← القرار D2.
- جدول أزواج (دائن ← فاتورة) يكرر أسطر Reconciliation ← لا ننشئه.
- جدول تدقيق جديد يكرر `Activity` ← لا ننشئه.
- جدول جلسات يكرر `PaymentRequests` ← لا ننشئه.

---

## 13. ملاحظات على الكود الحالي على D: (b95eae3)

**B1 — المبالغ بعملة خاطئة.**
- `SettleAsync` يرسل المبالغ **بعملة المستند**، وFinance يقارن **بالمحلية** (N1).
- **الأثر:** الفاتورة بعملة غير محلية تُسوّى بمبلغ خاطئ. للعملة المحلية لا أثر.

**B2 — ربط TREASURY.**
- `FinancialPaymentService.Add` لكل طريقة يحتاج ربط TREASURY لكل نوع فرعي (N5).
- **الأثر:** قد يفشل الترحيل كله إن لم يكن الإعداد موجوداً. لم يُجرَّب على الـ API.

**B3 — رسالة Check متناقضة.**
- `BulkPaymentsHelper.cs:158` يذكر Check في الرسالة، والأسطر 160-161 ترفض الشيكات.
- **الأثر:** رسالة متناقضة، من commit `b95eae3`.

**B4 — R3.**
- إغلاق الفاتورة المدفوعة يمنع Copy To.
- **الأثر:** ينتظر قرارك.

**B5 — `ChangeTracker.Clear()`.**
- عند الفشل، `PostAsync(ReconcileItems)` يستدعي `ChangeTracker.Clear()` على الـ dbContext المشترك.
- **الأثر:** الكيانات المتتبّعة عندنا تنفصل. نرمي الاستثناء ونتراجع مباشرة، وهذا ما يفعله الكود الحالي.

**لا أغيّر شيئاً منها قبل «طبق».**

---

## 14. ملاحظات للمطوّرين الآخرين (شرح، لا طلب دوال)

**Finance:**
- البنود المفتوحة بالمحلية فقط. لتسوية فاتورة أجنبية كاملةً، يلزم فرق FX عبر `FullClose`.
- يلزم ربط TREASURY لكل طريقة (CASH، BANKTRANSFER، CREDITCARD)، ولجهتي الدفع.
- مخطط SETTLEMENT ينقصه `Purpose = Settlement`، ورموز الأسباب، وقاعدة الموافقة على الفروق.
- فاتورة الشراء تُرحَّل بقيد يدوي، بحساب ثابت وبلا شريك، وإشعار المورّد لا يُرحَّل. لذلك لا بنود Payable للشريك.
- لا مخطط لحسابات طرق الدفع، أي لا قائمة للحسابات المسموحة للنقد والتحويل والبطاقة.
- P2: مفتاح بند الـ DP.

**Payment:**
- يلزم webhook حقيقي من خادم المزوّد، مع فحص التوقيع.
- `CheckSuccessPayment` يكرر المعاملات.
- أخطاء Stripe وSquare وPayPal (القسم 10).
- **أمنياً (خارج النطاق، للعلم فقط):**
  - مفتاح Stripe تجريبي مكتوب في `PaymentGatewayController.cs:185`.
  - مفتاح التشفير ثابت في `Utility.cs:12-13`.
  - `GET api/PaymentGateway/{id}` يُرجع بيانات الاعتماد المشفّرة.

**Storage:**
- لا حد لحجم الملف.
- لا نطاق شركة على `api/Assets`: العميل يستطيع قراءة أي ملف.
- لا تنظيف للملفات غير المربوطة.

---

## 15. القرارات المطلوبة منك

| # | السؤال | اقتراحي |
|---|---|---|
| D1 | الخيار C بأربعة جداول باسم `PaymentOperation…`؟ | نعم |
| D2 | `POST api/Invoices/payments`: نحذفها، أم تبقى وتستدعي الجديدة؟ | تستدعي الجديدة مؤقتاً، وتُحذف بعد انتقال الواجهة |
| D3 | يبقى الباقي على دفعة Finance بدل DownPayment؟ | نعم. القصة: on-account = unapplied payment |
| D4 | طريقة الموظف: `FinancialPaymentMethod` + `GLAccountId` مباشرة، بدل `PaymentGateway`؟ | نعم. الـ mockup بلا بوابات للموظف |
| D5 | التسوية في المرحلة 1 بـ `PostAsync(ReconcileItems)` (تاريخ اليوم، بلا فروق)، ثم المسار المباشر في المرحلة 2؟ | نعم |
| D6 | العملات الأجنبية في المرحلة 1: نقبلها (قد يبقى فرق FX صغير مفتوحاً)، أم المحلية فقط حتى إعداد FX في Finance؟ | نقبلها بلا ترحيل الفرق، مع تحذير |
| D7 | رسوم البنك في المرحلة 1: نحفظها فقط، أم نرفض أي قيمة > 0؟ | نحفظها، مع تحذير «لم تُرحَّل» |
| D8 | السعر المحلي المختلف عن سعر الـ ERP: نُرجع خطأ واضحاً؟ | نعم |
| D9 | شكل الخطأ: E4 يُرجع القائمة في الجسم، وE5 يُرجع 400 بنفس القائمة؟ | نعم |
| D10 | الـ DP كمصدر (Q39): نستبعده كما في القصة؟ | نعم، معطّل افتراضياً |
| D11 | نحفظ المحاولة الفاشلة (Failed) خارج المعاملة؟ | نعم |
| D12 | التدقيق في `Activity` بدل جدول جديد؟ | نعم |
| D13 | طول `Notes`، ومن يضيف سطر Series للنوع الجديد؟ | 1000؛ وأنت مع الـ Migration |

**أسئلة من القائمة القديمة ما زالت مفتوحة:**
- Q1: اسم ترويسة الـ idempotency.
- Q3: الأقساط.
- Q7: الخصم النقدي.
- Q8: إشعار مرتبط بعدة فواتير.
- Q12: الحسابات.
- Q18: البوابة.
- Q27: مبلغ العميل.
- Q28: نوع الشريك.

---

## 16. ترتيب التسليم (الهدف: نسخة أولى خلال ساعات)

**المرحلة 0 (الآن):**
- حسم D1-D13.
- أجهّز الكيانات والـ DTOs والمتحكم في نسخة البناء، وأعرضها عليك.
- الواجهة تبدأ على العقد (القسم 6).

**المرحلة 1 (النسخة الأولى):**
1. **OrgDb:** 4 كيانات + 5 enums + قيمتان جديدتان (`EntityType`، `AssetRelatedObject`).
   - أنت: add-migration، ثم نشر الحزمة.
2. **Commerce:** `PaymentOperationService` + `PaymentOperationsController` + التسجيل في `CommerceServiceContext` + الـ Mapping.
3. **النقاط:**
   - E1، E2، E3، E4.
   - E5 لاتجاه Incoming، بتسوية `ReconcileItems`.
   - E6، E7، E8.
   - التدقيق في `Activity`.
4. **نقل منطق IC-2973** (القسم 12)، وإصلاح B1 (المبالغ بالمحلية).

**المرحلة 2:**
- E9 (العكس).
- المسار المباشر للتسوية: التاريخ، والأزواج، والخصم، وFX، والرسوم. بعد إعداد Finance.
- سجل المحاولات الفاشلة.

**المرحلة 3:**
- مسار العميل E10 وE11، بعد الـ webhook من Payment.
- جهة الصادر Outgoing وBoth، بعد إصلاح ترحيل المشتريات.

**في كل مرحلة:** نحللها معاً، ثم أجهّز الكود في نسخة البناء وأعرض الـ diff، ولا أطبّق على D: إلا بعد «طبق».

---

## 17. المراجعة الشاملة 2026-12-17 (تحليل فقط)

- **الملف:** `IC-3267-PaymentOperation-FullReview-AR.md`.
- **فيه:** 24 قراراً (Q1–Q24) تنتظر موافقتك قبل أي تطبيق.
- **مؤجل، ويجب التذكير به:**
  - **D1:** الأخطاء المنظّمة، ومعها `ErrorMessage`.
  - **D2:** Idempotency. شرحها في القسم 9 من ملف المراجعة، مع مكان استعمالها وطريقة كتابتها لاحقاً.
- **مؤجل أيضاً:**
  - فهرس `Line.DocumentId`.
  - `InstallmentNumber`.
  - `ReversalReasonId`.
  - ترحيل الخصم ورسوم البنك وفرق الصرف.
  - السعر المخصص.
  - إشعار دائن المورّد.
  - JE وDP.
