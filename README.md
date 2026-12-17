# Qoʻqon masjidlarida jamoat vaqtlari

[kokand.info](https://kokand.info/namoz/) sayti uchun ochiq maʼlumot. `jamoat.json` kuniga bir marta avtomatik yangilanadi.

Manba — [«Namoz vaqtlari Qoʻqon shahar»](https://t.me/quqonnamozvaqti) Telegram kanalidagi masjid eʼlonlari. Lavhadagi soatlar dastur bilan oʻqiladi, shuning uchun xato boʻlishi mumkin: aniq vaqtni masjidning oʻzidan bilib oling.

## Tuzilishi

```json
{"kanal": "quqonnamozvaqti", "tekshirildi": "2026-12-18", "masjid": [
  {"s": "abbos", "id": "osm:n5992697486", "v": [420, 765, 915, 1020, 1125], "sana": "2026-12-17", "post": 13819}
]}
```

| Maydon | Maʼnosi |
|---|---|
| `tekshirildi` | kanal oxirgi marta oʻqilgan kun |
| `s` | masjidning qisqa nomi |
| `id` | OpenStreetMap obyekti (boʻlmasligi ham mumkin) |
| `v` | Bomdod, Peshin, Asr, Shom, Xufton jamoati: yarim tundan daqiqa, Toshkent vaqti. `420` — 07:00. `null` — aniq emas |
| `sana` | masjid shu vaqtlarni eʼlon qilgan kun |
| `post` | kanaldagi post raqami: `https://t.me/quqonnamozvaqti/<post>` |
