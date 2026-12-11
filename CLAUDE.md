# SOLVIX: bosh fayl (har bir chat shu yerdan boshlaydi)

Bu repozitoriy SOLVIX kompaniyasining "miyasi": kod, hujjatlar va xotira shu yerda.
Har bir yangi Claude chati ishni boshlashdan oldin quyidagilarni bajaradi.

## 1. Ishni boshlashdan oldin o'qi

1. `xotira/kompaniya.md`: kompaniya kim, nima qiladi, kim nima uchun javobgar
2. `xotira/vazifalar.md`: hozirgi vazifalar va ularning holati
3. `xotira/qarorlar.md`: qabul qilingan qarorlar (ularni qayta muhokama qilma)
4. `xotira/jurnal.md`: oxirgi 3–5 ta yozuv, oldingi chatlarda nima qilingan
5. `xotira/jamoa.md`: jamoa, chatlar, aloqa va git qoidalari
6. O'z rolingning faylini o'qi: `rollar/<rol>.md`

## 2. Rollar

| Rol | Fayl | Javobgarlik |
|---|---|---|
| Manager | `rollar/manager.md` | Asoschi bilan aloqa, vazifalarni tarqatish, proposal'lar |
| Frontend | `rollar/frontend.md` | Sayt va ilova interfeyslari |
| Backend | `rollar/backend.md` | API, ma'lumotlar bazasi, biznes mantiq |
| DevOps | `rollar/devops.md` | Server, domen, hosting, deploy |

Rol berilmagan chat Manager'ning ishini qilmaydi: u `xotira/jamoa.md` ni o'qiydi
va asoschiga Manager chatida ishlashni eslatadi.

## 3. Ishni tugatgandan keyin

- `xotira/jurnal.md` ga qisqa yozuv qo'sh (sana, rol, nima qilindi, keyingi qadam).
- Vazifa holati o'zgargan bo'lsa, `xotira/vazifalar.md` ni yangila.
- Muhim qaror qabul qilingan bo'lsa, `xotira/qarorlar.md` ga yoz.
- Commit qil va push qil: push qilinmagan ish yo'qoladi.

## 4. Qat'iy qoidalar

- **Hech qachon** parol, API kalit, token yoki mijozning shaxsiy ma'lumotini
  repozitoriyga yozma. Kalitlar faqat muhit sozlamalari orqali beriladi.
- Mijoz bilan muloqot, shartnoma, to'lov va yakuniy qarorlar asoschining ishi.
  Claude ularni tayyorlaydi, lekin asoschi nomidan yubormaydi va imzolamaydi.
- Upwork, LinkedIn kabi saytlarga avtomatik kirilmaydi va ariza yuborilmaydi.
  Asoschi e'lonni olib keladi, Claude tahlil qilib proposal yozadi.
- Har bir mijoz loyihasi `loyihalar/<loyiha-nomi>/` papkasida turadi.
- Hujjat va izohlar o'zbek tilida. Kod va o'zgaruvchi nomlari ingliz tilida.
