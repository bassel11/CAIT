# IC-3267 — دليل تجربة الدفع: الزبون Online ثم الموظف

نفّذ الدليل من الأعلى إلى الأسفل: القسم 1 (التجهيز)، ثم القسم 2 (الزبون)، ثم القسم 3 (الموظف)، ثم قارن مع القسم 4 (النتيجة النهائية).

**كيف كُتب هذا الدليل:** كل طلب فيه (171 طلباً) شُغّل على كود D: الحالي، والنتيجة المكتوبة هي نتيجة الكود الفعلية. التشغيل كان بقاعدة بيانات في الذاكرة ومزوّد دفع وFinance بديلين. **على SQL حقيقي ومزوّد حقيقي وFinance حقيقي لم يُجرَّب شيء بعد**، وهذا دورك هنا.

**كيف تقرأ المتوقع:**
- الجسم المكتوب جزء من الرد. الرد الحقيقي فيه حقول أكثر.
- `"…"` يعني: أي قيمة غير فارغة.
- أي خطأ يرجع بهذا الشكل: `{ "status": 400, "message": "…" }`.

> **تذكير دائم:** نحن **نقسم** المبلغ على السعر، و`Order` **يضرب**. التجربة C05 هي التي تحسم. التفاصيل في القسم 5.

---

## 1. التجهيز قبل البدء

### الكود والإعدادات

| # | المطلوب | لماذا |
|---|---|---|
| 1 | نسخ ملفات Commerce الخمسة و`Enums/DocumentType.cs` من OrgDb، ونشر OrgDb ثم Commerce | لا Migration جديدة لهذا العمل |
| 2 | سلسلة ترقيم (Series) لـ PaymentOperation | لرقم العملية |
| 3 | الفترة المالية لليوم مفتوحة | الترحيل |
| 4 | ربط `TREASURY / PaymentReceived` في Finance للطرق: `CREDITCARD` و`CASH` و`BANKTRANSFER` | بدون `CREDITCARD` لا يبدأ أي دفع Online |
| 5 | سعر صرف للعملة المحلية، بتاريخ اليوم أو قبله، خلال 12 شهراً | حساب مبلغ المزوّد |
| 6 | بوابة Online فعّالة بمفاتيح **اختبار** | صفحة الدفع |
| 7 | `Frontend:MainUrl` في appsettings الخاص بـ Commerce WebAPI | رابط الرجوع |
| 8 | البوابة مسموحة للشركة أو لمجموعتها | وإلا ترجع القائمة فارغة |
| 9 | جهة اتصال افتراضية ببريد للزبون | المزوّد يطلب البريد |
| 10 | صلاحيات لدور الزبون على: PaymentOperation، PaymentRequests، PaymentTransactions، PaymentGateway، FinancialPayment، OpenItem، Invoice، Company، Currency، OrganizationDetails، Activity | الخدمات المتداخلة تفحص الصلاحية أيضاً |

### الهيدر لكل الطلبات

```text
Authorization: Bearer <التوكن المذكور في الخطوة>
Content-Type: application/json
```

### المتغيرات (Postman Environment)

| المتغير | ما هو |
|---|---|
| `{{baseUrl}}` | عنوان Commerce WebAPI |
| `{{customerToken}}` | مستخدم بوابة لشركة نوعها Customer |
| `{{otherCustomerToken}}` | مستخدم بوابة لشركة زبون أخرى |
| `{{vendorToken}}` و`{{bothToken}}` | مستخدم بوابة لشركة نوعها Vendor، وآخر لشركة نوعها Both |
| `{{employeeToken}}` | موظف |
| `{{customerId}}` `{{otherCustomerId}}` `{{vendorId}}` `{{bothId}}` | معرّفات هذه الشركات الأربع |
| `{{LCY}}` `{{USD}}` `{{EUR}}` | العملة المحلية، وعملة النظام، وعملة ثالثة **بلا سعر صرف**. إن كانت عملة النظام عندك غير USD فضع معرّفها في `{{USD}}` |
| `{{onlineGw}}` `{{onlineGw2}}` | بوابتا Online (مثلاً Stripe وPayPal) |
| `{{codGw}}` `{{bankGw}}` `{{invoiceGw}}` | البوابات الثابتة: `d1e1415a-a5ac-40eb-a93d-c8d0b6bec44c` و`06af3bcf-329f-4b5d-a4f0-f68a6de31b36` و`6e02d9bc-e4b7-487d-9b73-aad1fefb1918` |
| `{{accLCY}}` `{{accUSD}}` | حساب صندوق/بنك بالمحلية، وآخر بـ USD (من E04) |
| `{{today}}` | تاريخ اليوم بصيغة `yyyy-MM-dd` |

متغيرات مثل `{{po01}}` تأتي من الخطوات نفسها: عندما ترى **احفظ**، خذ القيمة من الرد.

### المستندات

كلها **مرحّلة** (ليست Draft) ولم يُدفع منها شيء. اجعل تاريخ استحقاق كل فاتورة بعد التي قبلها. رسائل الخطأ في الدليل تكتب اسم المتغير مكان رقم الفاتورة: `inv14` يعني رقم الفاتورة عندك.

| لمن | المتغيرات والمبالغ بالمحلية |
|---|---|
| الزبون، لقسم الـ Online | `inv01` 1000، `inv02` 5000، `inv03` 1000، `inv04` 2000، `inv05` 800، `inv06` 700، `inv07` 1000، `inv08` 600، `inv09` 500، `inv10` 1000، `inv11` 400، `inv12` 300، `inv13` 300، `inv14` 900، `inv15` 250 |
| الزبون، بعملة النظام | `invUSD` 200، `empUSD` 200 |
| الزبون، لقسم الموظف | `emp01` 1000، `emp02` 1000، `emp03` 500، `emp04` 1000، `emp05` 500، `emp06` 1000، `emp07` 500، `emp08` 500، `emp09` 1000، `emp10` 500، `emp11` 1000، `emp12` 600 |
| الزبون، أرصدة دائنة | `cn1` إشعار دائن معتمد 300 مبني على `emp08`، `cn2` إشعار دائن معتمد 300 غير مرتبط، `ar1` رصيد قيد 100، `dp1` دفعة مقدمة 50 |
| زبون آخر | `invOther` 400 |
| شركة Both | `invBoth` 700، `empBoth` 1000، `pinvBoth` فاتورة شراء 900، `pinv2` فاتورة شراء 800 |
| المورد | `pinv1` فاتورة شراء 800، `vcn1` إشعار دائن 200، `op1` دفعة صادرة غير مطبقة 100، `ap1` رصيد قيد 50 |

**لا وقت لكل هذا؟** أقل مجموعة تغطي الأساس: التدفقات أ، ب، د، هـ، ح للزبون (`inv01` `inv02` `inv07` `inv08` `inv10`)، والتدفقات ب، ج، ط للموظف.

---

## 2. القسم الأول: الزبون (`Customer Online`)

نفّذ الخطوات **بالترتيب**. كل تدفق يستعمل فاتورته الخاصة، فلا يفسد تدفقٌ تدفقاً آخر.

## التدفق أ — الدفع الكامل من البداية إلى النهاية (`inv01` = 1000)

### C01 — المستندات المفتوحة

لا ترسل `companyId`: الشركة تؤخذ من التوكن.

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?direction=Incoming&PageNumber=1&PageSize=50
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{
  "data": [
    { "documentType": "SalesInvoice", "documentId": "{{inv01}}", "direction": "Incoming", "currencyId": "{{LCY}}", "grandTotal": 1000, "remainingAmount": 1000, "status": "Open", "isSelectable": true, "statusReason": null },
    { "documentType": "SalesInvoice", "documentId": "{{inv02}}", "remainingAmount": 5000, "isSelectable": true }
  ]
}
```
تحقق أيضاً: لا يظهر `invOther` (زبون آخر)، ولا أي إشعار دائن أو دفعة.

### C02 — بوابات الدفع المتاحة

تظهر بوابات Online فقط، ولا يظهر النقد ولا التحويل البنكي.

```http
GET {{baseUrl}}/api/PaymentOperations/payment-gateways
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
[
  { "id": "{{onlineGw}}", "gatewayType": "Stripe", "name": "…" },
  { "id": "{{onlineGw2}}", "gatewayType": "PayPal", "name": "…" }
]
```
الاسم والنوع يتبعان بواباتك أنت.

### C03 — المعاينة (لا تحفظ شيئاً)

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv01}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "status": "Initiated",
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentUrl": null,
  "paymentOperationGroups": [
    {
      "currencyId": "{{LCY}}", "exchangeRate": 1, "systemExchangeRate": "…",
      "amount": 1000, "grossAmount": 1000, "creditAmount": 0, "netDueAmount": 1000,
      "cashAmount": 1000, "onAccountAmount": 0, "remainingAmount": 0,
      "localAmount": 1000, "systemAmount": "…",
      "paymentOperationLines": [
        { "documentId": "{{inv01}}", "openAmount": 1000, "cashAmount": 1000, "allocatedAmount": 1000, "remainingAmount": 0 }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "financialPaymentMethod": "CreditCard", "amount": 1000, "financialPaymentId": null }
      ]
    }
  ]
}
```
`systemAmount` = 1000 ÷ سعر المحلية. مثال: السعر 32.5733 ← 30.70. **سجّل هذا الرقم، ستقارنه في C05.**

### C04 — إنشاء الدفع

نفس جسم C03.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv01}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "id": "…",
  "seriesNumber": "…",
  "status": "Pending",
  "paymentUrl": "…",
  "paymentOperationGroups": [ { "amount": 1000, "cashAmount": 1000, "reconciliationId": null } ]
}
```
**احفظ** `id` باسم `{{po01}}`

لم يُرحَّل شيء إلى Finance بعد: الفاتورة ما زالت مفتوحة بـ 1000.

### C05 — قراءة الدفع قبل السداد

يرجع نفس الرابط، فيستطيع الزبون إكمال الدفع لاحقاً.

```http
GET {{baseUrl}}/api/PaymentOperations/{{po01}}
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po01}}", "status": "Pending", "paymentUrl": "…" }
```
**السعر:** افتح `paymentUrl` وقارن المبلغ المعروض مع `systemAmount` من C03. يجب أن يتساويا. راجع القسم 5 (نحن نقسم و`Order` يضرب).

### C06 — تأكيد قبل السداد

لم يدفع الزبون بعد، فلا يتغير شيء.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po01}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po01}}", "status": "Pending" }
```

**الآن ادفع:** افتح `paymentUrl` في المتصفح وادفع بحساب اختبار البوابة. بعد السداد يعيدك المزوّد إلى:

```text
{Frontend:MainUrl}/customer/payments/return?documentId={{po01}}&paymentMethodId={{onlineGw}}
```

صفحة الواجهة تأخذ `documentId` وتستدعي `confirm`. في Postman استدعه أنت:

### C07 — تأكيد بعد السداد

```http
POST {{baseUrl}}/api/PaymentOperations/{{po01}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{
  "id": "{{po01}}",
  "status": "Posted",
  "paymentUrl": null,
  "paymentOperationGroups": [
    { "cashAmount": 1000, "onAccountAmount": 0, "remainingAmount": 0, "reconciliationId": "…",
      "paymentOperationMethods": [ { "financialPaymentMethod": "CreditCard", "amount": 1000, "financialPaymentId": "…" } ] }
  ]
}
```
**احفظ** `paymentOperationGroups[0].paymentOperationMethods[0].financialPaymentId` باسم `{{fp01}}`

### C08 — تأكيد مرة ثانية (تحديث الصفحة)

نفس النتيجة ونفس `financialPaymentId`. لا دفعة ثانية.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po01}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po01}}", "status": "Posted", "paymentOperationGroups": [ { "paymentOperationMethods": [ { "financialPaymentId": "{{fp01}}" } ] } ] }
```

### C09 — حالة الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{inv01}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "id": "{{inv01}}", "paymentStatus": "Paid" }
```

### C10 — المستندات المفتوحة بعد الدفع

`inv01` اختفت.

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?direction=Incoming&PageNumber=1&PageSize=50
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{inv02}}", "remainingAmount": 5000 } ] }
```

### C11 — قائمة دفعات الزبون

القائمة ترجع المجموعات بلا أسطر ولا طرق دفع.

```http
GET {{baseUrl}}/api/PaymentOperations?PageNumber=1&PageSize=20
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "id": "{{po01}}", "status": "Posted", "companyId": "{{customerId}}" } ] }
```

### C12 — زبون آخر يفتح نفس الدفع

```http
GET {{baseUrl}}/api/PaymentOperations/{{po01}}
Authorization: Bearer {{otherCustomerToken}}
```
**المتوقع: 404**

```json
{ "status": 404, "message": "…" }
```

## التدفق ب — دفع جزئي ثم دفع الباقي (`inv02` = 5000)

### C20 — دفع 3000 من 5000

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv02}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 3000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "status": "Pending",
  "paymentOperationGroups": [
    { "amount": 3000, "grossAmount": 5000, "cashAmount": 3000, "onAccountAmount": 0, "remainingAmount": 2000,
      "paymentOperationLines": [ { "openAmount": 5000, "cashAmount": 3000, "remainingAmount": 2000 } ] }
  ]
}
```
**احفظ** `id` باسم `{{po02}}` واحفظ `seriesNumber` باسم `{{no02}}`

### C21 — محاولة دفع الباقي والأول لم يكتمل

الفاتورة تكون في دفع Online واحد مفتوح فقط.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv02}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 2000 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "A selected invoice is in online payment {{no02}}. Complete it or cancel it first." }
```

**ادفع الرابط الأول (3000)،** ثم:

### C22 — تأكيد الأول

```http
POST {{baseUrl}}/api/PaymentOperations/{{po02}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po02}}", "status": "Posted" }
```

### C23 — حالة الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{inv02}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "PartiallyPaid" }
```

### C24 — المتبقي في القائمة

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?direction=Incoming&PageNumber=1&PageSize=50
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{inv02}}", "grandTotal": 5000, "remainingAmount": 2000, "status": "PartiallyCleared", "isSelectable": true } ] }
```

### C25 — دفع الباقي 2000

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv02}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 2000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending", "paymentOperationGroups": [ { "cashAmount": 2000, "remainingAmount": 0 } ] }
```
**احفظ** `id` باسم `{{po03}}`

**ادفع الرابط،** ثم:

### C26 — تأكيد الثاني

```http
POST {{baseUrl}}/api/PaymentOperations/{{po03}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po03}}", "status": "Posted" }
```

### C27 — حالة الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{inv02}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "Paid" }
```

## التدفق ج — عدة فواتير في دفع واحد

### C30 — 1500 على فاتورتين: الأقدم استحقاقاً أولاً

`inv03` = 1000 (استحقاق أقدم) و`inv04` = 2000. أرسلناهما بالعكس عمداً: الترتيب يتبع تاريخ الاستحقاق لا ترتيب الإرسال.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv04}}" },
        { "documentType": "SalesInvoice", "documentId": "{{inv03}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1500 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "status": "Pending",
  "paymentOperationGroups": [
    { "amount": 1500, "grossAmount": 3000, "cashAmount": 1500, "remainingAmount": 1500,
      "paymentOperationLines": [
        { "documentId": "{{inv03}}", "cashAmount": 1000, "remainingAmount": 0 },
        { "documentId": "{{inv04}}", "cashAmount": 500, "remainingAmount": 1500 }
      ] }
  ]
}
```
**احفظ** `id` باسم `{{po04}}`

في صفحة المزوّد يظهر سطران، ومجموعهما يساوي المبلغ تماماً.

**ادفع الرابط،** ثم:

### C31 — تأكيد

```http
POST {{baseUrl}}/api/PaymentOperations/{{po04}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po04}}", "status": "Posted" }
```

### C32 — الفاتورة الأقدم

```http
GET {{baseUrl}}/api/Invoices/{{inv03}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "Paid" }
```

### C33 — الفاتورة الأحدث

```http
GET {{baseUrl}}/api/Invoices/{{inv04}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "PartiallyPaid" }
```

### C34 — مبلغ محدد لكل فاتورة

`requestedAmount` يحدد حصة كل فاتورة: 300 من `inv05` (800) و200 من `inv06` (700).

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv05}}", "requestedAmount": 300 },
        { "documentType": "SalesInvoice", "documentId": "{{inv06}}", "requestedAmount": 200 }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 500 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "status": "Pending",
  "paymentOperationGroups": [
    { "amount": 500, "cashAmount": 500, "onAccountAmount": 0,
      "paymentOperationLines": [
        { "documentId": "{{inv05}}", "requestedAmount": 300, "cashAmount": 300, "remainingAmount": 500 },
        { "documentId": "{{inv06}}", "requestedAmount": 200, "cashAmount": 200, "remainingAmount": 500 }
      ] }
  ]
}
```
**احفظ** `id` باسم `{{po05}}`

**ادفع الرابط،** ثم:

### C35 — تأكيد

```http
POST {{baseUrl}}/api/PaymentOperations/{{po05}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po05}}", "status": "Posted" }
```

## التدفق د — التكرار والإلغاء (`inv07` = 1000)

### C40 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv07}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending", "paymentUrl": "…" }
```
**احفظ** `id` باسم `{{po06}}` واحفظ `seriesNumber` باسم `{{no06}}` واحفظ `paymentUrl` باسم `{{url06}}`

### C41 — نفس الطلب مرة ثانية

يرجع **نفس** الدفع ونفس الرابط، ولا ينشئ دفعاً جديداً.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv07}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "id": "{{po06}}", "seriesNumber": "{{no06}}", "status": "Pending", "paymentUrl": "{{url06}}" }
```

### C42 — نفس الفاتورة بمبلغ مختلف

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv07}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 500 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "A selected invoice is in online payment {{no06}}. Complete it or cancel it first." }
```

### C43 — نفس الفاتورة ببوابة أخرى

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv07}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw2}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "A selected invoice is in online payment {{no06}}. Complete it or cancel it first." }
```

### C44 — إلغاء دفع لم يُسدَّد

```http
POST {{baseUrl}}/api/PaymentOperations/{{po06}}/cancel
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po06}}", "status": "Cancelled", "paymentUrl": null }
```

### C45 — إلغاء مرة ثانية

```http
POST {{baseUrl}}/api/PaymentOperations/{{po06}}/cancel
Authorization: Bearer {{customerToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Only an online payment that is not completed can be cancelled." }
```

### C46 — تأكيد دفع ملغى لم يُسدَّد

يبقى ملغى.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po06}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po06}}", "status": "Cancelled" }
```

### C47 — دفع جديد بعد الإلغاء

الفاتورة أصبحت حرة.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv07}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw2}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending", "paymentUrl": "…" }
```
**احفظ** `id` باسم `{{po07}}`

اتركه أو ألغه بـ `POST /{{po07}}/cancel`.

## التدفق هـ — ألغى الزبون بعد أن دفع (`inv08` = 600)

### C50 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv08}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 600 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po08}}`

**ادفع الرابط وأغلق الصفحة قبل الرجوع إلى الموقع.** لا تستدعِ `confirm`.

### C51 — إلغاء

المال حُصِّل فعلاً، فيُرحَّل الدفع بدل أن يُلغى.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po08}}/cancel
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po08}}", "status": "Posted" }
```
**للواجهة:** زر الإلغاء قد يرجع `Posted`. اعرض عندها رسالة «تم الدفع».

## التدفق و — دُفع الرابط القديم بعد الإلغاء (`inv13` = 300)

### C55 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv13}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 300 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po09}}`

افتح الرابط واترك الصفحة مفتوحة.

### C56 — إلغاء

```http
POST {{baseUrl}}/api/PaymentOperations/{{po09}}/cancel
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "status": "Cancelled" }
```

**الآن أكمل الدفع في الصفحة المفتوحة.** (الإلغاء عندنا لا يغلق الجلسة عند المزوّد.)

### C57 — تأكيد

المال لا يضيع: يُرحَّل الدفع.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po09}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po09}}", "status": "Posted" }
```

## التدفق ز — انتهاء المدة (`inv09` = 500)

### C60 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv09}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 500 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po10}}`

**لا تدفع. انتظر أكثر من 23 ساعة** (أكمل باقي التدفقات وارجع غداً)، ثم:

### C61 — تأكيد بعد انتهاء المدة

```http
POST {{baseUrl}}/api/PaymentOperations/{{po10}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po10}}", "status": "Expired", "paymentUrl": null }
```

### C62 — دفع جديد لنفس الفاتورة

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv09}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 500 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending", "paymentUrl": "…" }
```
**احفظ** `id` باسم `{{po11}}`

**بديل بلا C61:** إذا أنشأ الزبون دفعاً جديداً مباشرة بعد 23 ساعة، يتحول القديم إلى `Expired` وحده وينشأ الجديد.

### دُفع الرابط ولم يُؤكَّد، ثم مرّت 23 ساعة (`inv15` = 250)

### C63 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv15}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 250 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po16}}` واحفظ `seriesNumber` باسم `{{no16}}`

**ادفع الرابط وأغلق الصفحة. لا تستدعِ `confirm`.** انتظر أكثر من 23 ساعة، ثم:

### C64 — دفع جديد لنفس الفاتورة

النظام يفحص القديم أولاً، فيجده مدفوعاً ويرحّله، ويمنع الدفع الثاني.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv15}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 250 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "A selected invoice is in online payment {{no16}}. Refresh and try again." }
```

### C64b — القديم أصبح مرحّلاً

```http
GET {{baseUrl}}/api/PaymentOperations/{{po16}}
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po16}}", "status": "Posted" }
```

## التدفق ح — تغيّر الرصيد قبل التأكيد (`inv10` = 1000)

### C65 — الزبون ينشئ دفع 1000

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv10}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po12}}`

### C66 — الموظف يقبض 400 نقداً من نفس الفاتورة

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv10}}", "requestedAmount": 400 }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 400 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted" }
```

**الزبون يدفع الرابط (1000)،** ثم:

### C67 — تأكيد

المتبقي كان 600 فقط، فتذهب 400 الزائدة إلى حساب الزبون. لا يضيع شيء.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po12}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{
  "id": "{{po12}}", "status": "Posted",
  "paymentOperationGroups": [ { "amount": 1000, "cashAmount": 600, "onAccountAmount": 400, "paymentOperationLines": [ { "openAmount": 600, "cashAmount": 600, "remainingAmount": 0 } ] } ]
}
```

### C68 — الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{inv10}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "Paid" }
```
الـ 400 تظهر للموظف في open-documents سطراً `IncomingPayment` بمتبقٍّ 400.

## التدفق ط — حُصِّل المال وفشل الترحيل (`inv11` = 400)

### C70 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv11}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 400 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po13}}` واحفظ `seriesNumber` باسم `{{no13}}`

**الآن اجعل الترحيل يفشل:** أغلق الفترة المالية لليوم في Finance. ثم **ادفع الرابط**.

### C71 — تأكيد

المال عند المزوّد، والدفع يبقى ظاهراً ليُعاد ترحيله.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po13}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po13}}", "status": "PostingFailed" }
```

**افتح الفترة من جديد.**

### C72 — محاولة دفع نفس الفاتورة مرة ثانية

ممنوعة، لأن المال حُصِّل.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv11}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 400 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "A selected invoice is already paid online in {{no13}}. The payment is being processed." }
```

### C73 — إلغاء دفع حُصِّل ماله

```http
POST {{baseUrl}}/api/PaymentOperations/{{po13}}/cancel
Authorization: Bearer {{customerToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Only an online payment that is not completed can be cancelled." }
```

### C74 — تأكيد من جديد

يُرحَّل بلا سحب جديد من الزبون.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po13}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po13}}", "status": "Posted" }
```

## التدفق ي — تعذّر فتح صفحة الدفع (`inv12` = 300)

**ضع مفتاحاً خاطئاً مؤقتاً في إعدادات البوابة،** ثم:

### C80 — إنشاء دفع

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv12}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 300 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "The online payment could not be started. Try again later or contact the company." }
```

### C81 — القائمة تُظهر محاولة فاشلة

```http
GET {{baseUrl}}/api/PaymentOperations?PageNumber=1&PageSize=50
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "status": "Failed" } ] }
```

**أعد المفتاح الصحيح.**

### C82 — محاولة جديدة

المحاولة الفاشلة لا تمنع الدفع.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv12}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 300 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending", "paymentUrl": "…" }
```
**احفظ** `id` باسم `{{po14}}`

## التدفق ك — العملات

### C85 — عملتان في دفع Online واحد

كل عملة بدفع مستقل.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 900 }
      ]
    },
    {
      "direction": "Incoming",
      "currencyId": "{{USD}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{invUSD}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 200 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Pay each currency in a separate online payment." }
```

### C86 — فاتورة بعملة النظام (200 USD)

المبلغ عند المزوّد = 200 تماماً، لأن عملة النظام سعرها 1.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{USD}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{invUSD}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 200 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "status": "Pending",
  "paymentOperationGroups": [ { "currencyId": "{{USD}}", "systemExchangeRate": 1, "exchangeRate": "…", "amount": 200, "systemAmount": 200, "localAmount": "…" } ]
}
```
**احفظ** `id` باسم `{{po15}}`

`exchangeRate` = سعر المحلية (مثال 32.5733)، و`localAmount` = 200 × السعر (6514.66).

**ادفع الرابط،** ثم:

### C87 — تأكيد

```http
POST {{baseUrl}}/api/PaymentOperations/{{po15}}/confirm
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po15}}", "status": "Posted" }
```

## التدفق ل — ما يظهر لكل نوع مستخدم

### C90 — الزبون يرسل شركة غيره

يُهمل `companyId` المرسل، وتُستعمل شركة التوكن.

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?companyId={{otherCustomerId}}&direction=Incoming&PageNumber=1&PageSize=50
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{inv14}}", "companyId": "{{customerId}}" } ] }
```

### C91 — زبون ومورد معاً، وارد

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?direction=Incoming&PageNumber=1&PageSize=50
Authorization: Bearer {{bothToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{invBoth}}", "documentType": "SalesInvoice", "isSelectable": true } ] }
```

### C92 — زبون ومورد معاً، صادر

فواتير الشراء للعرض فقط.

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?direction=Outgoing&PageNumber=1&PageSize=50
Authorization: Bearer {{bothToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{pinvBoth}}", "documentType": "PurchaseInvoice", "isSelectable": false, "statusReason": "Purchase invoices are paid by the company." } ] }
```

### C93 — مورد فقط

يرى فواتير شرائه للعرض فقط، ولو أرسل `Incoming`.

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?direction=Incoming&PageNumber=1&PageSize=50
Authorization: Bearer {{vendorToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{pinv1}}", "documentType": "PurchaseInvoice", "isSelectable": false } ] }
```

### C94 — مورد يحاول الدفع

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{vendorToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 900 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "The business partner is not a customer." }
```

## التدفق م — الإعدادات الناقصة

**اجعل مجموعة الزبون تسمح بالنقد فقط،** ثم:

### C100 — لا بوابة Online متاحة

القائمة فارغة. الواجهة تخفي زر الدفع.

```http
GET {{baseUrl}}/api/PaymentOperations/payment-gateways
Authorization: Bearer {{customerToken}}
```
**المتوقع: 200**

```json
[]
```

### C101 — إرسال بوابة غير مسموحة

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 900 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "This payment method is not available for your account." }
```

**أعد إعداد المجموعة. ثم احذف مؤقتاً ربط `TREASURY / PaymentReceived / CREDITCARD` في Finance:**

### C102 — ربط محاسبي ناقص

يتوقف الزبون **قبل** أن يدفع.

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 900 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Online payment is not configured. Please contact the company." }
```

**أعد الربط. ثم أفرغ بريد جهة الاتصال الافتراضية وبريد الشركة:**

### C103 — لا بريد للزبون

الخطأ يظهر عند الإنشاء (لا في المعاينة)، ولا يُحفظ شيء.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 900 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "An email is required in the default contact to pay online." }
```

**أعد البريد. وهذه الحالة فقط إذا كانت لديك بيئة بلا سعر للمحلية خلال آخر 12 شهراً:**

### C104 — لا سعر صرف

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 900 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "No exchange rate is defined for the currency of this payment." }
```

## التدفق ن — رسائل الرفض للزبون

كلها `POST {{baseUrl}}/api/PaymentOperations/preview` بتوكن الزبون. النتيجة `400` بالرسالة المكتوبة. لا يُحفظ شيء. `inv14` = 900 مفتوحة.

| # | الحالة | الجسم | الرسالة |
|---|---|---|---|
| V01 | مبلغ أكبر من الفواتير | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }] }] }` | `The payment amount (1000) exceeds the balance of the selected invoices (900).` |
| V02 | `requestedAmount` أكبر من المتبقي | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}", "requestedAmount": 950 }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The amount for inv14 (950) exceeds its remaining amount (900).` |
| V03 | المبلغ أكبر من مجموع `requestedAmount` | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}", "requestedAmount": 100 }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The payment amount (900) exceeds the balance of the selected invoices (100).` |
| V04 | فاتورة زبون آخر | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{invOther}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 400 }] }] }` | `A selected document is not posted to accounting or does not belong to this business partner.` |
| V05 | فاتورة مدفوعة | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv01}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }] }] }` | `inv01: The invoice is already paid.` |
| V06 | نفس الفاتورة مرتين | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }, { "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `A document can appear only once in a payment.` |
| V07 | `requestedAmount` سالب | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}", "requestedAmount": -5 }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The amount for each document cannot be negative.` |
| V08 | مبلغ صفر | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 0 }] }] }` | `The amount for each payment method must be greater than zero.` |
| V09 | بلا طريقة دفع | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [] }] }` | `Enter a payment amount or select a credit to apply.` |
| V10 | بلا فواتير (دفعة على الحساب) | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 100 }] }] }` | `The payment amount (100) exceeds the balance of the selected invoices (0).` |
| V11 | طريقتا دفع | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 400 }, { "paymentGatewayId": "{{onlineGw2}}", "amount": 500 }] }] }` | `An online payment uses one payment method only.` |
| V12 | نقد أو تحويل | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 900 }] }] }` | `A customer can only pay online.` |
| V13 | بوابة Offline | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{codGw}}", "amount": 900 }] }] }` | `A customer can only pay online.` |
| V14 | إشعار دائن | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }, { "documentType": "CustomerCreditNote", "documentId": "{{cn1}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 600 }] }] }` | `A customer can only pay sales invoices.` |
| V15 | اتجاه صادر | `{ "direction": "Outgoing", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Outgoing", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "PurchaseInvoice", "documentId": "{{pinvBoth}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `A customer can only make incoming payments.` |
| V16 | إرسال حساب محاسبي | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "glAccountId": "{{accLCY}}", "amount": 900 }] }] }` | `The account cannot be selected for an online payment.` |
| V17 | مرفقات | `{ "assetIds": ["{{asset1}}"], "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `A customer cannot attach files to a payment.` |
| V18 | عملة المجموعة غير عملة الفاتورة | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{USD}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `inv14 belongs to another payment group (direction or currency).` |
| V19 | بوابة غير موجودة | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "00000000-0000-0000-0000-000000000001", "amount": 900 }] }] }` | `The selected payment gateway was not found or is not active.` |
| V20 | بلا اتجاه | `{ "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `Choose the payment direction.` |
| V21 | سعر صرف يدوي | `{ "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{USD}}", "exchangeRate": 3, "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{empUSD}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 200 }] }] }` | `A custom exchange rate is not supported yet. The accounting rate on … is ….` |
| V22 | ملاحظة أطول من 100 حرف | `{ "notes": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The notes must not exceed 100 characters.` |

هذه تظهر عند **الإنشاء** `POST {{baseUrl}}/api/PaymentOperations` فقط، لا في المعاينة:

| # | الحالة | الجسم | الرسالة |
|---|---|---|---|
| V30 | بلا روابط الرجوع | `{ "direction": "Incoming", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The return url and the cancel url are required to pay online.` |
| V31 | رابط نسبي مع `useRelativeUrls = false` | `{ "useRelativeUrls": false, "direction": "Incoming", "returnUrl": "/customer/payments/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The return url must start with https or http` |
| V32 | رابط الإلغاء نسبي مع `useRelativeUrls = false` | `{ "useRelativeUrls": false, "direction": "Incoming", "returnUrl": "https://shop.example.com/return", "cancelUrl": "/customer/payments/cancel", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{inv14}}" }], "paymentOperationMethods": [{ "paymentGatewayId": "{{onlineGw}}", "amount": 900 }] }] }` | `The cancel url must start with https or http` |

## التدفق س — ما يحتاج طلبين في نفس اللحظة (يدوي)

في Postman: افتح نافذتين واضغط Send فيهما معاً، أو استعمل Runner بتوازٍ 2.

| # | الحالة | المتوقع | ملاحظة |
|---|---|---|---|
| M1 | `confirm` مرتين في نفس اللحظة بعد السداد | الاثنان يرجعان `Posted` بنفس `financialPaymentId`. دفعة واحدة في Finance | محمي بقفل السجل. قد يظهر سطران في `PaymentTransactions`، بلا أثر محاسبي |
| M2 | `confirm` و`cancel` معاً بعد السداد | الحالة النهائية `Posted`. ودفعة واحدة في Finance | محمي |
| M3 | `confirm` و`cancel` معاً **قبل** السداد | الحالة النهائية `Cancelled` | محمي |
| M4 | ضغط زر الدفع مرتين في نفس اللحظة تماماً (`POST` مكرر) | **قد ينشأ دفعان** لنفس الفاتورة، أو يفشل أحدهما بـ `500` | **غير محمي.** الواجهة تعطّل الزر بعد أول ضغطة. مؤجل بعلمك |

## التدفق ع — لكل مزوّد

أعد **التدفق أ** (C03 ← C09) مرة لكل بوابة عندك، بتغيير `paymentGatewayId` فقط.

| البوابة | ما تتحقق منه | المتوقع اليوم |
|---|---|---|
| Stripe | المبلغ، البريد، سطور الفواتير، الرجوع إلى الموقع | يعمل. عملة بلا كسور أو بثلاث منازل تُحسب خطأً (الضرب ×100 ثابت في كود المؤلف) |
| PayPal | الرجوع ثم `confirm` | المال يُسحب **عند `confirm`** لا عند موافقة الزبون. لذلك في التدفق هـ الإلغاء نفسه يسحب المال ويرحّله. وإن سُحب المال ولم يُحفظ الرد، يبقى الدفع `Pending` ولا يتأكد (`ORDER_ALREADY_CAPTURED`). مؤجل بعلمك |
| iKhokha | **العملة** | المزوّد يحصّل ZAR دائماً. إن لم تكن عملة النظام ZAR فالمبلغ خطأ. مؤجل بعلمك |
| Square | `confirm` بعد السداد | **لا يتأكد:** دالة الفحص فارغة في خدمة Payment. يبقى `Pending` |

## 3. القسم الثاني: الموظف (`Employee`)

الغرض: التأكد أن عمل الـ Online **لم يغيّر** شيئاً في مسار الموظف. الموظف يرحّل فوراً: `Posted` مباشرة، بلا رابط وبلا `confirm`.

## التدفق أ — القوائم

### E01 — مستندات الزبون

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?companyId={{customerId}}&direction=Incoming&PageNumber=1&PageSize=100
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{
  "data": [
    { "documentType": "SalesInvoice", "documentId": "{{emp01}}", "remainingAmount": 1000, "isSelectable": true },
    { "documentType": "CustomerCreditNote", "documentId": "{{cn1}}", "remainingAmount": 300, "linkedDocumentIds": ["{{emp08}}"], "isSelectable": true },
    { "documentType": "CustomerCreditNote", "documentId": "{{cn2}}", "remainingAmount": 300, "linkedDocumentIds": [], "isSelectable": true },
    { "documentType": "ARAdjustment", "documentId": "{{ar1}}", "remainingAmount": 100, "isSelectable": true },
    { "documentType": "IncomingPayment", "documentId": "{{dp1}}", "stage": "Interim", "remainingAmount": 50, "isSelectable": true }
  ]
}
```
الفرق عن الزبون: الموظف يرى الأرصدة الدائنة أيضاً.

### E02 — مستندات المورد

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?companyId={{vendorId}}&direction=Outgoing&PageNumber=1&PageSize=50
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{
  "data": [
    { "documentType": "PurchaseInvoice", "documentId": "{{pinv1}}", "direction": "Outgoing", "remainingAmount": 800, "isSelectable": true },
    { "documentType": "VendorCreditNote", "documentId": "{{vcn1}}", "remainingAmount": 200, "isSelectable": true },
    { "documentType": "OutgoingPayment", "documentId": "{{op1}}", "remainingAmount": 100, "isSelectable": true },
    { "documentType": "APAdjustment", "documentId": "{{ap1}}", "remainingAmount": 50, "isSelectable": true }
  ]
}
```

### E03 — الاتجاهان معاً

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?companyId={{bothId}}&direction=Both&PageNumber=1&PageSize=50
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{
  "data": [
    { "documentType": "SalesInvoice", "documentId": "{{empBoth}}", "direction": "Incoming", "isSelectable": true },
    { "documentType": "PurchaseInvoice", "documentId": "{{pinv2}}", "direction": "Outgoing", "isSelectable": true }
  ]
}
```

### E04 — حسابات الصندوق والبنك

حسابات المحلية + الحسابات بلا عملة. لا يظهر حساب USD.

```http
GET {{baseUrl}}/api/PaymentOperations/payment-accounts?currencyId={{LCY}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
[ { "code": "…", "currencyId": null }, { "id": "{{accLCY}}", "currencyId": "{{LCY}}" } ]
```
عدد الحسابات وأرقامها حسب دليل حساباتك.

## التدفق ب — دفع نقدي كامل (`emp01` = 1000)

### E10 — المعاينة

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{employeeToken}}
```
```json
{
  "postingDate": "{{today}}",
  "referenceNumber": "P1",
  "notes": "full cash",
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp01}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "glAccountId": "{{accLCY}}", "amount": 1000, "referenceNumber": "C-1" }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "paymentUrl": null,
  "paymentOperationGroups": [
    { "exchangeRate": 1, "amount": 1000, "grossAmount": 1000, "creditAmount": 0, "cashAmount": 1000, "onAccountAmount": 0, "remainingAmount": 0,
      "paymentOperationLines": [ { "documentId": "{{emp01}}", "openAmount": 1000, "cashAmount": 1000, "allocatedAmount": 1000, "remainingAmount": 0 } ],
      "paymentOperationMethods": [ { "financialPaymentMethod": "Cash", "glAccountId": "{{accLCY}}", "amount": 1000, "referenceNumber": "C-1" } ] }
  ]
}
```

### E11 — الحفظ

يُرحَّل فوراً.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "postingDate": "{{today}}",
  "referenceNumber": "P1",
  "notes": "full cash",
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp01}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "glAccountId": "{{accLCY}}", "amount": 1000, "referenceNumber": "C-1" }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{
  "status": "Posted",
  "paymentUrl": null,
  "paymentOperationGroups": [
    { "exchangeRate": 1, "amount": 1000, "grossAmount": 1000, "creditAmount": 0, "cashAmount": 1000, "onAccountAmount": 0, "remainingAmount": 0,
      "paymentOperationLines": [ { "documentId": "{{emp01}}", "openAmount": 1000, "cashAmount": 1000, "allocatedAmount": 1000, "remainingAmount": 0 } ],
      "paymentOperationMethods": [ { "financialPaymentMethod": "Cash", "glAccountId": "{{accLCY}}", "amount": 1000, "referenceNumber": "C-1", "financialPaymentId": "…" } ] }
  ]
}
```
**احفظ** `id` باسم `{{eo01}}`

### E12 — قراءة العملية

```http
GET {{baseUrl}}/api/PaymentOperations/{{eo01}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "id": "{{eo01}}", "status": "Posted", "paymentUrl": null, "referenceNumber": "P1", "notes": "full cash", "paymentOperationGroups": [ { "reconciliationId": "…", "paymentOperationMethods": [ { "financialPaymentId": "…" } ] } ] }
```

### E13 — الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{emp01}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "Paid" }
```

### E14 — القائمة لهذا الزبون

```http
GET {{baseUrl}}/api/PaymentOperations?PageNumber=1&PageSize=20&Filter.Logic=AND&Filter.Conditions[0].Field=CompanyId&Filter.Conditions[0].Operator=Equals&Filter.Conditions[0].Value={{customerId}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "id": "{{eo01}}", "status": "Posted" } ] }
```

## التدفق ج — المبالغ

### E20 — دفع جزئي 400 من 1000

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp02}}", "requestedAmount": 400 }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 400 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "cashAmount": 400, "paymentOperationLines": [ { "allocatedAmount": 400, "remainingAmount": 600 } ] } ] }
```

### E21 — الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{emp02}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "PartiallyPaid" }
```

### E22 — مال أكثر من الفاتورة: 700 على `emp03` (500)

**هذا مسموح للموظف فقط** (الزبون يُرفض، V01). الزائد يبقى على الحساب.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp03}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 700 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "amount": 700, "cashAmount": 500, "onAccountAmount": 200, "remainingAmount": 0 } ] }
```
**احفظ** `paymentOperationGroups[0].paymentOperationMethods[0].financialPaymentId` باسم `{{ip1}}`

### E23 — الزائد يظهر رصيداً

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?companyId={{customerId}}&direction=Incoming&PageNumber=1&PageSize=100
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentType": "IncomingPayment", "documentId": "{{ip1}}", "stage": "Final", "remainingAmount": 200, "isSelectable": true } ] }
```

### E24 — مال أقل من الفاتورتين: 1200 على 1000 + 500

الأقدم استحقاقاً أولاً.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp04}}" },
        { "documentType": "SalesInvoice", "documentId": "{{emp05}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 1200 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "grossAmount": 1500, "cashAmount": 1200, "remainingAmount": 300, "paymentOperationLines": [ { "documentId": "{{emp04}}", "cashAmount": 1000, "remainingAmount": 0 }, { "documentId": "{{emp05}}", "cashAmount": 200, "remainingAmount": 300 } ] } ] }
```

### E25 — على الحساب فقط، بلا فواتير

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 250 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "amount": 250, "cashAmount": 0, "onAccountAmount": 250, "paymentOperationLines": [] } ] }
```
**احفظ** `paymentOperationGroups[0].paymentOperationMethods[0].financialPaymentId` باسم `{{ip2}}`

## التدفق د — طرق الدفع

### E30 — نقد + تحويل بمصاريف + بطاقة (`emp06` = 1000)

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp06}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "glAccountId": "{{accLCY}}", "amount": 300, "referenceNumber": "C-5" },
        { "financialPaymentMethod": "BankTransfer", "glAccountId": "{{accLCY}}", "amount": 500, "referenceNumber": "TR-5", "bankCharges": 2.5, "chargeBearer": "BusinessPartner" },
        { "financialPaymentMethod": "CreditCard", "amount": 200, "referenceNumber": "CC-5" }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "amount": 1000, "bankChargesAmount": 2.5, "remainingAmount": 0, "paymentOperationMethods": [ { "financialPaymentMethod": "Cash", "amount": 300, "financialPaymentId": "…" }, { "financialPaymentMethod": "BankTransfer", "amount": 500, "bankCharges": 2.5, "chargeBearer": "BusinessPartner", "transferDate": "…", "financialPaymentId": "…" }, { "financialPaymentMethod": "CreditCard", "amount": 200, "financialPaymentId": "…" } ] } ] }
```
في Finance: ثلاث دفعات.

### E31 — بوابات Offline (`emp07` = 500)

الطريقة تؤخذ من البوابة.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp07}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{bankGw}}", "amount": 300 },
        { "paymentGatewayId": "{{codGw}}", "amount": 200 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "paymentOperationMethods": [ { "paymentGatewayId": "{{bankGw}}", "financialPaymentMethod": "BankTransfer", "chargeBearer": "Company", "transferDate": "…" }, { "paymentGatewayId": "{{codGw}}", "financialPaymentMethod": "Cash" } ] } ] }
```

## التدفق هـ — الأرصدة الدائنة

### E40 — إشعار دائن مرتبط، بلا مال (`emp08` = 500 و`cn1` = 300)

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp08}}" },
        { "documentType": "CustomerCreditNote", "documentId": "{{cn1}}" }
      ],
      "paymentOperationMethods": []
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "amount": 0, "grossAmount": 500, "creditAmount": 300, "netDueAmount": 200, "cashAmount": 0, "remainingAmount": 200, "paymentOperationMethods": [] } ] }
```

### E41 — كل الأنواع + مال (`emp09` = 1000)

`cn2` 300 + `ip1` 200 + `ar1` 100 + `dp1` 50 = 650 أرصدة، و350 نقداً.

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp09}}" },
        { "documentType": "CustomerCreditNote", "documentId": "{{cn2}}" },
        { "documentType": "IncomingPayment", "documentId": "{{ip1}}" },
        { "documentType": "ARAdjustment", "documentId": "{{ar1}}" },
        { "documentType": "IncomingPayment", "documentId": "{{dp1}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 350 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "grossAmount": 1000, "creditAmount": 650, "netDueAmount": 350, "cashAmount": 350, "onAccountAmount": 0, "remainingAmount": 0 } ] }
```
إذا كان نوع سطر الدفعة المقدمة في E01 مختلفاً عندك، استعمل `documentType` كما رجع.

### E42 — الفاتورة

```http
GET {{baseUrl}}/api/Invoices/{{emp09}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "Paid" }
```

## التدفق و — المورد والاتجاهان

### E50 — صادر: فاتورة شراء 800 بأرصدة 350 وتحويل 450

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Outgoing",
  "companyId": "{{vendorId}}",
  "paymentOperationGroups": [
    {
      "direction": "Outgoing",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "PurchaseInvoice", "documentId": "{{pinv1}}" },
        { "documentType": "VendorCreditNote", "documentId": "{{vcn1}}" },
        { "documentType": "OutgoingPayment", "documentId": "{{op1}}" },
        { "documentType": "APAdjustment", "documentId": "{{ap1}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "BankTransfer", "glAccountId": "{{accLCY}}", "amount": 450, "referenceNumber": "OUT-10", "bankCharges": 5, "chargeBearer": "Company" }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "direction": "Outgoing", "paymentOperationGroups": [ { "direction": "Outgoing", "creditAmount": 350, "cashAmount": 450, "bankChargesAmount": 5, "remainingAmount": 0 } ] }
```

### E51 — فاتورة الشراء

```http
GET {{baseUrl}}/api/PurchaseInvoices/{{pinv1}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "Paid" }
```

### E52 — وارد وصادر في عملية واحدة

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Both",
  "companyId": "{{bothId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{empBoth}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 1000 }
      ]
    },
    {
      "direction": "Outgoing",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "PurchaseInvoice", "documentId": "{{pinv2}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "BankTransfer", "amount": 800 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "direction": "Both", "paymentOperationGroups": [ { "direction": "Incoming", "cashAmount": 1000, "reconciliationId": "…" }, { "direction": "Outgoing", "cashAmount": 800, "reconciliationId": "…" } ] }
```

## التدفق ز — العملات

### E60 — عملتان في عملية واحدة

**مسموح للموظف فقط** (الزبون يُرفض، C85).

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{USD}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{empUSD}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "BankTransfer", "glAccountId": "{{accUSD}}", "amount": 200 }
      ]
    },
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp10}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 500 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "currencyId": "{{USD}}", "exchangeRate": "…", "systemExchangeRate": 1, "systemAmount": 200, "localAmount": "…" }, { "currencyId": "{{LCY}}", "exchangeRate": 1, "localAmount": 500 } ] }
```

### E61 — مجموعة فارغة تُحذف

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp11}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 1000 }
      ]
    },
    {
      "direction": "Incoming",
      "currencyId": "{{USD}}",
      "paymentOperationLines": [],
      "paymentOperationMethods": []
    }
  ]
}
```
**المتوقع: 200**

```json
{ "paymentOperationGroups": [ { "currencyId": "{{LCY}}", "cashAmount": 1000 } ] }
```

## التدفق ح — المرفقات

ارفع ملفاً أولاً عبر نهاية الرفع في Storage مع `RelatedObjectId = 00000000-0000-0000-0000-000000000000` و`IsPrivate = true`، وضع `id` الملف في `{{asset1}}`. (يحتاج قسم `StorageSystem` في appsettings.)

### E65 — حفظ مع مرفق (`emp12` = 600)

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "assetIds": ["{{asset1}}"],
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp12}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 600 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted" }
```
**احفظ** `id` باسم `{{eo12}}`

ثم `GET /api/PaymentOperations/{{eo12}}`: يظهر الملف في `assets`.

## التدفق ط — العكس

### E70 — عكس عملية E11

بلا جسم.

```http
POST {{baseUrl}}/api/PaymentOperations/{{eo01}}/reverse?reason=Wrong%20amount
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200** والجسم `true`

### E71 — بعد العكس

```http
GET {{baseUrl}}/api/PaymentOperations/{{eo01}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "status": "Reversed", "reversalDate": "…", "reversalReason": "Wrong amount" }
```

### E72 — الفاتورة تعود غير مدفوعة

```http
GET {{baseUrl}}/api/Invoices/{{emp01}}
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "paymentStatus": "NotPaid" }
```

### E73 — وتعود إلى القائمة

```http
GET {{baseUrl}}/api/PaymentOperations/open-documents?companyId={{customerId}}&direction=Incoming&PageNumber=1&PageSize=100
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "data": [ { "documentId": "{{emp01}}", "remainingAmount": 1000, "status": "Open", "isSelectable": true } ] }
```

### E74 — عكس مرة ثانية

```http
POST {{baseUrl}}/api/PaymentOperations/{{eo01}}/reverse
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Only a posted payment operation can be reversed." }
```

### E75 — دفعها من جديد

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp01}}" }
      ],
      "paymentOperationMethods": [
        { "financialPaymentMethod": "Cash", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Posted", "paymentOperationGroups": [ { "cashAmount": 1000 } ] }
```
**احفظ** `id` باسم `{{eo02}}`

### E76 — الزبون يحاول العكس

```http
POST {{baseUrl}}/api/PaymentOperations/{{eo02}}/reverse
Authorization: Bearer {{customerToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "A customer cannot reverse a payment." }
```

## التدفق ي — الموظف مع دفعات الـ Online

### E80 — الموظف يطلب بوابات Online

```http
GET {{baseUrl}}/api/PaymentOperations/payment-gateways
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Online payment is available to customers only." }
```

### E81 — الموظف يدفع ببوابة Online

المنع مُبقى حالياً بقرارك.

```http
POST {{baseUrl}}/api/PaymentOperations/preview
Authorization: Bearer {{employeeToken}}
```
```json
{
  "direction": "Incoming",
  "companyId": "{{customerId}}",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp11}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Online payment is available to customers only." }
```

### E82 — `confirm` على عملية موظف

ترجع كما هي، ولا يتغير شيء.

```http
POST {{baseUrl}}/api/PaymentOperations/{{eo02}}/confirm
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "id": "{{eo02}}", "status": "Posted" }
```

### E83 — `cancel` على عملية موظف

```http
POST {{baseUrl}}/api/PaymentOperations/{{eo02}}/cancel
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Only an online payment that is not completed can be cancelled." }
```

### E84 — الزبون ينشئ دفع Online على `emp11`

```http
POST {{baseUrl}}/api/PaymentOperations
Authorization: Bearer {{customerToken}}
```
```json
{
  "direction": "Incoming",
  "returnUrl": "/customer/payments/return",
  "cancelUrl": "/customer/payments/cancel",
  "paymentOperationGroups": [
    {
      "direction": "Incoming",
      "currencyId": "{{LCY}}",
      "paymentOperationLines": [
        { "documentType": "SalesInvoice", "documentId": "{{emp11}}" }
      ],
      "paymentOperationMethods": [
        { "paymentGatewayId": "{{onlineGw}}", "amount": 1000 }
      ]
    }
  ]
}
```
**المتوقع: 200**

```json
{ "status": "Pending" }
```
**احفظ** `id` باسم `{{po20}}`

### E85 — الموظف يعكس دفعاً لم يكتمل

```http
POST {{baseUrl}}/api/PaymentOperations/{{po20}}/reverse
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "Only a posted payment operation can be reversed." }
```

**الزبون يدفع الرابط ويغلق الصفحة،** ثم:

### E86 — الموظف يؤكد نيابة عن الزبون

```http
POST {{baseUrl}}/api/PaymentOperations/{{po20}}/confirm
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 200**

```json
{ "id": "{{po20}}", "status": "Posted" }
```

### E87 — الموظف يعكس دفع Online مُحصَّلاً

المال عند المزوّد، فالعكس المحاسبي وحده خطأ.

```http
POST {{baseUrl}}/api/PaymentOperations/{{po20}}/reverse
Authorization: Bearer {{employeeToken}}
```
**المتوقع: 400**

```json
{ "status": 400, "message": "This payment was collected online and cannot be reversed." }
```

## التدفق ك — رسائل الرفض للموظف

`GET {{baseUrl}}/api/PaymentOperations/open-documents` + الموجود في العمود الثالث:

| # | الحالة | الجسم | الرسالة |
|---|---|---|---|
| R01 | بلا شركة | `?direction=Incoming` | `Choose the business partner.` |
| R02 | بلا اتجاه | `?companyId={{customerId}}` | `Choose the payment direction.` |

كلها `POST {{baseUrl}}/api/PaymentOperations/preview` بتوكن الموظف. النتيجة `400`. **نفّذها بعد التدفقات السابقة** لأنها تستعمل نفس الفواتير (`emp02` متبقٍّ منها 600، و`emp05` متبقٍّ منها 300).

| # | الحالة | الجسم | الرسالة |
|---|---|---|---|
| R03 | بلا اتجاه | `{ "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `Choose the payment direction.` |
| R04 | بلا شركة | `{ "direction": "Incoming", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `Choose the business partner.` |
| R05 | وارد من مورد | `{ "direction": "Incoming", "companyId": "{{vendorId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `The business partner is not a customer.` |
| R06 | صادر إلى زبون | `{ "direction": "Outgoing", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Outgoing", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `The business partner is not a vendor.` |
| R07 | اتجاهان لزبون فقط | `{ "direction": "Both", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `A payment in both directions needs a business partner that is both a customer and a vendor.` |
| R08 | اتجاهان بمجموعة واحدة | `{ "direction": "Both", "companyId": "{{bothId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `Add at least one outgoing invoice or payment amount to this operation.` |
| R09 | بلا مجموعات | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [] }` | `Select at least one document or add a payment method.` |
| R10 | مجموعة بلا عملة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `Choose the currency of each payment group.` |
| R11 | مجموعة بلا اتجاه | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `Choose the direction of each payment group.` |
| R12 | اتجاه المجموعة مختلف | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Outgoing", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `Every payment group must have the direction of the payment.` |
| R13 | مجموعتان لنفس العملة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }, { "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 20 }] }] }` | `A payment can have only one group for each direction and currency.` |
| R14 | المستند مرتين | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp02}}" }, { "documentType": "SalesInvoice", "documentId": "{{emp02}}" }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `A document can appear only once in a payment.` |
| R15 | فاتورة بعملة أخرى | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{USD}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp02}}" }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `emp02 belongs to another payment group (direction or currency).` |
| R16 | فاتورة زبون آخر | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{invOther}}" }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `A selected document is not posted to accounting or does not belong to this business partner.` |
| R17 | `requestedAmount` سالب | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp02}}", "requestedAmount": -5 }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `The amount for each document cannot be negative.` |
| R18 | `requestedAmount` أكبر من المتبقي | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp02}}", "requestedAmount": 5000 }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `The amount for emp02 (5000) exceeds its remaining amount (600).` |
| R19 | فاتورة مدفوعة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp09}}" }], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `emp09: The invoice is already paid.` |
| R20 | رصيد دائن بلا فاتورة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "IncomingPayment", "documentId": "{{ip2}}" }], "paymentOperationMethods": [] }] }` | `Credit notes, unapplied payments, journal credits and down payments need an invoice in the same group.` |
| R21 | فاتورة بلا مال ولا رصيد | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp02}}" }], "paymentOperationMethods": [] }] }` | `Enter a payment amount or select a credit to apply.` |
| R22 | رصيد أكبر من الفاتورة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [{ "documentType": "SalesInvoice", "documentId": "{{emp02}}", "requestedAmount": 100 }, { "documentType": "IncomingPayment", "documentId": "{{ip2}}", "requestedAmount": 250 }], "paymentOperationMethods": [] }] }` | `The amount for … (250) is more than the selected invoices can take.` |
| R23 | مبلغ صفر | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 0 }] }] }` | `The amount for each payment method must be greater than zero.` |
| R24 | بلا نوع طريقة الدفع | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "amount": 10 }] }] }` | `Choose the payment method (Cash, Bank transfer or Credit card).` |
| R25 | شيك | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Check", "amount": 10 }] }] }` | `Checks are not supported.` |
| R26 | مصاريف بنكية على نقد | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10, "bankCharges": 1 }] }] }` | `Bank charges apply to bank transfers only.` |
| R27 | مصاريف سالبة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "BankTransfer", "amount": 10, "bankCharges": -1 }] }] }` | `Bank charges cannot be negative.` |
| R28 | متحمّل المصاريف خطأ | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "BankTransfer", "amount": 10, "chargeBearer": 9 }] }] }` | `Choose who pays the bank charges.` |
| R29 | بوابة غير موجودة | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "paymentGatewayId": "00000000-0000-0000-0000-000000000001", "amount": 10 }] }] }` | `The selected payment gateway was not found or is not active.` |
| R30 | بوابة Invoice | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "paymentGatewayId": "{{invoiceGw}}", "amount": 10 }] }] }` | `'Invoice' cannot be used to pay invoices.` |
| R31 | حساب بعملة أخرى | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "glAccountId": "{{accUSD}}", "amount": 10 }] }] }` | `The selected account cannot be used for this payment method and currency.` |
| R32 | سعر صرف يدوي | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{USD}}", "exchangeRate": 3.9, "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `A custom exchange rate is not supported yet. The accounting rate on … is ….` |
| R33 | عملة بلا سعر | `{ "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{EUR}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `No exchange rate is defined on or before … for a currency of this payment.` |
| R34 | ملاحظة أطول من 100 | `{ "notes": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `The notes must not exceed 100 characters.` |
| R35 | مرجع أطول من 100 | `{ "referenceNumber": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", "direction": "Incoming", "companyId": "{{customerId}}", "paymentOperationGroups": [{ "direction": "Incoming", "currencyId": "{{LCY}}", "paymentOperationLines": [], "paymentOperationMethods": [{ "financialPaymentMethod": "Cash", "amount": 10 }] }] }` | `The reference number must not exceed 100 characters.` |

---

## 4. النتيجة النهائية بعد كل الخطوات

| التدفق | العملية | الحالة النهائية | الفاتورة | دفعات Finance |
|---|---|---|---|---|
| أ | `po01` | Posted | `inv01` Paid | 1 |
| ب | `po02` و`po03` | Posted وPosted | `inv02` Paid | 2 |
| ج | `po04` و`po05` | Posted وPosted | `inv03` Paid، والباقي PartiallyPaid | 2 |
| د | `po06` / `po07` | Cancelled / Pending | `inv07` غير مدفوعة | 0 |
| هـ | `po08` | Posted (رغم الإلغاء) | `inv08` Paid | 1 |
| و | `po09` | Posted (بعد Cancelled) | `inv13` Paid | 1 |
| ز | `po10` / `po11` | Expired / Pending | `inv09` غير مدفوعة | 0 |
| ز | `po16` | Posted | `inv15` Paid | 1 |
| ح | `po12` | Posted، و400 على الحساب | `inv10` Paid | 1 (+1 نقد الموظف) |
| ط | `po13` | Posted (بعد PostingFailed) | `inv11` Paid | 1 |
| ي | الأولى / `po14` | Failed / Pending | `inv12` غير مدفوعة | 0 |
| ك | `po15` | Posted | `invUSD` Paid | 1 |

**القاعدة:** دفعة Finance واحدة لكل دفع Online وصل إلى `Posted`، مهما تكرر `confirm`.

### فحص من قاعدة البيانات (قراءة فقط)

ضع معرّف العملية مكان `<id>`:

```sql
SELECT DocNum, Amount, Currency, RequestStatus, CustomerEmail FROM PaymentRequests WHERE DocumentId = '<id>';
SELECT DocumentNo, Amount, Currency, State FROM PaymentTransactions WHERE DocumentId = '<id>';
SELECT SeriesNumber, Status, CreateDate, UpdateDate FROM PaymentOperations WHERE Id = '<id>';
```

- `PaymentRequests`: سطر واحد. `Amount` = `systemAmount` من المعاينة، و`Currency` = عملة النظام.
- `PaymentTransactions`: لا سطر قبل السداد، وسطر واحد بعد `confirm`.

---

## 5. السعر: نحن نقسم و`Order` يضرب

**مثال:** فاتورة 1000 بالمحلية، والسعر المخزّن للمحلية 32.5733، وعملة النظام USD.

| من | الحساب | المبلغ بـ USD |
|---|---|---|
| نحن | 1000 ÷ 32.5733 | **30.70** |
| Finance (قيد اليومية) | 1000 ÷ 32.5733 | **30.70** |
| `Order` | 1000 × 32.5733 | 32,573.30 |

**هل حسابنا مطابق لـ Finance؟ نعم:**
- نفس الاتجاه: القسمة على سعر المحلية.
- نفس اختيار السعر: أحدث سعر بتاريخ الترحيل أو قبله، والبحث 12 شهراً إلى الخلف.
- المبلغ المحلي: لا فرق في 1.2 مليون عملية حساب مقارنة.
- مبلغ عملة النظام: لا فرق إن كانت الفاتورة بالمحلية أو بعملة النظام. إن كانت بعملة **ثالثة** يظهر فرق 0.01 في نحو 1% من المبالغ، لأن Finance يقرّب المبلغ المحلي أولاً.

**متى نكون مخطئين؟** إن كان السعر مخزناً معكوساً (0.0307 بدل 32.5733). عندها تكون قيود Finance نفسها خطأ أيضاً، والمشكلة في السعر المخزّن لا في كودنا.

**كيف تحسمها بالتجربة:**
1. نفّذ C03 وسجّل `systemAmount`.
2. افتح `paymentUrl` في C05 وانظر المبلغ عند المزوّد.
3. بعد C07 افتح قيد الدفعة في Finance وانظر مبلغ عملة النظام.
4. ادفع `Order` بنفس المبلغ (1000 بالمحلية) وقارن المبلغ عند المزوّد.

الأرقام الثلاثة الأولى يجب أن تتساوى. الرابع سيختلف، وهنا يظهر من المخطئ.

---

## 6. ما لا يغطيه هذا الدليل

| الحالة | السبب |
|---|---|
| `The balance of … changed after it was selected. Refresh and try again.` | تحتاج تغيّر الرصيد في نفس لحظة الحفظ |
| `The accounting balance of … was not found.` | بيانات Finance ناقصة. لا تحدث في العمل العادي |
| Webhook، استرجاع المال من المزوّد، التقسيط، عدة `Order` في دفع واحد | مؤجلة بقرارك |

### أسطر معطّلة في `open-documents`

قد ترى سطراً فيه `isSelectable = false`. السبب مكتوب في `statusReason`، وإرساله في `preview` يرجع `400` بالشكل `{رقم المستند}: {statusReason}`:

| `statusReason` | متى |
|---|---|
| `The invoice is already paid.` | الفاتورة `Paid` |
| `The invoice cannot be paid.` | الفاتورة Draft أو Cancel أو Close |
| `The credit note has nothing left to use.` | الإشعار غير معتمد، أو Draft، أو ملغى، أو مستهلك |
| `The payment is not posted or is cancelled.` | دفعة Draft أو ملغاة |
| `The journal entry is not posted or is reversed.` | القيد غير مرحّل أو معكوس |
| `Only credit balances can be used to pay invoices.` | رصيد مدين من قيد أو دفعة |
| `The invoice balance is on the other side.` | رصيد الفاتورة معكوس |
| `A settlement difference is awaiting approval.` | فرق تسوية ينتظر الموافقة |
| `The document has no currency.` / `The document has nothing open.` | بيانات ناقصة، أو لا متبقٍّ |
| `Purchase invoices are paid by the company.` | مستخدم بوابة ينظر إلى فاتورة شراء (C92) |

## 7. ورقة النتائج

| القسم | التدفق | نجح؟ | رقم العملية | ملاحظة |
|---|---|---|---|---|

| زبون | أ — كامل | | | |
| زبون | ب — جزئي | | | |
| زبون | ج — عدة فواتير | | | |
| زبون | د — تكرار وإلغاء | | | |
| زبون | هـ — إلغاء بعد الدفع | | | |
| زبون | و — دفع بعد الإلغاء | | | |
| زبون | ز — انتهاء المدة | | | |
| زبون | ح — تغيّر الرصيد | | | |
| زبون | ط — فشل الترحيل | | | |
| زبون | ي — فشل الرابط | | | |
| زبون | ك — العملات | | | |
| زبون | ل — أنواع المستخدمين | | | |
| زبون | م — إعدادات ناقصة | | | |
| زبون | ن — رسائل الرفض | | | |
| زبون | س — طلبان معاً | | | |
| زبون | ع — المزوّدون | | | |
| موظف | أ — القوائم | | | |
| موظف | ب — نقد كامل | | | |
| موظف | ج — المبالغ | | | |
| موظف | د — طرق الدفع | | | |
| موظف | هـ — الأرصدة | | | |
| موظف | و — المورد والاتجاهان | | | |
| موظف | ز — العملات | | | |
| موظف | ح — المرفقات | | | |
| موظف | ط — العكس | | | |
| موظف | ي — مع Online | | | |
| موظف | ك — رسائل الرفض | | | |

إن اختلفت نتيجة عن المكتوب: أرسل لي رقم الخطوة والرد كاملاً.
