# IC-3267 — إعادة التحليل الكاملة (v2): الـ Mockup + التاسكات الـ 12 + مراجعة الكود + تغييرات المطورين الآخرين

**التاريخ:** 2026-12-20. **تحليل فقط: لم يُعدَّل أي سطر في الكود.**

---

## 0. على ماذا بُني هذا التحليل

**الكود الحالي (بعد تعديلاتك يوم 12-18):**

| الملف | الأسطر | البصمة |
|---|---|---|
| `Services/PaymentOperationService.cs` | 930 | `3dea4676c220` |
| `Helpers/PaymentOperationHelper.cs` | 406 | `2ee5a55f5c7a` |

**المستودعات (المحلي = البعيد):**
- **Commerce:** `main` عند `4bf9fec`، وفيه PR 4631 (Payment Operation) وPR 4639 (حذف الـ BulkPayment القديم + try/catch في الإلغاء).
- **OrgDb:** `master` عند `42e808f`.
- **Products:** `master` عند `7cbde61`.

**الحزم في Commerce:** Finance `26.1218.3199`، OrgDb `26.1218.3193`، Products `26.1218.3192`.
- **البناء:** نجح بهذه الحزم اليوم.
- **الكود القديم:** لم يبقَ أي استدعاء للـ BulkPayment القديم (`BulkPaymentsHelper` و`AddBulkPaymentsAsync` و`SettleAsync`).

**ما قرأته:**
- الـ Mockup كاملاً: كل النصوص، وكل الدوال في السكربت (`calculate`، `allocateCredits`، `reviewPayment`، `confirmEmployeePayment`، `submitCustomer`، `reversePayment`، والأحداث).
- كل رسائل الخطأ في خدمتنا والـ Helper.
- نماذجنا الأربعة.
- ما يقابلها في OrgDb وFinance وPayment.
- سجل commits المطورين الآخرين من 12-10.

**مفتاح الرموز:** ✅ منجز · 🟡 جزئي · ❌ ناقص · ⛔ ممنوع حالياً (لا بيانات، أو يحتاج وحدة أخرى) · 🖥️ عمل واجهة فقط.

---

## 1. الخلاصة

**ما يعمل:**
- **التوزيع:** الأرصدة الدائنة ثم المال، المرتبطة أولاً، ثم حسب الاستحقاق، والزيادة تذهب on-account.
- **المجموعات:** مجموعة لكل اتجاه وعملة، والاتجاهان معاً (Both) بلا مقاصة.
- **طرق الدفع:** عدة طرق لكل مجموعة، والحسابات، والتحويل البنكي بحقوله.
- **المعاينة ثم الترحيل الذرّي:** في معاملة واحدة.
- **العكس، والسجل، والـ Activities.**

**ستة أمور جديدة وجدتها في إعادة التحليل هذه:**

1. 🔴 **الإشعار الدائن المرتبط بفاتورة يُطبَّق على فواتير أخرى** إن لم تُختر فاتورته. الـ Mockup يمنع اختياره أصلاً.
2. 🟠 **تغيّر الرصيد بعد الاختيار** يُكشف فقط إن أُغلق المستند كلياً. التغيّر الجزئي يُقبل بصمت. الـ Mockup يرفض أي تغيّر.
3. 🟠 **العكس لا يتحقق من أن الجزء on-account لم يُستعمل** في عملية أخرى. الـ Mockup يمنع العكس عندها برسالة صريحة. سلوك Finance هنا غير مؤكد.
4. 🟡 **Finance يملك آلية «فروقات التسوية»:**
   - **ما فيها:** `VarianceType` بالقيم Discount وBankCharge وFXGain وFXLoss وWriteOff، و`SettlementReasonCode`، وحقول الفرق في `ReconciliationLine`.
   - **ما ينقص:** دالة التسوية التي نستعملها لا تقبلها (`ReconcileDocumentsItemDto` = `DocumentId` + `Amount` فقط).
   - **الأثر:** هذا هو «المقابل» الأقرب للخصم النقدي ولمصاريف البنك وفرق الصرف، لكنه غير متاح لنا بعد (§5.1).
5. 🟡 **`FinancialPaymentDto` يحوي `ExchangeRateToLocal` و`ExchangeRateToSystem`:** قد يكون الطريق لقبول سعر صرف مخصص. يُسأل مطور Finance إن كان `Add` يحترمهما.
6. ⚪ **لا أثر لتغييرات المطورين الآخرين على كودنا (§2)**، مع نقطتي اختبار:
   - `Enable Documents Events`؛
   - ترحيل `APCreditNote` إلى Finance.

**المخاطر القديمة ما زالت قائمة:**
- الزبون يدفع بطرق غير إلكترونية، ويستطيع العكس (قرارك: لا منع حالياً).
- لا Idempotency.
- `UpdatePaymentStatusesAsync` يكتب على جداول الفواتير مباشرة.
- `IsAuthorized` يرجع true.
- لم يُشغَّل شيء على بيئة حقيقية.

---

## 2. تغييرات المطورين الآخرين (12-10 → 12-18) وأثرها علينا

| التغيير | من | الأثر على PaymentOperation |
|---|---|---|
| مستودع لكل مستند (رأس + سطر)، والتسليم بمستودع واحد للسطر مع نقل الباقي لسطر جديد (IC-3375)، وأسماء المستودعات في التفاصيل | Taima-Safi / Tiffany Lopez | **لا أثر.** نحن لا نقرأ أسطر المستندات، فقط البنود المفتوحة من Finance ورؤوس المستندات. |
| مستودع رأس وسطر في ARR والإشعار الدائن (IC-3032، `a9fdf0c`) | Taima-Safi | **لا أثر** على الأرصدة. الإشعار الدائن يظهر عندنا من بنده المفتوح في Finance. |
| إصلاح checkout فاتورة البيع | Tiffany Lopez | **لا أثر مباشر.** تبقى الفاتورة تظهر عندنا فقط إن رُحّلت إلى Finance. |
| حذف الـ BulkPayment القديم (`9077888`) | أنت | ✅ لا مراجع متبقية، والبناء ناجح. |
| Products: `UpdateOrderedValue` للشراء (IC-3441)، المتغيرات، الظهور الفردي | — | **لا أثر.** |
| OrgDb: عمود `IsStandard` في `GLAccountDrawerConfig` (IC-3212) | Finance | **لا أثر.** الـ Drawers أقسام القوائم المالية (Assets، Liabilities…)، وليست مجموعات حسابات لطرق الدفع، فلا تصلح مقابلاً لـ «Account · default determined» في الـ Mockup. |
| OrgDb: تكرار فترات السنة المالية (IC-3209) | Finance | **غير مباشر.** نحن نستدعي `FiscalYearService.EnsurePostingDateIsOpenAsync` ([PaymentOperationService.cs:186](ITM.Core.Commerce.Backend/ITM.Core.Commerce/Services/PaymentOperationService.cs:186))، فالتحقق صار حسب الفترات الجديدة. **حالة اختبار:** تاريخ ترحيل في فترة مغلقة. |
| OrgDb: `Enable Documents Events` (`SeedEvents.cs`) | — | **يحتاج اختباراً.** قد يغيّر أي المستندات تُرحَّل إلى Finance، وبالتالي أيها يظهر في `open-documents`. |
| OrgDb: ضرائب البذر، `DocumentLineId` على `ConsignmentItem`، حذف مستودع الاشتراك | — | **لا أثر.** |
| Finance `26.1218.3199` | — | `ReconcileDocumentsItemDto` ما زال `{DocumentId, Amount}`، و`PostingRequestDto` فيه `VarianceType` و`ExchangeRate` (§5.1). |

**ملاحظة قديمة ما زالت صحيحة:** `APCreditNoteService` لا يحوي أي استدعاء ترحيل إلى Finance. فإشعارات المورد الدائنة قد لا تظهر كبنود مفتوحة في جهة Outgoing. **يُختبر على البيئة.**

---

## 3. الـ Mockup عنصراً عنصراً

### 3.1 المقدمة والتبويبات

| العنصر | عندنا |
|---|---|
| «One business partner per payment operation» | ✅ `CompanyId` واحد في الرأس. |
| الواردة والصادرة معاً كجهتين منفصلتين، والعملات مجموعات منفصلة | ✅ مجموعة لكل (اتجاه، عملة)، ورسالة «only one group for each direction and currency». |
| العملة المحلية TRY والنظامية USD (مثال) | ✅ من `OrganizationDetails` (`LocalCurrencyId`، `SystemCurrencyId`). |
| «No SAP B1 document is created» | ينطبق: نحن ننشئ في Finance الداخلي دفعات (`FinancialPayment`) وتسوية. |
| التبويبات: Employee payment / Customer submission / Payment history · audit | 🖥️ Employee ✅ · Customer ❌ (PAY-16) · History ✅ |

### 3.2 Payment details

| العنصر | السلوك في الـ Mockup | عندنا |
|---|---|---|
| Direction | ثلاث قيم: Incoming·Customer / Outgoing·Vendor / Both | ✅ `PaymentOperationDirection` (Incoming=1، Outgoing=2، Both=3). |
| Business partner | بحث بالاسم أو الرمز، ويجب الاختيار من الاقتراحات، وإلا «Choose a business partner from the search suggestions» | ✅ من نهايات الشركات الموجودة. الخادم يتحقق من وجود الشركة ونوعها (`ValidateCompany`): Both يحتاج شريكاً نوعه Both. |
| تغيير الشريك أو الاتجاه | يمسح كل الاختيار والمبالغ والطرق | 🖥️ |
| Posting / Due / Document date | ثلاثتها مطلوبة، وافتراضيها اليوم | 🟡 اختيارية في الخادم، وافتراضيها `DateTime.UtcNow.Date`، لا تاريخ عمل المنظمة حسب منطقتها الزمنية (فرق قرب منتصف الليل). `DueDate` يُخزَّن فقط ولا يُرسل إلى Finance (لا يوجد حقل مقابل في `FinancialPayment`). |
| Currency for on-account only | عملة المجموعة حين لا توجد مستندات | ✅ مجموعة بطرق دفع بلا أسطر. |
| نص «periods… must be validated on the server» | — | ✅ `EnsurePostingDateIsOpenAsync`. |
| نص Both: «kept separate… not netted» | — | ✅ تسوية لكل مجموعة، بلا مقاصة بين الاتجاهين. |

### 3.3 Documents

**الأزرار والإعدادات:**

| العنصر | السلوك | عندنا |
|---|---|---|
| Select eligible / خانة Select all | تختار المؤهل فقط، وتتخطى غير المؤهل | ✅ الحقل `isSelectable` و`statusReason` من الخادم. 🖥️ الاختيار نفسه. |
| Clear selection | تمسح الاختيار والمبالغ والطرق | 🖥️ |
| Organization document-type configuration | أنواع بخانات: Invoices، Credit memos، Unapplied payment balances (مفعّلة)، Journal credit balances «approval required» (غير مفعّلة)، Down payments «pending confirmation» (معطّلة). إلغاء نوع يزيل المختار منه. | ⛔ لا يوجد إعداد منظمة. الـ Mockup نفسه يقول «This demo setting is not an organization-level permissioned configuration». قرارك: فلتر الواجهة لا يُطبَّق حالياً. **ملاحظة:** نحن ندعم القيود والدفعات المقدمة الآن، والقصة تستثنيهما حتى موافقة مكتوبة من مدير المنتج. |

**أعمدة الجدول:**

| العمود | في الـ Mockup | عندنا |
|---|---|---|
| خانة الاختيار | معطّلة لغير المؤهل | ✅ `isSelectable` |
| Document / installment | الرقم، و«1 / 2» للقسط، و«for INV-…» للإشعار المرتبط | 🟡 الرقم ✅ · ⛔ الأقساط (لا بيانات) · «for …» ممكن من `linkedDocumentIds`، لكنه يظهر فقط إن كانت الفاتورة في نفس الصفحة. |
| Direction | Incoming / Outgoing | ✅ |
| Type | Invoice / Credit memo / Unapplied payment / Journal credit / Down payment | ✅ `documentType` |
| Due date | — | ✅ |
| Status | Not posted / Closed / Open / Select linked invoice first / Unavailable | 🟡 نحن نُرجع المفتوح المرحَّل فقط (بنود Finance)، فلا تظهر صفوف «Not posted» و«Closed». إظهارها يحتاج قراءات إضافية للمستندات غير المرحّلة (لا أنصح). «Select linked invoice first» تحسبها الواجهة من `linkedDocumentIds`. |
| Open balance | — | ✅ `openAmount` |
| Cash discount | خانة «x% by date» تظهر فقط إن كان تاريخ الترحيل ≤ تاريخ الصلاحية | ⛔ PAY-07 |
| Amount to apply / use | حقل يظهر عند الاختيار، والفراغ = «Auto» = كامل الرصيد | ✅ `requestedAmount` (null = الكل) |

**أسفل الجدول:**

| العنصر | عندنا |
|---|---|
| «N document(s) selected» و«Selected balances (gross)» لكل اتجاه·عملة | 🖥️ |
| رسالة «No documents match this partner, direction, and configuration» | 🖥️ |

**قواعد الاختيار في الـ Mockup:**

| القاعدة | عندنا |
|---|---|
| مؤهل = مرحَّل وفيه رصيد مفتوح، وإن كان مرتبطاً فيجب أن تكون فاتورته مختارة | 🟡 المرحَّل والمفتوح ✅. **شرط الفاتورة المرتبطة ❌ في الخادم** (§5.3، ن1). |
| إلغاء اختيار فاتورة يلغي الإشعارات المرتبطة بها | 🖥️ ويجب أن يحميه الخادم (ن1). |

### 3.4 Payment methods

**إضافة الطريقة وحقولها:**

| العنصر | في الـ Mockup | عندنا |
|---|---|---|
| + Add payment method | افتراضيها: تحويل بنكي، أول مجموعة، أول حساب، تاريخ التحويل اليوم، المصاريف 0، الدافع Company | ✅ الخادم يقبل عدة طرق. الافتراضات: `transferDate` = تاريخ الترحيل، و`chargeBearer` = Company. |
| Method | Bank transfer / Cash / Card، و«Checks are not available» | ✅ `FinancialPaymentMethod` (Cash، BankTransfer، CreditCard)، و`Check` مرفوض. |
| Direction / currency group | قائمة المجموعات | ✅ الطريقة داخل مجموعتها. |
| Account · default determined | قائمة حسابات **حسب نوع الطريقة** (بنك 102.x، نقد 100.x، بطاقة 108.x) مع افتراضي | 🟡 `GET payment-accounts`: حسابات نقدية فعّالة قابلة للترحيل، مفلترة بالعملة فقط، **لا بنوع الطريقة**. `glAccountId` فارغ = يحدد Finance الحساب عند الحفظ، فلا ترى الواجهة الافتراضي قبل الحفظ. لا يوجد في OrgDb ربط «حساب ← نوع طريقة» نستطيع القراءة منه. |
| Amount | > 0 | ✅ «must be greater than zero» |

**حقول التحويل البنكي وغيره:**

| العنصر | في الـ Mockup | عندنا |
|---|---|---|
| Transfer date | مطلوب للتحويل: «enter a transfer date» | 🟡 الفراغ = تاريخ الترحيل (لا خطأ). النتيجة واحدة عملياً. |
| Bank reference / Method reference / Processor reference | مرجع لكل طريقة | ✅ `referenceNumber` |
| Bank charges · separate | ≥ 0، ولا تدخل في التسوية | ✅ ≥ 0، وللتحويل فقط. تُخزَّن ولا تُرحَّل (§5.1). |
| Charge bearer | Company / Business partner | ✅ `BankChargeBearer` (§5.1). |
| Remove | — | 🖥️ |

**أزرار التعبئة:**

| الزر | ما يفعله | عندنا |
|---|---|---|
| Fill remaining split amounts | لكل مجموعة: آخر طريقة = المبلغ − مجموع الباقي، وإن لم توجد طريقة تُضاف تحويل | 🖥️ من `netDueAmount` و`amount` في الـ preview |
| Match payment amount in methods | نفس الشيء لمجموعة واحدة | 🖥️ |

### 3.5 Reference, notes, and attachments

| العنصر | في الـ Mockup | عندنا |
|---|---|---|
| Payment reference | 100 حرف | ✅ `referenceNumber` (100) |
| Notes | اختيارية | ✅ `notes` |
| Attachments | عدة ملفات PDF/PNG/JPG/JPEG، والحجم ≤ 10MB | 🟡 الرفع عبر Storage بعد الحفظ فقط (`AssetRelatedObject.PaymentOperation`). لا رموز مؤقتة قبل الحفظ، ولا فحص للامتداد والحجم في Storage (PAY-12B). |

### 3.6 Allocation and currency summary (بطاقة لكل مجموعة)

**حقول الإدخال:**

| السطر في الـ Mockup | في الـ Mockup | عندنا |
|---|---|---|
| Cash/payment amount | الافتراضي = net due، ويُعدَّل يدوياً، ومجموع الطرق يجب أن يساويه | ✅ `amount` = Σ مبالغ الطرق، فالتساوي مضمون بالبناء. |
| Rate · TRY per X | للقراءة فقط في TRY، ويُعدَّل في غيرها | 🟡 من أسعار Finance بتاريخ الترحيل. السعر المختلف يُرفض («A custom exchange rate is not supported yet…»)، كما تطلب القصة: يُقبل فقط إن قبله التكامل. |
| Rate · USD per X | يُعدَّل | 🟡 كسابقه (`systemExchangeRate`) |

**أسطر الملخص:**

| السطر في الـ Mockup | عندنا |
|---|---|
| Selected invoice amount | ✅ `grossAmount` (مجموع المطلوب من الفواتير) |
| Cash discount | ⛔ `discountAmount` = 0 دائماً |
| Credits applied | ✅ `creditAmount` |
| Net due before payment | ✅ `netDueAmount` |
| Payment methods total | ✅ `amount` |
| Applied to invoices | ✅ `cashAmount` |
| Unapplied / on account | ✅ `onAccountAmount` |
| Remaining on selected invoices | ✅ `remainingAmount` |
| Bank charges (separate) | ✅ `bankChargesAmount` (غير مخزَّن، يُحسب) |
| Local payment estimate | ✅ `localAmount` |
| System payment estimate | ✅ `systemAmount` |
| Estimated FX difference · verify | ❌ `exchangeDifferenceAmount` = null. الكود المعلّق حذفتَه يوم 12-18، ونسخته محفوظة عندي. |

**الرسائل والأزرار:**

| العنصر | عندنا |
|---|---|
| نص «Charges are not included in invoice settlement…» | ✅ يطابق السلوك. |
| منطقة التحقق: أول خطأ + «(+N more)»، أو «Select documents… to begin»، أو «Amounts balance…» | 🟡 الخادم يرمي أول خطأ فقط. «+N more» يحتاج قائمة أخطاء (D1). |
| Review payment | ✅ `POST preview` |

### 3.7 «Rules represented here»

| القاعدة | عندنا |
|---|---|
| Credits apply to selected invoices before cash, linked credits first | ✅ `FillAmounts` (المرتبطة أولاً، ثم حسب الاستحقاق). ⚠️ لكن المرتبط بلا فاتورته يُطبَّق على غيرها (ن1). |
| Remaining cash applies by due date; excess becomes unapplied/on-account | ✅ |
| Each currency has its own total, method split, and TRY conversion preview | ✅ |
| Discounts, installment balances, and transfer charges are shown separately | 🟡 المصاريف ✅ · الخصم والأقساط ⛔ |
| «FX difference is only an estimate» | ❌ (انظر §3.6) |

### 3.8 منطق الحساب في الـ Mockup (`calculate`) مقابل `FillAmounts`

| خطوة الـ Mockup | `FillAmounts` ([PaymentOperationHelper.cs:220](ITM.Core.Commerce.Backend/ITM.Core.Commerce/Helpers/PaymentOperationHelper.cs:220)) |
|---|---|
| `target = min(open, requested)`، والمطلوب بين 0 والرصيد، وإلا خطأ | ✅ الأكبر من الرصيد خطأ، والسالب خطأ. |
| `discount = round(target × rate, 2)` إن اختير الخصم وكان متاحاً | ⛔ 0 |
| الأرصدة الدائنة: المرتبطة أولاً على فاتورتها فقط، والباقي على الفواتير حسب الاستحقاق | ✅ (الترتيب 0/1 ثم الاستحقاق) |
| «requested credit exceeds the selected invoice balance» | ✅ «is more than the selected invoices can take» |
| `netDue = max(0, gross − credit)`، و`cash = min(payment, netDue)`، والمال حسب الاستحقاق | ✅ |
| `onAccount = max(0, payment − netDue)` | ✅ `amount − cashAmount` |
| `remaining = Σ(open − discount − credit − cash)` | ✅ `remainingAmount` |
| `FX = Σ(due × bookRate) − Σ(credit × bookRate) − cash × rate` | ❌ معلّق ومحذوف (§3.6) |
| `local = payment × rate`، و`system = payment × systemRate` | ✅ مقرّبة لخانتين |

### 3.9 كل تحققات الـ Mockup مقابل الخادم

| # | رسالة الـ Mockup | عندنا |
|---|---|---|
| 1 | «Select a business partner from the search suggestions» | ✅ «Choose the business partner» + فحص الوجود |
| 2 | «Select open documents or enter a payment-on-account amount» | ✅ «Select at least one document or add a payment method» |
| 3 | Both: «Add at least one incoming/outgoing document or payment amount» | ✅ `ValidateDirections` |
| 4 | «Posting date, due date, and document date are required» | 🟡 افتراضي بدل الخطأ |
| 5 | «Posting date is in a closed period» | ✅ Finance `EnsurePostingDateIsOpenAsync` |
| 6 | المبلغ بين 0 والرصيد | ✅ |
| 7 | تنسيق المبلغ بخانتين عشريتين كحد أقصى | ❌ لا فحص لعدد الخانات حسب `Currency.DecimalPlaces` (صغير، §6) |
| 8 | «balance changed after selection. Clear and reselect» | 🟡 فقط إن أُغلق المستند كلياً (`PaymentOperationHelper.cs:334`). التغيّر الجزئي يُقبل بصمت (ن2). |
| 9 | «select an invoice before applying credits» | ✅ |
| 10 | «requested credit exceeds…» | ✅ |
| 11 | «enter a valid payment amount» | ✅ (مبلغ الطريقة > 0) |
| 12 | «enter a valid method amount» | ✅ |
| 13 | «enter a transfer date» | 🟡 افتراضي |
| 14 | «enter valid bank charges» | ✅ ≥ 0 |
| 15 | «methods total must equal payment amount» | ✅ بالبناء (المبلغ = Σ الطرق) |
| 16 | «remove method amounts or enter a payment amount» | ✅ لا ينطبق بالبناء |
| 17 | «enter a payment or select an applicable credit» | ✅ |
| 18 | «enter a positive exchange rate / system rate» | ✅ الأسعار من Finance. غيابها خطأ من `GetExchangeRatesAsync`. |
| 19 | ملفات PDF/PNG/JPEG ≤ 10MB | ❌ Storage (PAY-12B) |
| 20 | «There is no invoice, credit, or payment amount to record» | ✅ كـ 2 و17 |
| 21 | العكس: «Apply or reverse the on-account balance before reversing» | ❌ لا فحص عندنا (ن3) |
| 22 | الزبون: «Enter a positive online payment amount» | ❌ PAY-16 |

### 3.10 Review payment (النافذة) و Confirm and post

**محتوى النافذة (كله من الـ preview):**

| العنصر | عندنا |
|---|---|
| الشريك، والاتجاه، والتواريخ الثلاثة | ✅ |
| لكل مجموعة: سطر لكل فاتورة (Discount / Credit / Cash) | ✅ `discountAmount` / `creditAmount` / `cashAmount` |
| لكل مجموعة: سطر لكل رصيد دائن («Used») | ✅ `allocatedAmount` |
| لكل مجموعة: سطر لكل طريقة (النوع، الحساب، المرجع، تاريخ التحويل، المصاريف، المبلغ) | ✅ |
| On account + FX | 🟡 on-account ✅ · FX ❌ |
| Payment reference / attachments | 🟡 المرجع ✅ · المرفقات بعد الحفظ |

**Confirm and post:**

| ما يفعله الـ Mockup | عندنا |
|---|---|
| يعيد الحساب، ويرفض إن لم يبقَ شيء | ✅ `DatabaseAdd` يبدأ بـ `PreviewAsync` |
| «production must post atomically and return the document number» | ✅ معاملة واحدة + `seriesNumber` |
| الجزء on-account يصير مستنداً «Unapplied payment» يمكن استعماله لاحقاً | ✅ بند مفتوح لدفعة Finance |
| مسح النموذج بعد النجاح | 🖥️ |

### 3.11 Customer submission

| العنصر | في الـ Mockup | عندنا |
|---|---|---|
| النص | «online-provider only; bank transfers and manual proof uploads are not available» | ❌ اليوم يستطيع الزبون الدفع Cash أو BankTransfer أو CreditCard (قرارك: لا منع حالياً). المقترح جاهز (§6، الخطوة 1). |
| الجدول | فواتير الزبون فقط، والأعمدة: Invoice/installment، Due، Currency، Open balance، مع Select all | ✅ `open-documents` بتوكن الزبون يُرجع فواتير المبيعات الخاصة به فقط. |
| المبلغ لكل عملة | الافتراضي مجموع المفتوح، ويجب أن يكون > 0 | ❌ PAY-16 |
| طريقة الدفع | «Online payment · provider integration required» (للقراءة فقط) | ❌ «Online payments are not supported yet» |
| Submit | الحالة «Online payment initiated»، والأرصدة لا تتغير | ❌ PAY-16/18: سجل `Initiated/Pending` قبل المزوّد، ثم الترحيل عند إشعار المزوّد فقط. |

### 3.12 Payment history / audit

| العنصر | في الـ Mockup | عندنا |
|---|---|---|
| صف لكل دفعة | الرقم، الشريك، Both/الاتجاه، الطريقة (للزبون)، التاريخ، المبالغ لكل اتجاه·عملة، شارة الحالة | ✅ `GET /` و`GET /{id}`: `seriesNumber`، الشركة، `direction`، `postingDate`، المجموعات، `status` |
| زر Reverse | للمرحَّل فقط | ✅ «Only a posted payment operation can be reversed» |
| العكس | يعيد الأرصدة، ويُبقي السجل بحالة Reversed مع وقته | ✅ `ReverseItemAsync` + `CancelAsync` + `Reversed` و`reversalDate` و`reversalReason` |
| Audit trail | سجل «posted / reversed / initiated» مع الوقت | 🟡 Activities عند الإضافة (Add) والعكس (Update). لا نهاية خاصة؛ الواجهة تقرأ من نهاية Activities الموجودة. |

### 3.13 تذييل «Demo boundary» (متطلبات الإنتاج)

| المتطلب | عندنا |
|---|---|
| secure uploads | 🟡 PAY-12B |
| server-side eligibility | ✅ |
| stale-balance checks | 🟡 ن2 |
| role permissions | ❌ `IsAuthorized` يرجع true. الصلاحيات للنهايات الجديدة عليك. |
| atomic payment splits | ✅ |
| posting / reversal | ✅ |
| notifications | ❌ لا إشعارات (لم تطلبها التاسكات صراحة لغير المزوّد). |
| durable audit history | 🟡 Activities |

---

## 4. التاسكات الاثنا عشر: الحالة المحدَّثة

| التاسك | الحالة | المنجز | الناقص (ورقم خطوته في §6) |
|---|---|---|---|
| IC-3269 PAY-02 المستندات المؤهلة | 🟡 | `open-documents` من بنود Finance، بالأنواع الثمانية، مع `isSelectable` و`statusReason` و`linkedDocumentIds`. الزبون يرى فواتيره فقط. | فلاتر الخادم (خ7) · ⛔ إعدادات الأنواع، الأقساط · تأكيد مكتوب لدعم القيود والدفعات المقدمة · ظهور `APCreditNote` يُختبر · `linkedDocumentIds` ضمن الصفحة فقط |
| IC-3272 PAY-05 التحقق | 🟡 | فحص في الـ preview وفي الحفظ (§3.9). | الإشعار المرتبط بلا فاتورته (خ2) · التغيّر الجزئي للرصيد (خ3) · الخانات العشرية (خ8) · قائمة أخطاء موحدة D1 (خ10) |
| IC-3273 PAY-06 التوزيع | ✅ | يطابق الـ Mockup والقصة. | ن1 يمسّ القاعدة «linked credits first» من جهة الاختيار (خ2). |
| IC-3274 PAY-07 الخصم النقدي | ⛔ | الحقول والمعادلات جاهزة (`DiscountAmount` على السطر والمجموعة، `line.DiscountAmount = 0` في `FillAmounts`). | لا بيانات خصم (نسبة + تاريخ) في المستندات أو شروط الدفع. Finance يملك `VarianceType.Discount`، لكن دالة التسوية لا تقبله (§5.1). |
| IC-3275 PAY-08 مجاميع المجموعات | 🟡 | كل أسطر الملخص عدا FX. | FX التقديري (خ9) · السعر المخصص: سؤال Finance عن `ExchangeRateToLocal/ToSystem` |
| IC-3277 PAY-10 طرق الدفع والحسابات | ✅ | عدة طرق، والحساب يُفحص بالعملة، وحقول التحويل. | الحسابات حسب نوع الطريقة والحساب الافتراضي المرئي: لا مصدر في النظام (⛔ ملاحظة). المصاريف لا تُرحَّل («recorded separately» مقبول). |
| IC-3280 PAY-12B المرفقات | 🟡 | الرفع بعد الحفظ عبر Storage. | الرموز المؤقتة، والربط عند الحفظ، والانتهاء، وفحص الامتداد والحجم (خ11) |
| IC-3282 PAY-14 ترحيل الموظف | 🟡 | ذرّي، دفعة لكل طريقة، تسوية لكل مجموعة، حالة الفواتير، Activity. | Idempotency (خ6) · `UpdatePaymentStatusesAsync` على الخدمات المالكة (خ5) · تاريخ عمل المنظمة (خ8) |
| IC-3284 PAY-16 جلسة الزبون | ❌ | رفض البوابات Online. | كاملة (خ12) · منع الطرق غير الإلكترونية للزبون (خ1) |
| IC-3286 PAY-18 تأكيد المزوّد | ❌ | — | كاملة (خ12) |
| IC-3287 PAY-19 السجل والتدقيق | 🟡 | القائمة، والتفاصيل، والـ Activities. | سجل جلسات المزوّد (خ12) |
| IC-3289 PAY-21 العكس | ✅ | عكس التسوية وإلغاء الدفعات وإعادة الحالات. | فحص الجزء on-account قبل العكس (خ4) · منع الزبون من العكس (خ1) |

---

## 5. مراجعة ما أضفناه: Enums، Models، الخدمة، الـ Helper

### 5.1 الـ Enums ومقابلاتها الموجودة

**`PaymentOperationDirection`** (Incoming=1، Outgoing=2، Both=3)، في `Enums/PaymentOperation`:
- **المقابل:** `FinancialPaymentDirection` (Incoming=1، Outgoing=2) في Finance.
- **ما فعلناه:** المجموعة تستعمل `FinancialPaymentDirection` نفسه ✅، وهذا إعادة استعمال صحيحة.
- **الرأس:** يحتاج Both، ولا توجد Both في أي enum موجود.
- **الحكم:** **يبقى.** القيم 1 و2 متطابقة، فالمقارنة `(int)group.Direction != (int)paymentOperation.Direction` صحيحة.

**`PaymentOperationStatus`** (9 قيم):
- **القيم:** Initiated، Pending، Posted، Failed، PostingFailed، Cancelled، Expired، CompensationRequired، Reversed.
- **المستعمل منها:** اثنتان فقط، `Posted` و`Reversed`.

مقابلاتها:

| الـ enum | القيم | هل يصلح بديلاً؟ |
|---|---|---|
| `FinancialPaymentStatus` (Finance) | Draft، Posted، Cancelled، Reconciled | لا. هذه حالة **دفعة Finance واحدة**، والعملية تجمع عدة دفعات وتسويات. لا توجد فيه قيم الدفع الإلكتروني. |
| `PaymentStatus` (مستودع Payment) | Failed، NotPaid، Paid | لا. هذه حالة **معاملة البوابة** (للطلبات). |

- **الحكم:** **يبقى enum خاصاً**، لكن **ثلاث قيم زائدة بلا خطة استعمال:** `PostingFailed` و`CompensationRequired` (القصة تطلبهما، لكن كل شيء في معاملة واحدة، فلا تحدث حالة وسطى) و`Cancelled`.
- **الخيار:**
  - (أ) **الإبقاء:** لا كلفة، والأرقام ثابتة.
  - (ب) **حذف** `PostingFailed` و`CompensationRequired` **مع إبقاء أرقام الباقي كما هي.**
- **توصيتي:** (ب) عند العمل على PAY-16/18، لأن `Initiated` و`Pending` و`Failed` و`Expired` ستُستعمل حينها.
- **تحذير:** لا تُعِد ترقيم القيم.

**`BankChargeBearer`** (Company=1، BusinessPartner=2). بحثتُ في OrgDb وFinance وPayment بالأسماء bearer وBankCharge وcharge: **لا يوجد enum «من يتحمّل المصاريف» في أي مكان.**

| الموجود في Finance | معناه | هل يقابل `BankChargeBearer`؟ |
|---|---|---|
| `VarianceType.BankCharge` = 4 | **نوع فرق تسوية**: مصاريف خُصمت أثناء التحويل، فيُقفل باقي الفاتورة إلى حساب المصاريف | لا. يقول **كيف يُرحَّل** الفرق، لا **من يتحمّله**. |
| `AccountDeterminationSchemaPurpose.BankCharges` = 7 | **غرض تحديد الحساب**: أي حساب GL للمصاريف | لا. يحدد الحساب فقط. |
| `SettlementReasonCode` (+ `VarianceType`، `Side`، `IsWriteOff`) | رموز أسباب الفروقات مع حساباتها | لا. هو بيانات رئيسية للترحيل. |
| `FinancialPaymentDto` | **لا يحوي** حقل مصاريف ولا دافع | — |

**كيف كان سيُستعمل `BankChargeBearer` لو رُحّلت المصاريف** (مثال: فاتورة 1000، خصم البنك 10، وصل 990):
- **Company:** نرسل فرقاً `VarianceType.BankCharge` بقيمة 10، فتُقفل الفاتورة كاملة.
- **BusinessPartner:** لا فرق، وتبقى 10 مفتوحة على الزبون.

**الحكم في `BankChargeBearer`:**
- **لا مقابل يحلّ محله.** المعلومة نفسها (من يتحمّل) غير موجودة في النظام. لكن **لا أثر محاسبياً له اليوم**، لأن المصاريف تُخزَّن فقط.
- **الخيار (أ) — الإبقاء (توصيتي):** الـ Mockup يعرضه صراحة، والقصة تقول «recorded separately»، وسيلزم عند دعم Finance للفروقات في دالة التسوية.
- **الخيار (ب) — الحذف المؤقت:** حذف `BankCharges` و`ChargeBearer` معاً حتى يُتاح الترحيل، مع بقاء `TransferDate`.
  - **الأثر:** تبسيط عمودين و enum واحد.
  - **الكلفة:** مخالفة الـ Mockup.

**Enums موجودة أعدنا استعمالها (صحيح، بلا تكرار):**
- `FinancialPaymentDirection` في المجموعة؛
- `FinancialPaymentMethod` في الطريقة؛
- `BaseDocumentType` في السطر؛
- `AssetRelatedObject.PaymentOperation` للمرفقات؛
- `EntityType.PaymentOperation` للـ Activity.

### 5.2 الـ Models حقلاً حقلاً

**`PaymentOperation` (الرأس):**

| الحقل | الحكم |
|---|---|
| `SeriesId`، `SeriesNumber` | ✅ نمط المؤلف (`SeriesHelper`). |
| `Direction`، `Status` | ✅ |
| `DocumentDate`، `PostingDate` | ✅ `PostingDate` = تاريخ دفعات Finance. |
| `DueDate` | 🟡 يُخزَّن فقط ولا يُرسل إلى Finance (لا حقل مقابل). الـ Mockup يطلبه، فيبقى. |
| `CompanyId`، `CompanyName`، `CompanyCode` | ✅ لقطة الاسم والرمز مثل المستندات. |
| `Notes`، `ReferenceNumber` | ✅ |
| `ReversalDate`، `ReversalReason` | ✅ |

**`PaymentOperationGroup`:**

| الحقل | الحكم |
|---|---|
| `Direction` (`FinancialPaymentDirection`)، `CurrencyId`، `ExchangeRate`، `SystemExchangeRate` | ✅ الأسعار تُخزَّن لأنها تتغير يومياً. |
| `Amount`، `GrossAmount`، `DiscountAmount`، `CreditAmount`، `CashAmount` | ✅ مجاميع مخزّنة مثل مجاميع المستندات. |
| `NetDueAmount` (= Gross − Discount − Credit)، `OnAccountAmount` (= Amount − Cash)، `RemainingAmount` (= Σ باقي الفواتير) | 🟡 **قابلة للاشتقاق.** يمكن جعلها في الـ DTO فقط مثل `LocalAmount`. **توصيتي:** إبقاؤها، فهي سريعة للسجل والتقارير بلا تحميل الأسطر، وثابتة تاريخياً. |
| `ReconciliationId` | ✅ لازم للعكس. |

**`PaymentOperationLine`:**

| الحقل | الحكم |
|---|---|
| `DocumentType` (`BaseDocumentType`)، `DocumentId`، `DocumentNumber`، `DueDate` | ✅ |
| `OpenAmount`، `RequestedAmount` | ✅ لقطة وقت الحفظ. |
| `DiscountAmount`، `CreditAmount`، `CashAmount`، `AllocatedAmount` | ✅ `AllocatedAmount` للأرصدة الدائنة = المستعمل، وللفاتورة = Discount + Credit + Cash. |
| `RemainingAmount` | 🟡 قابل للاشتقاق (Open − Allocated)، ونفس التوصية: يبقى. |

**`PaymentOperationMethod`:**

| الحقل | الحكم |
|---|---|
| `PaymentGatewayId` | ✅ (D19، Offline الآن) |
| `FinancialPaymentMethod`، `GLAccountId`، `Amount`، `ReferenceNumber` | ✅ |
| `TransferDate` | ✅ |
| `BankCharges`، `ChargeBearer` | 🟡 بلا أثر محاسبي اليوم (§5.1). |
| `FinancialPaymentId` | ✅ لازم للعكس. |

**لا فهارس جديدة** (حسب قاعدتك).

### 5.3 الخدمة والـ Helper: الصحة وعدد الاستعلامات

**عدد الاستعلامات:**

| الدالة | الاستعلامات |
|---|---|
| `GetOpenDocumentsAsync` (:60) | قراءة Finance واحدة لصفحة البنود المفتوحة، ثم `GetDocumentsAsync`: قراءة واحدة **لكل نوع موجود فقط** (حتى 6: فواتير البيع والشراء، الإشعارات، إشعارات المورد، الدفعات، القيود)، كل واحدة بحلقة المؤلف (200) وبالـ Dictionary. |
| `PreviewAsync` | الشركة 1 · فترة الترحيل 1 · البنود المفتوحة للمستندات المختارة (حلقة 200) · `GetDocumentsAsync` (≤ 6) · البوابات 1 · الحسابات 1 (بالمعرّفات) · `OrganizationDetails` 1 · الأسعار 1. **المجموع نحو 8 + أنواع المستندات، بلا N+1.** ✅ |
| `DatabaseAdd` (:798) | ما سبق + Series + `FinancialPaymentService.Add` لكل طريقة + تسوية لكل مجموعة + Activity، **في معاملة واحدة** ✅. |
| `ReverseAsync` (:365) | قراءتا بنود (قبل وبعد) + `ReverseItemAsync` **لكل سطر فاتورة** + `CancelAsync` **لكل دفعة** + `UpdatePaymentStatusesAsync` + Activity، في معاملة ✅. الاستدعاءات لكل سطر سببها أن Finance لا يملك عكساً جماعياً معروفاً لنا (لا نطلب منه شيئاً). |

**النتائج:**

| # | النتيجة | الخطورة |
|---|---|---|
| ن1 | **الإشعار الدائن المرتبط بلا فاتورته.** في `PreviewAsync` (:317–327)، إن لم تكن أي فاتورة مرتبطة مختارة لا يُضاف إلى `linkedDocumentIds`، فيعامله `FillAmounts` كرصيد حرّ ويطبّقه على فواتير أخرى. الـ Mockup يمنعه («Select linked invoice first»)، والقصة تقول «Linked credits require their invoice». | 🔴 |
| ن2 | **التغيّر الجزئي للرصيد.** `PreviewAsync` يعيد قراءة الأرصدة ويكتب `OpenAmount` الجديد فوق ما أرسلته الواجهة، فيُحفظ توزيع مختلف عما راجعه المستخدم بلا خطأ. الفحص الحالي (`:334`) يلتقط الإغلاق الكامل فقط. | 🟠 |
| ن3 | **عكس عملية استُعمل جزؤها on-account.** لا فحص قبل `CancelAsync`. إن رفض Finance فالرسالة تقنية؛ وإن قبل، يُلغى مال طُبّق على فاتورة في عملية أخرى. | 🟠 (يُختبر) |
| ن4 | **الزبون:** يدفع بطرق غير إلكترونية، ويستطيع العكس. | 🟠 (قرارك) |
| ن5 | **`UpdatePaymentStatusesAsync` (:501)** يكتب على `dbContext.Invoices` و`dbContext.PurchaseInvoices` مباشرة. | 🟡 قاعدة |
| ن6 | **لا Idempotency.** | 🟡 |
| ن7 | **`IsAuthorized` (:913)** يرجع true. | 🟡 |
| ن8 | **التواريخ:** `DateTime.UtcNow.Date` بدل تاريخ عمل المنظمة، ولا فحص للخانات العشرية. | ⚪ |
| ن9 | **`linkedDocumentIds` في `open-documents`** ضمن الصفحة فقط. | ⚪ |

---

## 6. ما ينقص ومقترح إكماله خطوة خطوة (بطريقة المؤلف، كل خطوة بموافقتك)

| خ | الخطوة | أين وكيف (أصغر كود) | استعلامات إضافية | الحالة |
|---|---|---|---|---|
| 1 | منع الزبون من الطرق غير الإلكترونية ومن العكس | سطر في `ValidatePaymentOperation` (شرط `isCustomer` + طرق) وسطر في أول `ReverseAsync` (`_user.CompanyId`). المقترح كتبتُه سابقاً. | 0 | ينتظر قرارك |
| 2 | الإشعار المرتبط يحتاج فاتورته (ن1) | في نفس حلقة `PreviewAsync` (:319): إن كان `LinkedDocumentIds.Count > 0` ولم تُختر أي فاتورة منها: `throw new CustomInvalidDataException($"Select the invoice linked to {line.DocumentNumber} first.")` | 0 | جاهز للتطبيق |
| 3 | رفض التغيّر الجزئي للرصيد (ن2) | حيث يكتب `PreviewAsync` الرصيد الحالي في السطر: إن أرسلت الواجهة `OpenAmount > 0` وكان مختلفاً عن رصيد Finance، يُرمى «The balance of X changed after it was selected. Refresh and try again.» (نفس نص الفحص الحالي). القيمة 0 = لم تُرسل = لا فحص. | 0 | جاهز للتطبيق |
| 4 | فحص on-account قبل العكس (ن3) | قبل أي كتابة في `ReverseAsync`: قراءة واحدة للبنود المفتوحة لدفعات Finance (`FinancialPaymentId`) بالـ Dictionary. إن كان مجموع الباقي المفتوح لدفعات المجموعة أقل من `OnAccountAmount`، يُرمى «Apply or reverse the on-account balance before reversing this payment.» | +1 | يحتاج تأكيد مفتاح بند الدفعة في Finance (الدفعة = مصدر البند) |
| 5 | `UpdatePaymentStatusesAsync` على الخدمات المالكة (ن5) | دالة في `InvoiceService` و`PurchaseInvoiceService` على `InitialDbSet().AsTracking()`، تُستدعى من نقاطها الحالية. | 0 | المقترح جاهز |
| 6 | Idempotency (D2) | مفتاح في الترويسة + فحص في الخدمة، بلا فهرس إلا إن لزم. | +1 | قرارك |
| 7 | فلاتر الخادم في `open-documents` (D14) | تمرير `Search` (رقم المستند) و`DocumentType` ومدى الاستحقاق كشروط على قراءة البنود المفتوحة نفسها. | 0 | — |
| 8 | تاريخ عمل المنظمة + الخانات العشرية (ن8) | الافتراضي من المنطقة الزمنية للمنظمة. رفض المبلغ الذي فيه خانات أكثر من `Currency.DecimalPlaces` (العملات مقروءة أصلاً مع الأسعار). | 0 | صغير |
| 9 | FX التقديري | إعادة الدالة المحفوظة في ذاكرتي (بقرارك). | 0 | قرارك |
| 10 | قائمة أخطاء موحدة (D1) | DTO أخطاء (رمز، حقل، `documentId`) وجمعها بدل أول خطأ. | 0 | قرارك |
| 11 | المرفقات المؤقتة (PAY-12B) | تحتاج من Storage: رموز مؤقتة، وانتهاء الصلاحية، وفحص الامتداد والحجم. | — | أسئلة لمطور Storage |
| 12 | الدفع الإلكتروني للزبون (PAY-16 + PAY-18) | سجل `Initiated/Pending`، وجلسة لعدة فواتير، وإشعار خادم-لخادم، وترحيل مرة واحدة. | — | أسئلة لمطور Payment |

**⛔ ممنوع حالياً (لا يُكتب له كود):**

| البند | السبب |
|---|---|
| الخصم النقدي | لا بيانات (نسبة + تاريخ) في المستندات أو شروط الدفع. |
| الأقساط | لا بيانات أقساط. |
| إعدادات أنواع المستندات للمنظمة | لا مكان إعداد، وقرارك: لا فلتر حالياً. |
| الحساب الافتراضي حسب نوع الطريقة | لا ربط «حساب ← طريقة» في النظام. |
| ترحيل المصاريف والخصم وفرق الصرف | يحتاج Finance (§7). |

**الترتيب الذي أنصح به:**
1. **2 و3 أولاً:** صحة بيانات، بلا استعلامات.
2. **ثم 1:** بقرارك.
3. **ثم 4:** بعد اختبار سلوك Finance.
4. **ثم 5.**
5. **ثم تشغيل ملف الاختبارات على بيئة حقيقية.**
6. **ثم 6 إلى 10.**

---

## 7. ملاحظات لمطوري الوحدات الأخرى (للشرح فقط، لم أطلب منهم شيئاً)

**Finance:**
- `ReconcileDocumentsItemDto` لا يقبل فرق تسوية (`VarianceType` وسبب)، مع أن Finance يملك الآلية في `ReconciliationLine` و`SettlementReasonCode` و`VarianceDecisionService`. هذا يمنع الخصم النقدي ومصاريف البنك وفرق الصرف من الترحيل عبر التسوية التي نستعملها.
- هل يحترم `FinancialPaymentService.Add` القيمتين `ExchangeRateToLocal` و`ExchangeRateToSystem` (سعر مخصص للدفعة)؟
- ما سلوك `CancelAsync` إن كان بند الدفعة مستعملاً في تسوية أخرى؟
- ترحيل `APCreditNote`: لا استدعاء ترحيل في `APCreditNoteService`.

**Payment:** جلسة دفع لعدة فواتير، وإشعار خادم-لخادم موثوق.

**Storage:** رموز مؤقتة مع انتهاء صلاحية، وفحص الامتداد (PDF/PNG/JPG/JPEG) والحجم (10MB).

---

## 8. ما عليك قبل الإنتاج

- add-migration للجداول الأربعة.
- التأكد أن حزمة OrgDb المرفوعة في Commerce (`26.1218.3193`) تحوي النماذج (البناء ناجح بها).
- تثبيت حزمة Bcl.
- الصلاحيات للنهايات الجديدة.
- موافقة مكتوبة من مدير المنتج على دعم القيود والدفعات المقدمة.
- تشغيل ملف الاختبارات (`IC-3267-PaymentOperation-TestCases-*`) على بيئة حقيقية، مع حالات جديدة:
  - إشعار مرتبط بلا فاتورته (ن1)؛
  - تغيّر رصيد جزئي بين الـ preview والحفظ (ن2)؛
  - عكس بعد استعمال on-account (ن3)؛
  - فترة مغلقة (IC-3209)؛
  - ظهور إشعار المورد الدائن في Outgoing.
