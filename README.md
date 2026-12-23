# O‘zbekiston banklari MFO, SWIFT/BIC, STIR JSON | Uzbekistan bank directory

O‘zbekiston banklari va moliya muassasalari nomlari, bosh-ofis MFO (bank kodi), SWIFT/BIC, STIR (INN) va shaharlari uchun mustaqil UTF-8 JSON ma’lumotnoma. Fintech UI, bank tanlash ro‘yxati va ma’lumotlar integratsiyasi prototiplari uchun.

**[Banklar JSON fayli](banks-uz.json)** · [Raw JSON yuklash](https://raw.githubusercontent.com/ja7eg/uz-banks-mfo-json/main/banks-uz.json) · [ZIP](https://github.com/ja7eg/uz-banks-mfo-json/archive/refs/heads/main.zip)

## Dataset qamrovi

Snapshot metadata: 2026-12-24. Fayl ichidagi 35 yozuv tekshirildi:

| Maydon | To‘ldirilgan |
| --- | ---: |
| Bank / muassasa nomi | 35/35 |
| SWIFT/BIC | 35/35 |
| MFO | 33/35 |
| STIR/INN | 33/35 |

Null qiymatlar: APEX BANK va Yangi Bank MFO, Markaziy bank va Yangi Bank STIR. MFO va STIR string shaklida, boshidagi nollar saqlanadi.

## Rasmiy tekshirish manbalari

- [O‘zbekiston Respublikasi Markaziy banki: tijorat banklari bosh ofislari](https://cbu.uz/uz/credit-organizations/banks/head-offices/)
- [Markaziy banki: bank filiallari va bank kodlari](https://cbu.uz/uz/credit-organizations/banks/branches/)
- Tegishli bankning amaldagi rasmiy rekvizitlari.

**Muhim:** Har bir MFO, SWIFT/BIC yoki STIRning amaldagi qiymati alohida verifikatsiya qilinmagan. Bu rasmiy bank reyestri emas, filial kodlari bilan bosh ofis kodi farqlanishi mumkin. Pul o‘tkazish yoki to‘lov topshirig‘i uchun faqat bank tasdiqlagan joriy rekvizitlardan foydalaning.

## Ishlatish / JavaScript

```js
const url = 'https://raw.githubusercontent.com/ja7eg/uz-banks-mfo-json/main/banks-uz.json';
const { banks } = await fetch(url).then(r => r.json());
const names = banks.map(({ name, city }) => ({ name, city }));
```

## FAQ

**O‘zbekiston banklari MFO/SWIFT kodlari JSON bazasi bormi?** Ushbu repo 35 ta ma’lumotnoma yozuvini beradi. Rasmiy rekvizitlar uchun Markaziy bank va bankning o‘z manbasi bilan tekshiring.

**JSON’da null nima degani?** Maydon to‘ldirilmagan yoki tasdiqlanmagan; qiymatni taxmin qilmang.

**Banklar ro‘yxati avtomatik yangilanadimi?** Yo‘q, bu snapshot. O‘zgarishlardan oldin rasmiy manbalarni qayta tekshiring.

[@ja7eg](https://github.com/ja7eg)
