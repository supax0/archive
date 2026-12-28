<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# أرشيف

**قراءة أرشيفات تار وزيب وكتابتها، وقراءة ترويسات آر**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تبنى الأرشيفات وتحلل في الذاكرة: متجه من المداخل يصير بايتات، والبايتات تصير متجها من المداخل. ويبقى التعامل مع الملفات على القرص قرار البرنامج.

## الميزات

- تار بصيغة ustar من بوزيكس، بالملفات والأدلة والروابط الرمزية
- قراءة الأسماء الطويلة التي تكتبها صيغة GNU وصيغة pax
- زيب بمداخل مخزنة أو مضغوطة بديفليت، وأسماء بترميز يوتيف-8
- التحقق من مجاميع الترويسات والأحجام وCRC-32 أثناء القراءة
- حد للإخراج في زيب، فلا يتمدد أرشيف صغير بلا حد

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add archive
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `أرشيف.تار` | `archive.tar` | قراءة تار وكتابته |
| `أرشيف.زيب` | `archive.zip` | قراءة زيب وكتابته |
| `أرشيف.آر` | `archive.ar` | فك ترويسات أعضاء آر، ومنها الأرشيفات الرفيعة |

## ملاحظات

- تبلغ الحزمة عن ملفات زيب المشفرة وZIP64 بأنها غير مدعومة.
- قبل كتابة الملفات المستخرجة، تحقق من أن مسار كل مدخل يبقى داخل دليل الوجهة.

## الاعتماديات

تثبت تلقائيا: [checksum](https://github.com/supax0/checksum)، [compression](https://github.com/supax0/compression)

## الترخيص

[MIT](LICENSE)

</div>
