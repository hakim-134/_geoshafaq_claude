# Mavzes of Tashkent and Qibray: what people call each place (2026-12-02/03)

What a mavze is in GeoShafaq, and why: [decision 0031](../decisions/0031-mavze-a-bridge.md) and
the owner's words, [P1111-owner-words §13](../plans/P1111-owner-words.md#13-between-tuman-and-mahalla-the-mavze-2026-12-02).
In short: **any name people use between tuman and mahalla**, so that a player who knows
"Chilonzor-9" or "Salar" learns the mahallas inside it.

## The list

`api-geo-shafaq/data/mavzes/mavzes.tsv`, in git (names only; the borders stay out). One row per
mahalla that has a mavze: district, mahalla, mavze (uz, ru), kind, the evidence. Loaded by
`shafaq-tools mavzes` (and `make setup`). **The owner corrects it by hand**: change a row, run
`shafaq-tools mavzes`, restart the API.

On 2026-12-03: **233 mavzes covering 397 of the 645 mahallas.** The other 248 are mostly mahallas
whose own name *is* the place (the old city: Chorsu, Ko‘kcha, Beshyog‘och's guzars), or newer
mahallas with no name beyond the tuman. A name in two districts is two mavzes (Chorsu in Olmazor
and in Shayxontohur; the villages Jaloyir in Qibray and in Sergeli).

| District | Mavzes | For example |
|---|---|---|
| Mirzo Ulug‘bek | 29 | Qorasuv-1…6, Feruza-1…3, TTZ-1/2/4, Buz-1/2, Xumoyun, Ahmad Yugnakiy, Darxon, Akademgorodok |
| Yunusobod | 27 | Yunusobod-1…19, Hasanboy, Bodomzor, Otchopar, Minor (C-6), Kiyot (C-5), Qashg‘ar (C-4) |
| Olmazor | 23 | Qoraqamish-1/1…2/5, Beshqo‘rg‘on-1/3/4, Beruniy-1/3, Talabalar shaharchasi, Sebzor (C-17/18) |
| Chilonzor | 22 | Chilonzor-1…20A, Chilonzor-C, Qizil Sharq, Qozirobod, Do‘mbirobod |
| Yashnobod | 21 | Aviasozlar-1…4, Tuzel-1…3, Kadisheva, Yangiobod, Toshselmash, Ohangrabo, Pulemas |
| Qibray | 20 | Salar (9 mahallas), Qibray (6), Kattasuv, Arg‘in, TashGRES, Gagarin, Qirg‘izovul |
| Sergeli | 20 | Sergeli-2…8A, Qo‘yliq-5/6/7, Xonobod, Qumariq, Aviagorodok |
| Uchtepa | 16 | Chilonzor-11…31, Chilonzor-G9A, Cho‘ponota, O‘rikzor |
| Shayxontohur | 16 | Beltepa, Jarariq, Ibn Sino-1/2, Oqtepa, Ko‘kcha, Labzak (C-13), Xadra (C-14), Tashkent City |
| Yangihayot | 14 | Sputnik, Sergeli-1/3A/5A/7A/9, Do‘stlik-1/2, Choshtepa |
| Mirobod | 11 | Qo‘yliq-1…4, Tezikovka, Gospital, C-7, Vokzal |
| Bektemir | 9 | Suvsoz, Bo‘zauchi, Qipchoq |
| Yakkasaroy | 5 | Boshliq, Qushbegi, Sotsgorodok, Tekstil, Sapyornaya |

## How it was made

House addresses in OpenStreetMap ("Chilonzor 9 kvartal" on 86 houses) laid over the mahallas;
then five research agents, district by district, with the mahalla committees' addresses
(goldenpages.uz), the city's official place-name dictionary (`tmp/P1111/mahallas/official/joy.txt`,
the best source), OpenStreetMap's villages and areas, and real-estate listings (olx.uz) for what
people write. Weak rows (knowledge only) were dropped. Tools, packs and the agents' notes with
every source: `~/131/github.com/hakim-134/tmp/P1111/mavzes/` (not in git).

## For the owner's eye

The calls a local knows better than any source:

1. **Qibray.** Salar = the council's nine (though Farovon's houses say "TashGRES", and Navruz,
   Bunyodkor and Ma’rifat show "Yalang‘och"); Qibray town's six mahallas are inferred, not from a
   list; Boyjigit could be Salar; Nurafshon could be Arg‘in or Do‘rmon; Madaniyat / Mustaqillik /
   Qodiriya / Qodirlik in the north-west cross each other.
2. **The centre's numbered kvartals**: written as addresses write them, "Labzak (C-13)",
   "Minor (C-6)". People also say "Ц-13" or just "Labzak". Which?
3. **The old city**: Ko‘kcha, Sebzor, Beshyog‘och, Shayxontohur were once four big dahas; used only
   where the name is still said today (Ko‘kcha = 2 mahallas). Should the big ones be mavzes?
4. **Metro names** not used as mavzes: Beruniy, Tinchlik, Kosmonavtlar, Xalqlar do‘stligi. Add
   any people say as a place.
5. **Weaker calls**: Tashkent City (O‘qchi, Olmazor), Xo‘jayev dahasi, Sotsgorodok, Sapyornaya,
   Hofiz Ko‘hakiy → Chorsu (or "Eski Juva"?), Kadisheva's edges (Xosiyatli, Birlashgan), Bolgarka,
   Vokzal, Parkent, Obod Makon (officially "So‘lim").
6. **Spelling**: Gospital or Gospitalniy; Toshselmash or Tashselmash; Aviagorodok for Uchuvchilar.
