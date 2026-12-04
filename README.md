# ممهّد: دفتر القائد الكشفي

تطبيق ويب لقادة الفرق الكشفية. فيه العناصر، والحضور، والبرنامج، والتجهيزات، والترفيع حسب العمر، وإحصاء شهري، ومسابقة الطلائع للبحارة والبرية.

النسخة الحالية شغّالة جوّا Claude: https://claude.ai/artifact/6nogtzgU5dw7YmthRLmiBy

## الملفات
- `index.html`: التطبيق كلّه، يعني HTML وCSS وJavaScript بملف واحد، بلا مكتبات خارجية. الخطوط من Google Fonts.
- `img/`: صور الفرق والصفحة الرئيسية.

## شو لازم يتغيّر ليصير موقع عادي

التطبيق بيستعمل شغلتين من منصّة Claude، ما بيشتغلوا برّاها:

1. **`claude.use('db')`**: قاعدة البيانات. شكلها قريب جدًا من **Firebase Firestore**:
   `db.collection(name).where('unitId','==',k).onSnapshot(cb)`، و`col(name).add(obj)`، و`col(name).doc(id).set(obj)`، و`.delete()`، و`db.doc('heads/'+k).set(...)`.
   البيانات بترجع بشكل `snapshot.docs.map(d => ({id: d.id, ...d.data()}))`.
   أسهل حلّ: بدّل `claude.use('db')` بـ `firebase.firestore()`، وكل استدعاء تقريبًا بيمشي متل ما هو.
2. **`claude.use('user')`**: هوية المستخدم. `user.id()` بتعطي رقم المستخدم، و`user.isOwner()` بتقول إذا هو صاحب التطبيق، وهو يللي بيشوف «إدارة الفرق». بدّلها بـ **Firebase Authentication**، وحدّد صاحب التطبيق بقائمة إيميلات أو بـ custom claim.

## المجموعات (collections)

| المجموعة | شو فيها |
|---|---|
| `members` | العناصر: `unitId, name, birth, phone, parentPhone, health, notes, patrol, role, file, badges` |
| `meetings` | الحضور: `unitId, date, title, present[], excused[], pat{memberId: patrol}` |
| `programs` | البرنامج: `unitId, date, time, endTime, title, place, type, plan, done` |
| `equipment` | التجهيزات: `unitId, name, qty, cond, holder, notes` |
| `patrols` | أسماء الطلائع: `unitId, names[4]` (البحارة والبرية بس) |
| `points` | نقاط مسابقة الطلائع: `unitId, patrol, item, qty, pts, date, note` |
| `heads/{unit}` | القائد المسؤول: `name` |
| `locks`, `hl`, `requests` | من نظام قديم، ما عاد في حاجة إلهن |

مفاتيح الفرق: `baraem, ashbal` (أشبال القاسم)، `akbar` (أشبال علي الأكبر)، `bahhara, bariyya, jawwala`.

## ⚠️ الحماية: أهم شي

- **كلمات سر الفرق** محطوطة بالكود بـ `FIXED`، يعني SHA-256 مع salt. هيدي **بتنظّم الدخول بين الفرق بس، ما بتحمي البيانات**. أي حدا بيفتح الكود بيقدر يتجاوزها.
- جوّا Claude ماشي الحال، لأن ما بيفوت إلا يللي صاحب التطبيق شاركه.
- **على موقع عام لازم**:
  - حساب لكل قائد بـ Firebase Authentication.
  - **Firestore Security Rules** ما بتسمح بالقراءة والكتابة إلا لقائد مسجّل، وقائد كل فرقة بيشوف فرقته بس.
- البيانات فيها أرقام تلفونات أهالي وملاحظات صحية لولاد، فلازم تنحمى منيح.

## الاستضافة
بينفع أي استضافة لملفات ثابتة: Firebase Hosting، أو GitHub Pages، أو Netlify. بترفع `index.html` ومجلّد `img/` متل ما هنّي.

## نقل البيانات
البيانات الحالية يللي جوّا Claude بتنطلب من Claude بنفس المحادثة، وبتنصدّر كملف JSON، وبعدين بتنحطّ بـ Firestore.
