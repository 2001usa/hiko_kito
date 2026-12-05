---
status: meta
work: umumiy
updated: 2026-11-26
---

# Konvensiyalar

Bu repo — Obsidian ombori. Qoidalar qisqa va majburiy.

## Fayl nomi
- kichik lotin harflari, pastki chiziq, kengaytma `.md`
- bo'shliq, qavs, kirill, emoji yo'q
- personaj fayli — ism bilan: `agnes.md`
- sana prefiksi yo'q (u commit tarixida bor)
- istisno: README.md (GitHub ko'rinishi)

## Frontmatter (har faylda majburiy)

    ---
    status: canon
    work: soya_hukmdori
    updated: 2026-10-29
    ---

`status` qiymatlari:
- `canon` — foydalanuvchi tasdiqlagan, o'zgarmas
- `branch` — ochiq variant, hali tanlanmagan
- `rejected` — rad etilgan, qaytarilmaydi
- `proposal` — tasdiq kutayotgan taklif
- `tahlil` — asar ustidagi tahliliy hujjat
- `common` — bir necha asarga tegishli umumiy katalog
- `archive` — xom dump, faqat manba
- `meta` — hujjatning o'zi haqida (konvensiya, indeks)

## Chegara qoidasi
1. Yangi g'oya **avval** `branch.md` ga tushadi. Hech qachon to'g'ridan-to'g'ri `kanon.md` ga yozilmaydi.
2. Foydalanuvchi "ha" desa — `branch.md` dan `kanon.md` ga ko'chiriladi, commit xabarida qayd etiladi.
3. Foydalanuvchi "yo'q" desa — `rejected.md` ga, sababi bilan.
4. `kanon.md` dagi qoidani AI o'zgartira olmaydi, faqat taklif qiladi.

## Asar chegarasi
Bir asar kanoniga boshqa asar mexanikasi faqat "Qarzga olingan bloklar" bo'limi orqali va havola bilan kiradi. Nusxa ko'chirilmaydi.
Bir xil qahramonli asarlar (aka-uka) bir-biriga havola qiladi va o'zaklari takrorlanmaydi. O'zak bir asarda band bo'lsa, ikkinchisiga boshqa mexanizm yoziladi.

## Papka
- papka — **asar** bo'yicha
- status papkada emas, frontmatter'da
- `_common/` — bir necha asarga tegishli
- `_arxiv/` — xom matn, eksport, eski nusxalar (o'qish uchun emas)
- `_goyalar/` — kirish qutisi, hech qachon to'g'ridan-to'g'ri asar papkasiga yozilmaydi

## G'oya aylanishi
1. G'oya `_goyalar/` ga tushadi, `mos:` ga asar nomi yoziladi.
2. Yetilganda o'sha asarning `branch.md` siga havola qo'yiladi.
3. Asar tanlasa — `branch.md`, keyin `kanon`. Tanlamasa — `_arxiv/`.
4. 30 kun tegilmasa — `_arxiv/` ga.
5. Material yetarli bo'lsa — alohida asar bo'lib `Asarlar/` ga ko'chadi.

## Commit xabari
`<asar>: <feat|fix|move|canon>: <qisqa mazmun>`

Misol: `soya_hukmdori: feat: kotiba personaji qo'shildi`
Kanon o'zgarishi alohida: `soya_hukmdori: canon: ovoz berish qoidasi aniqlashtirildi`

## Taqiqlar
- bir mavzuni ikki faylda takrorlash
- `_common/` dan nusxa ko'chirish (havola ishlatiladi)
- xom matnni ildizda saqlash
- `status` siz fayl yaratish
