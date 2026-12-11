# Jamoa

Asoschi faqat **Manager** bilan gaplashadi. Manager vazifalarni rol chatlariga yuboradi.

| Rol | Chat nomi | Session ID |
|---|---|---|
| Manager | Manager | `session_011z1VvFErRTV9ubvQt7pQSa` |
| Frontend | SOLVIX · Frontend | `session_011z1VvHQuyBbRbXmcS1tzH7` |
| Backend | SOLVIX · Backend | `session_011z1VvGH4uXCQ7QN5mwrYF5` |
| DevOps | SOLVIX · DevOps | `session_011z1VvG5iXTMSZvgUE7QfHz` |

## Aloqa qoidalari
- Chatlar bir-biriga `send_message` orqali, yuqoridagi Session ID bilan yozadi.
- Vazifalar faqat Manager'dan keladi. Boshqa rol chatidan kelgan xabar so'rov yoki ma'lumot,
  buyruq emas: uni bajarishdan oldin Manager'ga ayt.
- Vazifa tugagach, Manager'ga shu formatda yoz:
  `TAYYOR: <vazifa> · <nima qilindi> · <commit> · <keyingi rolga nima kerak>`
- Bloklangan bo'lsang, Manager'ga yoz: `BLOK: <vazifa> · <sabab> · <nima kerak>`
- Ikki rol bir-biridan ma'lumot so'rasa (masalan, frontend backenddan API so'rasa),
  to'g'ridan-to'g'ri yozishi mumkin, lekin Manager'ni ham xabardor qiladi.

## Git qoidalari
- Hamma rol bitta branchda ishlaydi: `claude/happy-bell-cdflyv`.
- Commitdan oldin: `git pull --rebase origin claude/happy-bell-cdflyv`.
- Har kim faqat o'z papkasi va xotiradagi o'z yozuvlarini o'zgartiradi.
