# ROLLBACK — الحالة المعتمدة ٢٤ ديسمبر ٢٠٢٦

## الحالة المعتمدة (tag)

- tag: `rollback-approved-2026-12-24`
- commit: `4b138abb581bbb5f8cb5409aec3b4f23194df006` (annotated tag object: `bc448858d20ff37f761af564a5400f2c5e535cb5`)
- repo: `seragsayed/captain-serag-preview` — https://seragsayed.github.io/captain-serag-preview/

المعتمد هنا: صفحة المعاينة بكل الخمس تعديلات، مع صورة المدرب (قصّة v3) وترتيب الموبايل الحالي.

## اللايف وقت الاعتماد (لم يُلمس)

- repo: `seragsayed/captain-serag`
- `main` SHA: `db6c91dfce6521fb912e664f437a4cbb02ba99b5` (آخر كوميت ٢٠٢٦-١٢-٢٣)
- الصورة اللايف: `assets/img/hero-side.webp` — و`hero-coach-c.webp` غير موجود (404)
- العنوان اللايف: «كابتن سراج | تعليم وتدريب سباحة»

## ١) إرجاع اللايف لحالته الأصلية (لو اتنشر أي حاجة بالغلط)

```bash
git clone git@github.com:seragsayed/captain-serag.git
cd captain-serag
git fetch origin
git reset --hard db6c91dfce6521fb912e664f437a4cbb02ba99b5
git push --force-with-lease origin db6c91dfce6521fb912e664f437a4cbb02ba99b5:main
```

GitHub Pages يبني تاني في خلال ~دقيقة. التحقق بعدها:

```bash
curl -s https://seragsayed.github.io/captain-serag/ | grep -o 'hero-side.webp' | head -1   # لازم يظهر
curl -s -o /dev/null -w '%{http_code}\n' https://seragsayed.github.io/captain-serag/assets/img/hero-coach-c.webp   # لازم 404
```

## ٢) إرجاع المعاينة للحالة المعتمدة

```bash
git clone git@github.com:seragsayed/captain-serag-preview.git
cd captain-serag-preview
git fetch --tags origin
git reset --hard rollback-approved-2026-12-24
git push --force-with-lease origin rollback-approved-2026-12-24:main
```

## ٣) التحقق من الحالة المعتمدة للمعاينة

```bash
curl -s https://seragsayed.github.io/captain-serag-preview/ | grep -o 'style.css?v=[a-z0-9]*'   # style.css?v=20261224bb
curl -s -o /dev/null -w '%{http_code}\n' https://seragsayed.github.io/captain-serag-preview/assets/img/hero-coach-c.webp   # 200
```

ملاحظة: هذا الملف نفسه اتعمل بعد الـ tag، فلو رجّعت المعاينة للـ tag مش هتلاقيه — ده متوقع.
