الفكرة كلها إن الـ **Inbox** مش مجرد مكان بيعرض الإيميلات، هو عبارة عن **Pipeline** أو سير عمل لمعالجة الإيميلات وتحويلها لعمليات داخل نظام الفندق.

خلينا نمشي خطوة خطوة.

---

# الوضع الحالي

تخيل إنك ربطت Gmail بالنظام.

كل ما Booking.com أو Agoda يبعتوا إيميل، بيحصل الآتي:

```
Booking.com
      │
      ▼
 Gmail Inbox
      │
      ▼
 PMS Inbox
```

بعدها النظام يبدأ يحلل الإيميل.

---

# المرحلة الأولى: قراءة الإيميل

مثلاً وصل الإيميل ده:

> New Reservation
>
> Ahmed Ali
>
> 12 Aug - 14 Aug
>
> Double Room
>
> Booking ID: 4871300

الـ AI أو الـ Parser يستخرج البيانات.

```
Guest:
Ahmed Ali

Arrival:
12 Aug

Departure:
14 Aug

Room:
Double

Booking ID:
4871300

Price:
800 SAR
```

يعني يحول الإيميل إلى بيانات منظمة.

---

# المرحلة الثانية: تصنيف الإيميل (Classification)

بعد استخراج البيانات، يسأل نفسه:

```
نوع الإيميل إيه؟
```

مثلاً:

```
New Booking

أو

Cancellation

أو

Modification

أو

Question

أو

Invoice
```

وده مهم لأن كل نوع له تصرف مختلف.

---

# لو الإيميل Cancellation

مثلاً وصل:

> Reservation #4871300 cancelled

النظام يعمل الآتي:

```
هل ده Cancellation؟

YES
```

بعدها:

```
هل Booking ID موجود؟

4871300
```

بعدها يبحث داخل قاعدة البيانات.

```
Bookings Table

4871298

4871299

4871300  ← وجدناه

4871301
```

طالما وجد نفس الـ ID

```
↓

Cancel Booking

↓

Free Room

↓

Done
```

كل ده بدون تدخل الموظف.

---

## ليه ده آمن؟

لأن الـ ID فريد.

يعني مستحيل يكون فيه حجزين بنفس الـ Booking ID.

هو مش بيقول

"يمكن ده أحمد"

أو

"يمكن نفس التاريخ"

لا.

هو بيقول

```
Booking ID = 4871300

إذن ده نفس الحجز.
```

وده سبب إن الـ Auto Cancel سهل وآمن.

---

# طيب Auto Import أصعب ليه؟

لأن الإيميل الجديد لسه مش موجود داخل النظام.

مثلاً وصل:

```
Ahmed Ali

12 Aug

Double Room

800 SAR
```

النظام لازم يقرر:

```
هل أعمل Booking جديد؟
```

هنا المشكلة.

---

## تخيل الإيميل ناقص

مثلاً:

```
Ahmed Ali

12 Aug
```

بس.

مفيش Room

مفيش Price

مفيش Booking ID

لو عمل Booking هيبقى غلط.

---

أو مثلاً

الإيميل مكتوب بطريقة غريبة.

أو Booking.com غيرت شكل الإيميل.

الـ Parser فهم التاريخ غلط.

مثلاً

```
12/08

فهمها

8 ديسمبر

بدل

12 أغسطس
```

لو النظام عمل Import تلقائي...

يبقى دخل حجز بتاريخ غلط.

---

# لذلك استخدموا فكرة Confidence

كل Parser أو AI بعد ما يقرأ الإيميل يقول:

```
أنا واثق قد إيه؟
```

مثلاً

```
Guest ✔

Dates ✔

Room ✔

Booking ID ✔

Price ✔
```

كل حاجة موجودة.

يبقى

```
Confidence = 97%
```

---

مثال آخر

```
Guest ✔

Dates ✔

Room ❌

Price ❌

Booking ID ✔
```

يبقى

```
Confidence = 68%
```

---

مثال ثالث

```
Guest ✔

Dates ❌

Room ❌

Booking ID ❌

Price ❌
```

يبقى

```
Confidence = 30%
```

---

# القرار

لو الـ Threshold = 80

يبقى

```
97%

↓

Auto Import
```

أما

```
68%

↓

لا

حطه في Queue
```

أو

```
30%

↓

Queue
```

يعني الموظف هو اللي يراجعه.

---

# معنى Queue

بدلاً من إنشاء الحجز تلقائيًا، يظهر في شاشة الـ Inbox.

مثلاً

```
Pending Emails

--------------------

Ahmed Ali

Confidence 69%

[Import]

[Ignore]

--------------------

Mohamed

Confidence 42%

[Review]

--------------------
```

الموظف يضغط Import فقط إذا تأكد.

---

# ليه العميل قال OFF by default؟

تخيل عندك 200 فندق.

لو حدث Bug صغير.

هيعمل Booking غلط في كل الفنادق.

عشان كده قال

```
Auto Import

OFF
```

يعني بعد تحديث النظام...

لن يتغير شيء لأي عميل.

كل Hotel Owner هو اللي يروح Settings ويقول

```
Enable Auto Import
```

---

# ولماذا 80؟

هو توازن بين السرعة والأمان.

مثلاً:

Threshold = 50

```
سيعمل Import لمعظم الإيميلات

لكن الأخطاء هتزيد.
```

Threshold = 95

```
الأخطاء شبه صفر

لكن معظم الإيميلات ستنتظر مراجعة يدوية.
```

Threshold = 80

```
معظم الإيميلات الرسمية من Booking.com أو Agoda
ستدخل تلقائيًا،

وأي رسالة غير واضحة ستبقى في الـ Queue.
```

---

# الشكل النهائي سيكون كالتالي

```
Email arrives
       │
       ▼
Read Email
       │
       ▼
Extract Booking Data
       │
       ▼
Classify Email
       │
       ├──────────────┐
       │              │
       ▼              ▼
Cancellation      New Booking
       │              │
       ▼              ▼
Find Booking      Calculate Confidence
by ID                 │
       │              │
       ▼              ▼
Matched?          >= 80 ?
       │              │
   Yes │              │ Yes
       ▼              ▼
Cancel Booking   Create Booking
Automatically    Automatically
       │              │
       ▼              ▼
 Done            Done

No Match / Low Confidence
           │
           ▼
     Leave in Inbox Queue
     Waiting for Human Review
```



 build it, off by default, keep 80%



 بالضبط. العميل هنا **اتخذ القرار النهائي** ووافق على تنفيذ الميزة.

لما قال:

> **build it, off by default, keep 80%**

فهو يقصد:

> **"نفذ ميزة الـ Auto Import بالطريقة اللي اقترحتها."**

ويحدد لك الإعدادات المطلوبة.

---

## 1. build it

يعني:

> **ابدأ برمجة الـ Auto Import.**

بمعنى إن بدل ما المستخدم يضغط زر **Import** بنفسه، النظام يعملها تلقائيًا إذا كانت الشروط متحققة.

---

## 2. off by default

دي مهمة جدًا.

معناها:

بعد ما تعمل Update للنظام...

**كل الفنادق هيكون Auto Import عندها = OFF.**

يعني في قاعدة البيانات مثلًا:

```text
Hotel A
Auto Import = false

Hotel B
Auto Import = false

Hotel C
Auto Import = false
```

يعني الميزة موجودة...

لكن غير مفعلة.

صاحب الفندق هو اللي يروح Settings ويضغط:

```
☐ Auto Import
```

فتتحول إلى

```
☑ Auto Import
```

---

## 3. keep 80%

دي قيمة الـ Threshold.

يعني لو عندك كود شبه ده:

```php
if ($confidence >= 80) {
    autoImport();
}
```

يبقى يعمل Import.

أما لو:

```php
$confidence = 79;
```

فلا.

هيظهر في الـ Queue.

---

# هو عايزك تبني إيه بالضبط؟

تقريبًا الـ Flow هيبقى بالشكل ده:

```
وصل Email
      │
      ▼
Parse Email
      │
      ▼
Classify

هل New Booking؟
      │
      ▼
احسب Confidence
      │
      ▼
هل Auto Import ON ؟

      │
      ├── NO
      │      │
      │      ▼
      │   Queue
      │
      ▼
YES

هل Confidence >=80 ؟

      │
      ├── NO
      │      │
      │      ▼
      │   Queue
      │
      ▼
YES

Create Booking
```

---

# يعني أنت غالبًا هتضيف

### ① Setting جديدة

داخل الفندق

```
Auto Import

ON / OFF
```

---

### ② Threshold

غالبًا في Settings

```
Confidence Threshold

80
```

---

### ③ Worker

اللي بيقرأ الإيميلات.

بعد ما يعمل Parsing هيضيف خطوة:

```text
Auto Import enabled?
```

لو لا

```
Queue
```

لو نعم

```
Confidence >=80?
```

لو لا

```
Queue
```

لو نعم

```
Create Booking
```

---

### ④ منع الـ Duplicate

وده مهم جدًا لأنه ذكره في كلامه.

لو الـ Booking ID موجود بالفعل:

```
Update Booking
```

وليس

```
Create Booking
```

حتى لا ينشئ حجزًا مكررًا.

---

## باختصار

العميل لا يطلب منك مجرد تغيير رقم من 80 أو إضافة زر. هو يطلب **تنفيذ ميزة كاملة** اسمها **Auto Import**، وتشمل:

* إضافة إعداد **Auto Import** لكل فندق (ويكون **OFF** افتراضيًا).
* استخدام **Confidence Threshold = 80%** لاتخاذ قرار الاستيراد التلقائي.
* إذا كانت نسبة الثقة أقل من 80%، يبقى الإيميل في الـ Queue للمراجعة اليدوية.
* إذا كان الحجز موجودًا بالفعل، يتم **تحديثه** بدل إنشاء حجز جديد لمنع التكرار.

هذه هي الميزة التي وافق عليها وطلب منك البدء في تنفيذها.


باختصار، **الفرق الجوهري** هو أن **الإلغاء (Cancellation)** يعتمد على **مطابقة مؤكدة لرقم حجز موجود بالفعل**، لذلك يمكن تنفيذه تلقائيًا بأمان. أما **الاستيراد (Import)** فهو **إنشاء حجز جديد**، وهو قرار أخطر لأنه قد يُنشئ بيانات خاطئة إذا فُهم الإيميل بشكل غير صحيح، لذلك يستخدم النظام **Confidence Threshold (80%)** للسماح بالأتمتة فقط عندما تكون نسبة الثقة عالية، ويُبقي الحالات غير الواضحة للمراجعة البشرية.
