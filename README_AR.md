<div dir="rtl">

# Shipwright

[![CI](https://github.com/Alqudimi/shipwright/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/shipwright/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/shipwright/blob/main/LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/shipwright?style=social)](https://github.com/Alqudimi/shipwright/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/shipwright)](https://github.com/Alqudimi/shipwright/issues)

**جاهزية إصدار المستودعات قائمة على الأدلة للناشرين**

Evidence-backed repository release readiness for maintainers

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

Know what is ready before the tag exists: Shipwright inspects the evidence in your repository — tests, changelog, docs, CI — and tells you, with citations, whether a release would be honest.

**Shipwright** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **agent-infra** وهو من نوع **library**.

**التقنيات المستخدمة:** TypeScript · Node.js

## الميزات الرئيسية

- تدقيق جاهزية الإصدار باستشهادات على مستوى الملف
- يفحص سجل التغييرات والاختبارات وحالة CI ونظافة الإصدارات والتوثيق
- تقييم محلي حتمي
- بوابات إصدار قائمة على الأدلة
- خطوط CI وإصدار وأمن مدمجة

## كيف يعمل

Check suite mirrors what a careful maintainer verifies before tagging; results are aggregated into a readiness report with pass/fail evidence per requirement.

## البدء السريع

### المتطلبات

- بايثون 3.10 أو أحدث
- أداة pip (تأتي مع بايثون)

### التثبيت

```bash
npm install
npm run build
```

### الاستخدام

```bash
npm test
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `src/` | Readiness engine |
| `tests/` | Test suite |
| `.github/workflows/` | CI, release, security |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
