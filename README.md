# Agent skills by Sarvarbek Yusupov

[English](#choose-a-skill) · [O‘zbekcha](#qaysi-skillni-tanlash-kerak)

## Choose a skill

Each skill lives in its own repository. Follow the link in the first column for setup, examples and source files.

| Skill | When to use it | Supported tools |
| --- | --- | --- |
| [Engineering Mentor](https://github.com/sarvarbekyusupov/engineering-mentor) | Work through a ticket yourself with hints, turn acceptance criteria into a plan, or revisit mistakes with a quiz. | Codex, Claude Code, Antigravity |
| [Pre-flight](https://github.com/sarvarbekyusupov/pre-flight) | Check a diff before pushing and see which findings came from local checks and which need human review. | Codex, Claude Code, Gemini CLI |
| [Feynman](https://github.com/sarvarbekyusupov/feynman) | Explain a concept from memory, find the gap in your reasoning and try a new case. | Codex |
| [Paul Graham Writer](https://github.com/sarvarbekyusupov/paul-graham-writer) | Turn rough notes into an essay or Telegram post, or revise one passage while keeping your voice. | Codex |

### Try one in Codex

After installing a skill, start a new session. Paste one line at a time.

```text
$engineering-mentor mentor Two requests can reserve the same seat. Give me one hint at a time.
$pre-flight Review only my staged changes. Report findings with file locations. Do not edit.
$feynman I think a database transaction prevents every race condition. Test my reasoning.
$paul-graham-writer Turn this observation into a short essay. A button can look disabled while the server still accepts a second booking.
```

## Qaysi skillni tanlash kerak?

Har bir skill alohida o‘rnatiladi. Yuqoridagi jadvaldan kerakli nomni bosib, o‘rnatish yo‘riqnomasini oching. Codex’da yangi suhbat boshlang va quyidagi misollardan birini sinab ko‘ring.

| Maqsad | Codex uchun misol |
| --- | --- |
| Kodni mustaqil yozish | `$engineering-mentor mentor Bir o‘rindiqni ikki odam band qila olyapti. Avval qayerni tekshirishimga ishora ber.` |
| Pushdan oldin kodni tekshirish | `$pre-flight Faqat staged o‘zgarishlarni tekshir. Xato topilsa, fayl va satrni ko‘rsat. Kodni o‘zgartirma.` |
| Mavzuni qanchalik tushunganingizni bilish | `$feynman Tranzaksiya har qanday race condition’ni oldini oladi deb o‘ylayman. Fikrimni savol bilan tekshir.` |
| Qisqa post yozish | `$paul-graham-writer Tugma o‘chirilgan ko‘rinsa ham server ikkinchi so‘rovni qabul qilishi mumkin. Shu fikrdan o‘zbekcha Telegram posti yoz.` |
