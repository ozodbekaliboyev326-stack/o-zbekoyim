# Tadqiqot ma'lumotlarini boshqarish va saqlash rejasi

**Hujjat holati:** DRAFT
**Qo'llanish doirasi:** Stage 2 adult-only exploratory research
**Fieldwork holati:** Boshlanmagan; ishtirokchi ma'lumoti yig'ilmagan
**Tasdiq:** Loyiha egasi va zarur bo'lsa malakali privacy/legal mutaxassisi ko'rigi kutilmoqda

## 1. Maqsad va cheklovlar

Ushbu reja [Stage 2 Primary Research Protocol](STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md) asosidagi iste'molchi va provayder suhbatlarida ma'lumotni minimallashtirish, ajratish, cheklangan kirish, saqlash va o'chirish talablarini belgilash uchun tayyorlangan draftdir.

**Saqlash platformasi, mas'ul shaxs, ruxsat etilgan foydalanuvchilar, saqlash muddatlari, o'chirish va incident xabar berish muddatlari hali tanlanmagan. Bularning barchasi `OWNER DECISION REQUIRED`.** Ular aniqlanib, loyiha egasi tomonidan tasdiqlanmaguncha recruitment, suhbat va ma'lumot yig'ish boshlanmasin.

Bu hujjat huquqiy xulosa emas va O'zbekiston qonunchiligi bo'yicha saqlash, ma'lumot joylashuvi yoki incident xabar berish talablari haqida qaror bermaydi.

## 2. Ma'lumotlar ro'yxati

| Ma'lumot turi | Rejalashtirilgan eng kam tarkib | Qaror va nazorat |
|---|---|---|
| Kodlangan research notes | `C-##` yoki `P-##` kodi, cohort, sana, keng rol/domain, ishtirokchining yaqinda boshdan kechirgan holati, ehtiyoj, muqobil usul, qiyinchilik, umumiy natija va tahlil kodi | Research notes saqlanadigan platforma va javobgar: **OWNER DECISION REQUIRED** |
| Rozilik qaydi (agar yaratilsa) | Qayd yaratilishi va undagi eng kam maydonlar: **OWNER DECISION REQUIRED**; participant code, 18+ tasdig'i, checklist, sana, imzo yoki ism hozircha tasdiqlangan maydonlar emas | Rozilik usuli, qayd tarkibi, saqlash joyi, ruxsatli shaxslar, muddat va o'chirish: **OWNER DECISION REQUIRED**; zarur ko'rik malakali mutaxassis bilan aniqlansin |
| Recruitment/scheduling aloqa ma'lumoti | Iloji bo'lsa umuman yig'ilmaydi; zarur bo'lsa faqat ishtirokchi bilan vaqt kelishish uchun eng kam aloqa usuli | Research notes'dan alohida saqlash, javobgar, platforma, kirish va o'chirish vaqti: **OWNER DECISION REQUIRED** |
| Tahlil va umumlashtirilgan natijalar | Participant code'lariga bog'langan mavzular, qarama-qarshi dalillar va cheklovlar; shaxs/tashkilotni aniqlovchi tafsilotlarsiz | Repo yoki boshqa joyda saqlash/ulashishdan oldin disclosure-risk review va loyiha egasi roziligi; platforma: **OWNER DECISION REQUIRED** |
| Zaxira nusxalari | Faqat tasdiqlangan saqlash vositasi avtomatik yoki qo'lda backup yaratsa | Backup mavjudligi, joyi, shifrlanishi, kirish huquqi va muddati: **OWNER DECISION REQUIRED** |

### Yig'ilmaydigan ma'lumot

- To'liq ism, tug'ilgan sana, shaxsiy identifikatsiya raqami yoki shaxsni tasdiqlovchi hujjat.
- Uy manzili, parol, authentication code, shaxsiy xabar yoki aniq geolokatsiya.
- Mijoz, bemor, o'quvchi, xodim yoki boshqa uchinchi shaxsning ismi, kontakti yoki maxfiy ma'lumoti.
- Tibbiy hujjatlar/tashxis, huquqiy ish hujjatlari, bank/soliq ma'lumotlari yoki boshqa sezgir hujjatlar.
- Audio/video yozuv, avtomatik transkripsiya, ekran tasviri yoki ishtirokchi yuborgan fayllar.
- Tadqiqot maqsadi uchun zarur bo'lmagan gender, aniq yosh, daromad, etnik kelib chiqish yoki boshqa sezgir atributlar.

Ishtirokchi bunday ma'lumotni o'zi aytib yuborsa, suhbatdosh tafsilotlarni yozmasdan mavzuni umumiy savolga qaytarsin. Agar qaydga tasodifan kirsa, ishlov berish/olib tashlash yo'li loyiha egasi tasdiqlagan incident va deletion tartibiga muvofiq bo'lsin.

## 3. Saqlash joyi va minimal texnik talablar

**Platforma yoki storage joyi: `OWNER DECISION REQUIRED`.** OR-07 variantlari [Owner Review Decision Sheet](STAGE_2_OWNER_REVIEW_DECISION_SHEET.md)da tahlil qilinadi; bu ro'yxat platforma yoki provayderni tanlamaydi. Hosting/data location bo'yicha mavjud DEC-008 va retention/deletion bo'yicha DEC-024 holatlari o'zgartirilmaydi. Saqlash joyi va minimal nazoratlar tasdiqlanmaguncha ishtirokchi ma'lumoti to'planmasin. OR-06 kontakt kanali tadqiqot notes storage bilan avtomatik ravishda bir platforma deb olinmasin.

Tasdiqlanishi kerak bo'lgan minimal nazoratlar:

- Shaxsiy akkauntlar va umumiy linklardan ko'ra, ruxsat bilan boshqariladigan, himoyalangan saqlash muhiti.
- Asosiy, qayta ishlash, support va backup ma'lumotlarining location'ini aniqlash; provider, administrator va subprocessor kirishlarini tekshirish.
- Saqlanayotgan va uzatilayotgan ma'lumotni shifrlash hamda kuchli autentifikatsiya imkoniyatlarini sozlamalar bilan tekshirish.
- Hisobga asoslangan kirishda MFA, least-privilege ruxsatlar, alohida foydalanuvchi akkauntlari, ruxsatlarni davriy ko'rib chiqish va rol tugaganda darhol bekor qilish.
- Kirish, eksport va administrator amallari uchun audit log imkoniyatini, kim ko'rib chiqishi va loglar qancha saqlanishini belgilash.
- Fayl nusxalari, eksportlar va lokal qurilmalardagi vaqtinchalik nusxalarni nazorat qilish; platformadan ma'lumotni eksport qilish va asosiy nusxa, versiya, eksport, qurilma hamda backup'lardan o'chirish imkoniyatini oldindan tekshirish.
- Backup ishlatilsa, uning joylashuvi, data-class qamrovi, alohida ruxsatlari va OR-09 bilan mos expiry/deletion muddatini hujjatlashtirish; backup ishlatilmasligi tanlansa, ma'lumot yo'qolishi xavfini loyiha egasi ongli ravishda qabul qilishi kerak.
- Agar backup/restore yo'li mavjud bo'lsa, restore jarayonini ma'lumotga ruxsatsiz kirishni ochmasdan izolyatsiyalangan joyga tiklash va tekshirish bilan hujjatlashtiring. Stage 2 testlari faqat synthetic files/accounts bilan o'tkazilsin; haqiqiy participant data ishlatilmasin.
- Restore'dan oldin deletion/withdrawal register'i (agar owner tasdiqlasa) bilan moslikni tekshirish; backup'dan qayta kelgan o'chirilgan ma'lumotni ruxsat berishdan oldin qayta o'chirish yoki cheklash. Bu register'ning o'zi ham maxfiy data sifatida himoyalansin.
- Backup, restore, export, deletion va privileged admin amallarining audit log'larini tekshirish; favqulodda kirishni sababli, vaqt bilan cheklangan, tasdiqlangan va keyin mustaqil ko'rib chiqilgan qilish.
- Research notes, rozilik qaydlari (agar yaratilsa) va OR-06 kontakt ma'lumotlarini alohida saqlash/ruxsat chegaralari hamda mustaqil retention/deletion qoidalari bilan boshqarish.
- Raw notes, consent records va scheduling contacts'ni Git repository, public issue tracker, ochiq cloud folder, shaxsiy email yoki tasdiqlanmagan uchinchi tomon xizmatiga joylamaslik.

Texnik vosita va sozlamalar tekshirilmaguncha, ushbu hujjat ma'lumot shifrlangan yoki xavfsiz platformada saqlanadi deb da'vo qilmaydi.
Ushbu talablar faqat Stage 2 research data uchun; production backup/recovery siyosati va maqsadlari DEC-025 hamda alohida arxitektura qarorlariga tegishli.

## 4. Mas'uliyat va kirish huquqlari

| Vazifa | Taklif etilayotgan eng kam vakolat | Egasi |
|---|---|---|
| Tadqiqotchi/intervyuer tayinlash va tayyorlash | Tasdiqlangan protokol va rozilik tartibi, 18+ eligibility, betaraf intervyu, privacy/data minimization, ishtirokchi noqulayligi va hodisa eskalatsiyasi bo'yicha tasdiqlangan tayyorgarlikdan o'tgan shaxs | Shaxs, lavozim, vakolat doirasi, tayyorgarlik dalili va tasdiqlovchi: **OWNER DECISION REQUIRED** |
| Research notes yaratish va tahlil qilish | Faqat tasdiqlangan interviewer/researcher; faqat o'ziga kerakli kodlangan notes | Ism va vakolat: **OWNER DECISION REQUIRED** |
| Maxfiylik majburiyati | Tadqiqotchi/intervyuer ishtirokchi bilan bog'lanish yoki ma'lumotga kirishdan oldin tasdiqlangan maxfiylik talablarini qabul qiladi va ularga amal qiladi | Majburiyat doirasi/shakli va bajarilganini tekshiruvchi: **OWNER DECISION REQUIRED** |
| Saqlash joyi va ruxsatlarni boshqarish | Tasdiqlangan data/storage administrator; research mazmuniga kirishi zarur bo'lmasa, mazmunni ko'rmasin | Ism va vakolat: **OWNER DECISION REQUIRED** |
| Recruitment/scheduling ma'lumoti | Alohida saqlangan vaqtinchalik kontaktlarga faqat zarur bo'lgan vakolatli xodim | Ism va vakolat: **OWNER DECISION REQUIRED** |
| Rozilik va withdrawal murojaatlari | Tasdiqlangan mas'ul shaxs qabul qilib, kelishilgan jarayon bo'yicha yo'naltiradi | Mas'ul shaxs va aloqa yo'li: **OWNER DECISION REQUIRED** |
| Privacy/security incident | Tadqiqotchi/intervyuer yig'ish yoki ulashishni zarur bo'lsa to'xtatib, hodisa haqida belgilangan incident lead va loyiha egasiga tasdiqlangan maxfiy kanal orqali zudlik bilan xabar beradi; incident lead javobni muvofiqlashtiradi | Incident lead, loyiha egasi bilan vazifa taqsimoti va aloqa kanali: **OWNER DECISION REQUIRED** |
| Yakuniy hisobotni chiqarish | Disclosure-risk tekshiruvidan keyin vakolatli reviewer va loyiha egasi ko'rib chiqadi | Reviewer va tasdiqlovchi: **OWNER DECISION REQUIRED** |

Bir odam bir nechta vazifani bajarishi mumkin, ammo vazifalar, ism va kirish huquqi fieldworkdan oldin yozma ravishda tasdiqlanishi kerak. Keng jamoaviy yoki barcha-tashkilotga ochiq kirish berilmasin.

### OR-08 bo'yicha ma'lumot toifalariga kirish chegaralari (draft; rollar tasdiqlanmagan)

Quyidagi jadval shartli rollarni ko'rsatadi, aniq odam yoki akkaunt tayinlamaydi. Kodlangan ma'lumot avtomatik ravishda anonim hisoblanmaydi.

| Ma'lumot toifasi | Zarurat bo'lsa ruxsat etilishi mumkin | Standart ravishda kirish berilmasin |
|---|---|---|
| Raw va coded research notes | Tasdiqlangan interviewer/researcher; analyst faqat vazifasi uchun zarur bo'lsa va loyiha egasi tasdiqlasa. Loyiha egasiga odatda disclosure-risk tekshirilgan umumiy mavzular beriladi. | Contact monitor, umumiy loyiha/development jamoasi, aloqasiz xodimlar va platforma administratori. Administrator kontentga faqat zarur istisno holatda, tasdiqlangan, vaqt bilan cheklangan va loglangan tartibda kira oladi. |
| Rozilik qaydlari (agar yaratilsa) | OR-03 bo'yicha tasdiqlangan qayd jarayonini tekshirish uchun tayinlangan custodian va zarur interviewer/researcher yoki owner roli; faqat tasdiqlangan maydonlar. | Analyst, contact monitor, keng jamoa va administrator, agar alohida tasdiqlangan zarurat bo'lmasa. |
| Ishtirokchi aloqa va scheduling ma'lumoti | OR-06 bo'yicha tasdiqlangan contact monitor; interviewer/researcher faqat scheduling yoki tasdiqlangan follow-up uchun zarur doirada. Notes bilan code-linking ro'yxatiga alohida va yanada cheklangan kirish. | Analyst, umumiy loyiha guruhi va aloqa vazifasi bo'lmagan shaxslar. |
| Tahlil va umumlashtirilgan xulosalar | Tasdiqlangan analyst, loyiha egasi va aniq vazifali reviewer; faqat kerakli versiya va disclosure-risk ko'rigidan keyin. | Cheklanmagan tashkilot/jamoa ulashuvi. Kichik guruh yoki code saqlangan xulosa anonim deb e'lon qilinmasin. |
| Backup, eksport va vaqtinchalik nusxalar | Asosiy ma'lumot toifasining ruxsatlari meros bo'lsin; administrator tizimni boshqarsin, lekin kontentni ko'rmasin. Zarur istisno kirish tasdiqlangan, vaqtli va loglangan bo'lsin. | Asl toifaga qaraganda kengroq auditoriya, shared account, tasdiqlanmagan qurilma/xizmat va nazoratsiz eksport. |

### OR-08 access lifecycle va audit nazorati

- Loyiha egasi har bir ma'lumot toifasi, maqsad, rol va kirish doirasini tasdiqlasin; administrator tasdiqlangan ruxsatni named account orqali sozlasin, o'zi uchun ruxsatni tasdiqlamasin.
- Platform administrator akkaunt, MFA, permission, backup va log konfiguratsiyasini boshqaradi. Data custodian ma'lumotlar inventari va access register'ni yuritadi, ruxsatlar tasdiqqa mosligini tekshiradi; custodian roli kontentga avtomatik kirish bermaydi.
- Har bir kirish egasi va maqsadi qayd etilsin; MFA mavjud bo'lsa yoqilsin, shared account ishlatilmasin, least privilege qo'llansin. Maxfiylik majburiyati access berilishidan oldin qabul qilinsin.
- Kirish yangi berilganda, rol o'zgarganda, ish tugaganda, zarurat qolmaganda yoki incidentdan so'ng qayta ko'rib chiqilsin; davriy review oralig'i: **OWNER DECISION REQUIRED**. Vazifa tugashi yoki ruxsat zarurati yo'qolishi bilan access tezda bekor qilinsin.
- Grant/revocation, autentifikatsiya, access, export/delete, administrator va favqulodda (“break-glass”) amallar loglansin. Log reviewer, ko'rib chiqish oralig'i, log retention va loglarga kim kira olishi: **OWNER DECISION REQUIRED**. Audit log ichiga research content yozilmasin.
- Ruxsatlarni ko'rib chiqish va tasdiqlash OR-05/06/07/09, platforma tanlovi va retention qoidalariga bog'liq; ular hal bo'lmaguncha kirish ro'yxati hamda role assignment yakunlanmaydi.

## 5. Research notes va scheduling contact'larni ajratish

- **Official participant contact channel:** [OWNER DECISION REQUIRED — select one official participant channel (project email, project phone/messaging, or controlled interest form); name the monitor and approve access, retention/deletion, and incident escalation.]
- Tanlangan kanal, monitor, provider/account sozlamalari, ruxsatli kirish, saqlash/o'chirish va incident eskalatsiyasi fieldworkdan oldin tekshirilib tasdiqlansin. Hech bir kanal uchun xavfsizlik, data location yoki deletion xususiyati tekshirilmasdan da'vo qilinmasin.
- Har bir suhbat uchun participant code ishlatilsin; ism va aloqa ma'lumoti research notes ichiga yozilmasin.
- Scheduling kontaktlari zarur bo'lmasa yig'ilmasin. Zarur bo'lsa, alohida tasdiqlangan joyda, alohida ruxsat bilan saqlansin.
- Contact ro'yxatiga participant code qo'yish zarurati, uni notes bilan qayta bog'lash imkoniyati va kimda bo'lishi: **OWNER DECISION REQUIRED**.
- Contact ma'lumoti qachon o'chirilishi: **OWNER DECISION REQUIRED**. Muddat belgilanmaguncha uni yig'ish taqiqlanadi.
- Intervyu taklifiga javob berish uchun odamdan chatga shaxsiy/sezgir ma'lumot yuborish so'ralmasin; tasdiqlangan kontakt kanali hali yo'q.

## 6. Saqlash muddati, withdrawal va o'chirish

DEC-024 — data retention/deletion — `PROPOSED` holatida qoladi. Ushbu research uchun hech qanday kun, oy yoki yil miqdoridagi saqlash muddati belgilanmaydi.

Quyidagi diapazonlar OR-09 muhokamasi uchun **faqat misol**; ular tasdiqlangan muddat, yuridik tavsiya yoki amaldagi reja emas. To'liq variantlar va ko'rik savollari [Owner Review Decision Sheet](STAGE_2_OWNER_REVIEW_DECISION_SHEET.md)da keltirilgan. Loyiha egasi har bir toifa uchun muddat va boshlanish triggerini, deletion mas'uliyatini va backup muddatini alohida tasdiqlashi kerak.

Fieldwork boshlanishidan avval loyiha egasi, zarur bo'lsa malakali mutaxassis bilan, har bir ma'lumot turiga alohida quyidagilarni tasdiqlashi kerak:

| Ma'lumot turi | Maqsad va taklif etilgan trigger | Qisqa / o'rta / uzoq misol variantlari | O'chirish va nusxalar bo'yicha talab |
|---|---|---|---|
| Coded research notes | Tahlil va xulosalarni tekshirish; trigger — analysis close yoki final report approval (owner tanlaydi). | 3 oygacha / 6–12 oy / 24+ oy triggerdan keyin. | Ishchi nusxa, versiya, eksport va vaqtinchalik nusxalar o'chirilishi qayd etilsin; backup expiry alohida belgilanadi. |
| Rozilik qaydlari (agar OR-03 jarayoni ularni yaratsa) | Rozilik jarayoni bajarilganini tasdiqlash; trigger — last interview yoki study close (owner tanlaydi). | 90 kun / 1 yil / 5 yil triggerdan keyin; uzoq variant faqat mutaxassis ko'rigidan keyin ko'rib chiqilsin. | Faqat owner-approved minimal qayd maydonlari saqlansin. Qayd yaratish, muddat va o'chirish OR-03 hamda malakali ko'rikka bog'liq. |
| Ishtirokchi aloqa va scheduling ma'lumoti | Suhbatni kelishish va tasdiqlangan follow-up; trigger — oxirgi zarur aloqa yoki tasdiqlangan withdrawal oynasi tugashi. | 7 kun / 30 kun / 90 kun triggerdan keyin. | Alohida saqlansin; tasdiqlangan monitor o'chirishni bajarsin, custodian tekshiruvni qayd etsin. Channel/provider backup nusxalari alohida tekshiriladi. |
| Analysis extracts va aggregated findings | Tahlilni tekshirish va hisobot; trigger — final report approval yoki study close. | 3 oy / 12 oy / 24+ oy triggerdan keyin. | Coded extracts va disclosure-reviewed agregatlarni alohida boshqaring; coded ma'lumot anonim deb faraz qilinmasin. |
| Backups, exports va temporary copies | Recovery yoki tasdiqlangan tahlil/transfer; backup triggeri — primary source o'chirilishi, temporary copy triggeri — vazifa tugashi. | Backup: 30 kun / 90 kun / 12 oygacha source deletion'dan keyin; exports manba data-class muddatini meros oladi; temporary copies: ishlatilgach tezda, 7 kun faqat misol outer limit. | Platforma admini texnik expiry/deletion'ni bajarishi mumkin, custodian bajarilganini tekshirishi mumkin; platforma, versiya, trash, qurilma va uchinchi tomon nusxalari tekshirilmaguncha to'liq o'chirish va'da qilinmasin. |

Har bir muddat, trigger, withdrawal oynasi, mas'ul rol, o'chirish dalili, backup istisnosi va ishtirokchiga beriladigan matn: **OWNER DECISION REQUIRED**. OR-05/06/07/08 va OR-11 bog'liqliklari (tayinlanmagan mas'ullar, aloqa kanali, platforma, taklif qilingan access matrix va backup qobiliyati) hal bo'lmaguncha amaliy deletion jadvali tuzilmaydi. Malakali mahalliy privacy/legal ko'rigi talab qilinishi mumkin; bu reja qonuniy muddat yoki muvofiqlik xulosasini bermaydi.

Participant suhbatdan keyin withdrawal/deletion so'rashi mumkin bo'lgan muddat va kanal: **OWNER DECISION REQUIRED**. Raw notes, coded extracts, aggregate findings va consent records'ni o'chirish doirasi, backup va uchinchi tomon nusxalarining kechikishi, o'chirishni bajaruvchi hamda bajarilganini qayd etish ham alohida tasdiqlansin.

### OR-10 withdrawal va ma'lumotni chiqarish/o'chirish jarayoni

Quyidagi jarayon hozircha variantlar tahlilidir, tasdiqlangan tartib emas. Pre-interview rad etish, suhbat davomida to'xtatish va suhbatdan keyingi murojaatlar uchun yakuniy qoida, window/trigger va participant-facing matnni loyiha egasi tasdiqlashi kerak.

- **Suhbatdan oldin:** qatnashchi rozilik bermasa yoki fikridan qaytsa, suhbat boshlanmasin va mazmunli research notes olinmasin. Alohida consent record faqat OR-03 bo'yicha tasdiqlangan bo'lsa yaratiladi va o'zining saqlash/o'chirish qoidasiga amal qiladi.
- **Suhbat davomida:** suhbatdosh suhbatni va note-taking'ni darhol to'xtatadi. Oldindan olingan session notes'ni darhol chiqarish/o'chirish yoki cheklangan holda OR-10 qarorigacha ushlab turish variantlari bor; faqat working analysis'dan chiqarish butunlay o'chirish degani emas.
- **Suhbatdan keyin:** request window, boshlanish triggeri va murojaat kanali hozir belgilanmagan. Loyiha egasi analysis cutoff'igacha muddat, keyingi case-by-case jarayon yoki mutaxassis/platforma ko'rigigacha defer variantidan birini tanlashi mumkin; bu yerda kalendar muddat belgilanmaydi.
- **Participant code orqali topish:** code-to-record index yoki alohida, cheklangan code-to-contact link ishlatish yoxud keyingi topish imkoni cheklanganini ochiq aytish variantlari bor. Kod link bilan bog'lanishi mumkin bo'lsa anonim emas. Bunday link, agar tasdiqlansa, OR-08 access matrix'iga mos ravishda notes/contact data'dan ajratilsin.
- **Coded notes va tahlil:** tasdiqlangan mas'ul researcher/analyst tegishli raw/coded notes va analysis extracts'ni aniqlaydi; kelajakdagi tahlildan chiqarish, topilgan nusxalarni o'chirish va o'chirishni qayd etish alohida tasdiqlanadi. Oldingi qarorlar, agregatlar yoki tarqatilgan hisobotlardan to'liq ajratish har doim ham mumkin deb taxmin qilinmasin.
- **Aggregated findings:** authorized reviewer small-group, rare-role va sensitive-detail disclosure/re-identification risk'ini ko'rib, zarur bo'lsa natijani umumlashtirishi, qisqartirishi yoki bostirishi mumkin. Oldin ulashilgan nusxalarni qaytarib olish kafolatlanmaydi.
- **Backup, export va uchinchi tomon nusxalari:** admin faqat tasdiqlangan texnik ko'rsatma bilan primary file, versions, trash, exports, devices, replicas va processor copies'ni boshqaradi; custodian bajarilgan ishni tekshirishi mumkin. Backup expiry OR-09, platforma qobiliyati OR-07 va security/backup nazorati OR-11 bilan bog'liq; primary copy o'chishi backup/third-party deletion bo'lganini isbotlamaydi.

Shartli rollar: interviewer requestni qabul qilib (faqat tasdiqlangan aloqa kanali bo'lsa) darhol note-taking'ni to'xtatadi; custodian code orqali qidirish va bajarilgan ish reyestrini yuritishi mumkin; authorized analyst/researcher tahlil materiallarini belgilaydi; platform administrator tasdiqlangan texnik deletion'ni bajaradi; loyiha egasi istisno va tashqi muloqotni hal qiladi. Hech bir shaxs, kanal yoki ruxsat tayinlanmagan.

OR-05/06/07/08/09/11 va DEC-024 bo'yicha mas'uliyat, aloqa, platforma, access, retention va backup qarorlari ochiq qoladi. Loyiha egasi barcha bosqichlar, deletion scope, istisnolar va ishtirokchi tushuntirishini tasdiqlamaguncha recruitment/fieldwork va suhbatdan keyingi deletion va'dasi berilmasin; zarur bo'lsa malakali mahalliy privacy/legal review olinsin.

Suhbat paytida qatnashchi to'xtash yoki savoldan voz kechishni so'rasa, suhbat darhol to'xtatiladi va keyingi qayd olinmaydi. Suhbatdan keyingi withdrawal/deletion va'dasi hozir berilmaydi: participant code orqali qaydlarni topish, qisman tahlil qilingan ma'lumot, zaxira nusxalari va butunlay o'chirish imkoniyati bo'yicha jarayon tasdiqlanishi lozim. Bu tartib Information Sheet va rozilik matnida recruitmentdan oldin bir xil qilib tushuntiriladi.

Jarayon tasdiqlanmaguncha ishtirokchi jalb qilinmasin va suhbat o'tkazilmasin.

## 7. Backup va uchinchi tomon servislar

- Stage 2 research uchun alohida project-controlled backup yaratish yoki yaratmaslik, qaysi data class'larni kiritish va qabul qilinadigan data-loss/recovery trade-off: **OWNER DECISION REQUIRED**. Alohida backup yo'qligi provider-managed replicas, versions yoki service recovery copies yo'qligini anglatmaydi; ularni aniqlab inventory va deletion qoidalariga kiriting. Backup yo'q va boshqa nusxa bo'lmasa, primary storage yo'qolsa research record'lar tiklanmasligi mumkin.
- Backup yaratilsa, primary/processing/support/backup data location, provider/subprocessor/admin kirishi, encryption va key control, MFA/least-privilege ruxsatlar, restore authority va audit log imkoniyati tekshirilsin. Bu imkoniyatlar hozir tasdiqlanmagan.
- Backup alohida, source data class'dan keng bo'lmagan access bilan boshqarilsin; admin kontentga default kira olmasin. Named account, MFA mavjud bo'lsa, va OR-08'ga muvofiq tasdiqlangan access ishlatilsin.
- Restore faqat tasdiqlangan vakolatli shaxs tomonidan, avval izolyatsiyalangan/restricted joyga bajarilsin. Integrity va ruxsatlarni tekshirib, release qilishdan oldin owner-approved deletion/withdrawal register bilan solishtirib, backup'dan qaytgan o'chirilgan yozuvlarni qayta o'chirish/cheklash jarayonini bajaring.
- Backup/restore, export, deletion va admin amallari loglansin; emergency/break-glass access sababi, approver, muddati va post-action review'i belgilanmaguncha yoqilmasin.
- Backup muddati, expiry triggeri va avtomatik deletion: **OWNER DECISION REQUIRED**; OR-09'dagi variantlar faqat misol. Primary file'ni o'chirish backup, version, trash, replica yoki provider copy o'chganini isbotlamaydi.
- Export, temporary files, sync/device copies, version history va trash/recycle bin uchun alohida inventory, access va deletion usuli belgilang. Local copies yoki unmanaged endpoints'ga export qilishni default taqiqlang, faqat owner-approved zarurat bo'lsa istisno.
- Agar restore yo'li mavjud bo'lsa, restore va deletion-propagation testlarini synthetic data bilan bajaring; backup bo'lmasa, restore testi `not applicable` sifatida qayd etilib, provider-managed nusxalar tekshirilsin. Tegishli admin/access/log testlari synthetic accounts/data bilan bajarilsin; natija va topilgan kamchiliklar hujjatlashtirilsin. Participant data bilan test qilish mumkin emas.
- Audio/video va avtomatik transkripsiya rejalashtirilmagan. Bulutli transkripsiya, AI yordamchisi yoki generativ AI'ga participant notes yuborish taqiqlansin, toki loyiha egasi aniq tasdiqlab, privacy/security va vendor shartlari tekshirilmaguncha.
- Videoaloqa, tarjima, survey yoki fayl almashish vositalari hali tanlanmagan. Uchinchi tomon ishlatilishidan oldin provider va subprocessor, data location, admin/support access, backup/restore, export/deletion propagation, loglar, retention/deletion va incident shartlari ko'rib chiqilsin; platforma imkoniyati hujjat va sozlamalar bilan tekshirilmaguncha da'vo qilinmasin.
- Interpreterni jalb qilish zarur bo'lsa, uning maxfiylik majburiyati, ishtirokchi roziligi va ma'lumotga kirish doirasi oldindan tasdiqlansin.
- Uchinchi tomon servisi tanlash va tasdiqlash uchun mas'ul shaxs: **OWNER DECISION REQUIRED**.

Restore yoki backup kiritilishi natijasida deleted/withdrawn data qayta paydo bo'lishi, provider backup muddati, restore yordamida ma'lumot ko'rinishi, export va log imkoniyatlari bo'yicha tasdiqlangan faktlar yo'q. Har bir control owner approval'dan oldin test qilinib, natijasi saqlansin; kerak bo'lsa malakali mahalliy privacy/legal ko'rigi olinsin. Bu reja production RPO/RTO yoki compliance xulosasi bermaydi.

## 8. Ma'lumot yo'qolishi yoki ruxsatsiz kirish

Bu bo'lim incident response'ning taklif etilayotgan minimal yo'nalishidir; u tasdiqlangan incident siyosati yoki huquqiy bildirish muddati emas.

Ma'lumot yo'qolishi, noto'g'ri ulashilishi, ruxsatsiz kirish yoki noto'g'ri shaxsga yuborilishi gumon qilinsa:

1. Yangi yig'ish va ulashishni vaqtincha to'xtatib, mavjud kirish huquqlarini xavfsiz tarzda cheklash.
2. Tadqiqotchi/intervyuer belgilangan incident lead va loyiha egasiga tasdiqlangan maxfiy kanal orqali zudlik bilan xabar beradi. Mas'ul shaxslar/kanal: **OWNER DECISION REQUIRED**.
3. Voqea va ko'rilgan choralarni xavfsiz qayd etish; keraksiz nusxa yaratmaslik va dalillarni o'zgartirmaslik.
4. Qaysi ma'lumot, nusxa, xizmat va ishtirokchilar ta'sirlanganini faqat vakolatli shaxslar aniqlashi.
5. Malakali privacy/security/legal mutaxassisi bilan xavfni va har qanday tashqi xabarnoma majburiyatini baholash; o'zboshimchalik bilan qonuniy muddat yoki majburiyat e'lon qilmaslik.
6. Ishtirokchilarga xabar berish zarurati, mazmuni, kim yuborishi va qachon yuborishi bo'yicha loyiha egasi hamda mutaxassis qarorini olish.
7. Qayta boshlashdan oldin sababni bartaraf etish, kirishlarni tekshirish va loyiha egasi tasdig'ini olish.

Incident lead, eskalatsiya yo'li, javob va xabarnoma muddati, tashqi aloqa egasi hamda qayta boshlash vakolati: **OWNER DECISION REQUIRED**. Bu reja hech qanday yuridik xulosa bermaydi.

## 9. Fieldworkdan oldingi owner approval gate

Quyidagilar tasdiqlanmaguncha hujjatlar DRAFT bo'lib qoladi va tadqiqot boshlanmaydi:

- [ ] Research protocol va faqat 18+ ishtirokchi qoidasi.
- [ ] Participant Information Sheet va recruitment invitation matnlari.
- [ ] Rozilik usuli va matni, rozilik qaydi yaratilishi/tarkibi/saqlanishi/kirish huquqi, withdrawal va deletion tushuntirishi.
- [ ] Storage platformasi/data location va minimal xavfsizlik sozlamalari.
- [ ] Mas'ul shaxslar, ruxsatli foydalanuvchilar va incident aloqa kanali.
- [ ] Har bir ma'lumot toifasining retention/deletion jadvali, jumladan backup va uchinchi tomon nusxalari.
- [ ] Research-only backup/no-backup tanlovi, data locations, encryption/access/log controls va provider cheklovlari; restore yo'li mavjud bo'lsa synthetic deletion-propagation testlari hamda restore'dan keyingi deleted-record tekshiruvi (aks holda `not applicable` asosini hujjatlashtirish).
- [ ] Uchinchi tomon servislaridan foydalanish yoki foydalanmaslik.
- [ ] Intervyu o'tkazuvchi va zarur maxfiylik/huquqiy ko'rik.

**Hozirgi holat:** saqlash platformasi, research backup/no-backup tanlovi, restore/deletion-propagation testlari, mas'ul shaxs, kirish ro'yxati, muddatlar, withdrawal/deletion jarayoni va incident aloqa yo'li belgilanmagan. Ularning barchasi **OWNER DECISION REQUIRED**.
