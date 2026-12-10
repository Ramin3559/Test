# MASTERPRO

Usta, briqada və tikinti şirkəti üçün vahid iş, resurs və maliyyə platforması

**Tam ilkin texniki tapşırıq**

Versiya 1.1 · 10 dekabr 2026

Addım-addım yazı planı Excel faylındadır: `docs/MasterPro_Texniki_Tapsiriq.xlsx`. Əvvəl standart paket, sonra bir usta, sonra işçi və komanda, sonra genişlənmə və tam versiya.

Layihənin məqsədi: fərdi ustanın işlərini qeyd etdiyi proqramdan başlayıb, ustanın, briqadanın və gələcəkdə tikinti şirkətinin bütün fəaliyyətini bir platformadan idarə etmək. İstifadəçi böyüdükcə imkanlar genişlənir. Ayrı-ayrı proqramlar yazılmır.

Bu sənəd əvvəlki MasterPro müzakirəsini və sonradan qərarlaşdırılan istiqamətləri birləşdirir: işçilər və briqadalar, alət-avadanlıq-geyim uçotu, layihənin tam maya dəyəri, Azərbaycan üzrə ərazi sistemi, «Axtarıram / Lazımdır», ödənişli paketlər, məlumatın düzgünlüyü və mərhələli arxitektura. Sənədə həmin qeydlərdə açıq qalmış texniki qaydalar da daxil edilib: smeta və gündəlik iş, müştəri və təhvil aktı, maaş və avansın uçot məntiqi, anbarla layihə xərcinin ayrılması, rollar, bildirişlər, verilənlər xəritəsi, qəbul meyarları.

Bu, ekran prototipi və yekun SQL sxemi deyil. Təsdiqdən sonra detallı SRS, ekranlar, verilənlər bazası və proqramlaşdırma tapşırıqları hazırlanır.

---

## Mündəricat

1. Layihənin mahiyyəti və məqsədləri
2. İstifadəçilər, böyümə yolu və çox-şirkətli model
3. Paketlər və imkan sərhədləri
4. Modul xəritəsi
5. Usta, layihə, smeta və gündəlik iş
6. Müştərilər, ödəniş və təhvil aktı
7. İşçilər, briqadalar, davamiyyət və əməkhaqqı
8. Alət, avadanlıq, geyim və təhvil-təslim
9. Material, anbar və vahid kataloq
10. Layihənin tam xərc hesablanması və maliyyə
11. Bütün Azərbaycan üzrə ərazi sistemi
12. «Axtarıram / Lazımdır»
13. Mağazalar, qiymət müqayisəsi və reklam
14. Hesabatlar və AI məsləhətçi
15. İstifadəçi rolları və icazələr
16. Məlumatların düzgünlüyü
17. Bildirişlər və inteqrasiyalar
18. Texniki arxitektura və təhlükəsizlik
19. Verilənlər bazasının ilkin xəritəsi
20. Mərhələli inkişaf və MVP
21. Qəbul meyarları, risklər və uğur göstəriciləri
22. Növbəti addımlar və açıq qərarlar

---

## 1. Layihənin mahiyyəti və məqsədləri

MasterPro tikinti və təmir ustaları üçün idarəetmə platformasıdır. Sistem yalnız «bu gün nə iş gördüm» qeydindən ibarət olmamalıdır. İş, işçi, alət, material, ərazi və pul bir-biri ilə bağlı olmalıdır.

| İstiqamət | Məzmun |
| --- | --- |
| İşin idarə olunması | Layihə, müştəri, smeta, gündəlik iş, təhvil, işçi, briqada, davamiyyət. |
| Resurs uçotu | Material anbarı, alət, avadanlıq, iş geyimi, fərdi mühafizə vasitəsi, təhvil-təslim. |
| Maliyyə | Maaş, material, alət, təmir, icarə, geyim, nəqliyyat, yanacaq və digər xərclərdən layihənin maya dəyəri, gəliri və mənfəəti. |
| Alış və bazar | Ehtiyac siyahısı, alət və material axtarışı, müqayisə, mağaza təklifi. Sonra müştəri sifarişi və reklam. |

**Əsas prinsip:** məlumat bir dəfə daxil edilir və icazəli modullarda avtomatik istifadə olunur.

Nümunə: layihəyə sərf olunan material anbar qalığını azaldır, həmin layihənin maya dəyərinə düşür və hesabatda görünür. İşçiyə verilən alət anbar statusunu dəyişir, işçinin profilində görünür və təsdiq gözləyir. Bu hərəkət özü ikinci dəfə xərc yaratmır.

### Əsas məqsədlər

- Ustanın gündəlik qeydini sadələşdirmək və dəftər-excel uçotunu azaltmaq.
- Layihənin real maya dəyərini, gəlirini və mənfəətini göstərmək.
- İşçi, briqada, maaş, davamiyyət və təhvil-təslimi bir yerdə saxlamaq.
- Alət, geyim və materialın kimdə olduğunu və vəziyyətini izləmək.
- Ustaya peşəsinə, işinə və əlində olan inventara görə alət və material tövsiyə etmək.
- Ölkə üzrə əraziyə görə axtarışı yaxın yerdən başlatmaq.
- İstifadəçi fərdi ustadan briqadaya, sonra şirkətə keçəndə köhnə məlumatı saxlamaq.
- Yeni modul əlavə etmək üçün proqramı yenidən yazmağa ehtiyac qoymamaq.

---

## 2. İstifadəçilər, böyümə yolu və çox-şirkətli model

| İstifadəçi | Əsas ehtiyac |
| --- | --- |
| Fərdi usta | Öz layihələri, müştəriləri, gündəlik işi, xərcləri və sadə inventarı. |
| Usta Pro | Daha çox layihə, smeta, maya dəyəri və hesabat. |
| Briqadir | Öz briqadasının işçiləri, davamiyyəti, işi və onlara verilən əşyalar. |
| Layihə rəhbəri | Layihənin bütün briqadaları, xərcləri, təhvili və nəticəsi. |
| İşçi | Öz profili, gündəlik işi, davamiyyəti və təhvil verilmiş əşyaları təsdiqləmək. |
| Mühasib | Maaş, avans, gəlir, xərc, borc. İş sənədlərinə məhdud çıxış. |
| Anbar məsulu | Material və alət qalığı, giriş-çıxış, sayım. |
| Müştəri | Sonrakı mərhələdə iş sifarişi, öz sifarişinin statusu. |
| Mağaza | Filial, anbar, qiymət, stok, çatdırılma ərazisi, qiymət təklifi. |
| Platforma administratoru | Kataloqlar, ərazi siyahısı, moderasiya, paket, reklam, təhlükəsizlik. |

Hər fərdi usta və hər şirkət platformada ayrı hesabda işləyir. Bir hesab digərinin layihəsini, maaşını, anbarını və müştərisini görmür.

Fərdi usta da ilk gündən öz hesabı ilə açılır. Paket Briqada və ya Business olduqda yeni boş hesab yaradılmır: eyni hesabın imkanları artır, köhnə layihələr, müştərilər və xərclər qalır.

Marketplace və mağaza axtarışında yalnız sahibinin paylaşdığı ehtiyac siyahısı və mağazanın ictimai təklifi görünür. Şəxsi reytinq və daxili maliyyə paylaşılmır.

---

## 3. Paketlər və imkan sərhədləri

Paket hüquqdur, ayrı proqram deyil. Yüksəltmə və endirmə məlumatı silmir. Endirmədə limitdən artıq qalan köhnə yazılar oxuna bilir, limit doludursa yeni yazı əlavə olunmur.

Aşağıdakı limitlər ilkin təklifdir. Dəqiq rəqəmlər pilot istifadəsindən sonra təsdiqlənəcək.

| Paket | Əsas imkan | İlkin limit təklifi |
| --- | --- | --- |
| Free | Fərdi usta: layihə, müştəri, gündəlik iş, sadə xərc, şəxsi ehtiyac siyahısı. | 1 istifadəçi, 5 aktiv layihə, briqada və maaş yoxdur, mağaza ilə paylaşım yoxdur. |
| Usta Pro | Smeta, plan-fakt, layihə maya dəyəri, material anbarı, hesabat və ixrac. | 1 istifadəçi, 30 aktiv layihə, işçisiz. |
| Briqada | İşçilər, briqadalar, 4 maaş modeli, davamiyyət, avans, alət və geyim təhvili. | 1 briqada, 15 işçi, briqadir rolu. |
| Business / Company | Çoxlu layihə və briqada, layihə rəhbəri, təsdiq axını, şirkət üzrə ümumi xərc. | Çoxlu briqada və istifadəçi; limit müqavilə ilə. |
| AI əlavəsi | İzahlı tövsiyə, alət alternativi, smeta və xərc şərhi. Özbaşına əməliyyat yaratmır. | Usta Pro və yuxarı paketə əlavə. |
| Smart Shopping | Müqayisə, qiymət izləmə, mağazaya ehtiyac siyahısı, şəxsi reytinq. | Usta Pro və yuxarı paketə əlavə. |

Ödənişli reklam və sponsorlu təklif axtarışın şəxsi reytinqini və «ən uyğun» sırasında yerini dəyişmir. Sponsorlu nəticə ayrıca işarələnir.

Gələcək gəlir mənbələri, bu sənədin sonrakı mərhələləri üçündür: mağaza abunəsi, müştəri sifariş bazarında komissiya, sponsorlu yer. İlk buraxılışda ödəniş yalnız paket və iki əlavə üçündür.

---

## 4. Modul xəritəsi

| № | Modul | Əhatə | İlk açıldığı mərhələ |
| --- | --- | --- | --- |
| 1 | Hesab və paket | Hesab, istifadəçi, rol, paket, imkan bayrağı. | 1 |
| 2 | Ərazi kataloqu | Ölkə, şəhər/rayon, qəsəbə/kənd. | 1 |
| 3 | Usta profili | Peşə, yaşayış yeri, xidmət əraziləri. | 1 |
| 4 | Müştəri | Kart, əlaqə, layihə tarixçəsi. | 1 |
| 5 | Layihə | Ünvan, status, məbləğ, məsul şəxs. | 1 |
| 6 | Smeta və iş növü | Həcm, vahid, qiymət, plan və fakt. | 1 (Usta Pro) |
| 7 | Gündəlik iş | Jurnal, miqdar, foto, təsdiq. | 1 |
| 8 | Xərc və gəlir | Xərc növləri, ödəniş, borc, mənfəət. | 1 |
| 9 | İşçi və briqada | Peşə, vəzifə, məsuliyyət, briqada tərkibi. | 2 |
| 10 | Davamiyyət və maaş | Günlük, aylıq, saatlıq, işəgörə; avans. | 2 |
| 11 | Alət və geyim | Pasport, təhkim, qaytarma, zədə, itki, təmir, icarə. | 2 |
| 12 | Material anbarı | Giriş, çıxış, sayım, qalıq, layihəyə sərf. | 1-də sadə, 2-də tam |
| 13 | Axtarıram | Ehtiyac, tövsiyə, müqayisə, təklif, inventara alış. | 3 |
| 14 | Mağaza | Filial, anbar, çatdırılma, qiymət və stok tarixi. | 3 |
| 15 | AI məsləhətçi | İzahlı tövsiyə, alternativ, qəbul və rədd. | 4 |
| 16 | Sifariş bazarı və reklam | Müştəri sifarişi, mağaza hesabı, sponsorlu yer. | 4 |
| 17 | Şirkət idarəetməsi | Çoxlu komanda, təsdiq, ümumi xərc, geniş hesabat. | 5 |

---

## 5. Usta, layihə, smeta və gündəlik iş

### 5.1. Usta profili

- Ad, əlaqə, bir və ya bir neçə peşə (kataloqdan).
- Yaşayış ərazisi bir yerdə saxlanır. Xidmət göstərdiyi şəhər və rayonlar ayrı siyahıdır. Usta bir neçə rayonda işləyə bilər.
- Profil şəkli və qeyd könüllüdür.

### 5.2. Layihə

- Ad, müştəri, işin ünvanı, ərazi (şəhər/rayon və qəsəbə/kənd), əlavə ünvan mətni.
- Status: planlaşdırılır, davam edir, dayandırılıb, təhvil verilib, ləğv edilib.
- Başlanğıc və planlaşdırılan bitmə tarixi. Faktiki bitmə təhvil zamanı yazılır.
- Məsul şəxs. Birinci mərhələdə ustanın özü. Sonra layihə rəhbəri.
- Müqavilə və ya razılaşdırılmış məbləğ. Boş ola bilər, o vaxt gəlir əl ilə daxil edilir.
- Layihənin yeri ustanın yaşayış yerindən asılı deyil.

### 5.3. İş növləri və smeta

İş növü kataloqdandır: peşə, ad, ölçü vahidi. Usta kataloqa öz iş növünü təklif edə bilər; platforma təkrarı birləşdirir.

Smeta sətri: iş növü, miqdar, vahid, vahid qiymət, məbləğ. Məbləğ miqdar və qiymətdən hesablanır, əl ilə sərbəst yazılmır.

- Plan smetası razılaşdırılmış həcmdir.
- Fakt həcm təsdiqlənmiş gündəlik jurnaldan yığılır.
- Hesabat planı, faktı və fərqi göstərir.
- Free paketdə smeta yoxdur; gündəlik iş və sadə xərc var. Usta Pro-dan smeta açılır.

### 5.4. Gündəlik iş jurnalı

- Tarix, layihə, işçi, iş növü, miqdar, qeyd.
- Birinci mərhələdə işçi ustanın özüdür.
- İşçi sonrakı mərhələdə öz profilindən gündəlik işini daxil edir. Briqadir və ya layihə rəhbəri təsdiqləyir. Təsdiqdən sonra miqdar sərbəst dəyişmir; düzəliş yeni sətir və səbəb ilə yazılır.
- Eyni işçi, eyni gün, eyni layihə və eyni iş növü üçün ikinci sətir xəbərdarlıq verir. İstifadəçi bunu qəsdən ayrı sətir kimi saxlaya bilər, sistem isə bunu işarələyir.
- Foto könüllüdür: işdən əvvəl, işdən sonra, qaimə. Foto layihəyə bağlı qalır və auditi saxlanır.

---

## 6. Müştərilər, ödəniş və təhvil aktı

- Müştəri: ad, telefon, ərazi, ünvan, qeyd. Eyni telefon eyni hesabda xəbərdarlıq yaradır, səssiz təkrar kart açılmır.
- Layihə bir müştəriyə bağlanır. Müştəri bir neçə layihəyə malik ola bilər.
- Müştəridən daxilolma: tarix, məbləğ, üsul (nağd, köçürmə, digər), aid olduğu layihə.
- Razılaşdırılmış məbləğ gəlir kimi qeydə alına bilər, pul isə hələ gəlməyə bilər. Sistem mənfəəti və real pul axınını ayrı göstərir.
- Alacaq = təsdiqlənmiş gəlir − daxil olan ödənişlər.

Təhvil aktı Usta Pro-dan açılır:

- Akta təsdiqlənmiş gündəlik iş sətirləri və ya smeta faktı düşür.
- Status: qaralama, göndərildi, təsdiqləndi.
- Təsdiqdən sonra aktın sətirləri redaktə olunmur. Səhv varsa düzəliş aktı yazılır.
- Akt təsdiqi anbarı və maaşı özbaşına dəyişmir. O, görülən işin rəsmi qeydidir.

Müştərinin özü sifariş yerləşdirməsi 4-cü mərhələnin işidir. 1-ci mərhələdə sifarişi usta daxil edir.

---

## 7. İşçilər, briqadalar, davamiyyət və əməkhaqqı

Bu modul 2-ci mərhələdə, Briqada paketində açılır. Məlumat modeli 1-ci mərhələnin hesab və layihə açarlarına bağlanır, ona görə nüvə yenidən yazılmır.

### 7.1. İşçi və briqada

- İşçi profili: ad, telefon, peşə, vəzifə, məsuliyyət, əlaqə, işə giriş tarixi, status (aktiv, məzun, ayrılıb).
- Eyni telefon və ya eyni şəxsiyyət nömrəsi eyni şirkətdə təkrar aktiv işçi yaratmır.
- Hər işçinin şəxsi profili və iş tarixçəsi var: layihələr, gündəlik iş, davamiyyət, ödəniş, təhkim edilmiş əşyalar.
- Briqada: ad, briqadir, üzvlər, təhkim olunduğu layihə və ya layihələr.
- Briqadir yalnız öz briqadasını idarə edir. Layihə rəhbəri layihənin bütün briqadalarını görür. Şirkət sahibi hamısını görür.
- İşçi başqasının maaşını və başqasına verilmiş əşyanı görmür.

### 7.2. Əməkhaqqı modelləri

İşçinin bir əsas modeli olur. İkinci model eyni işi bir daha ödəmir. Əlavə haqq yalnız ayrıca sazlama ilə, «əsas + əlavə» kimi açılır.

| Model | Hesablama |
| --- | --- |
| Günlük | Günlük tarif × davamiyyəti təsdiqlənmiş gün sayı. |
| Aylıq | Sabit aylıq, və ya aylıq məbləğin iş günlərinə bölünüb davamiyyətə vurulması. Hansı variant olduğu kartada seçilir. |
| Saatlıq | Saatlıq tarif × təsdiqlənmiş saat. Saat gündəlik jurnal və ya davamiyyət vərəqindən gəlir. |
| Görülən işə görə | Təsdiqlənmiş miqdar × iş növünün tarifı. Təsdiqlənməmiş jurnal maaşa düşmür. |

Maaş layihələrə bölünür:

- Günlük və saatlıq modeldə gün və ya saat hansı layihədədirsə, xərc ora düşür.
- İşəgörə modeldə sətrin layihəsi xərcin yeridir.
- Aylıq modeldə işçinin həmin dövrdə layihələr üzrə gün və ya saat payına bölünür.
- Heç bir layihəyə düşməyən hissə şirkətin ümumi xərcində qalır, səssizcə bir layihəyə yazılmır.

### 7.3. Davamiyyət

Hər gün aktiv işçilərin siyahısı açılır. Gün yekunu dörd rəqəmdir və sətirlərdən sayılır: siyahıdakı işçi sayı, gəldi, gəlmədi, qismən. Rəqəm əl ilə yazılmır.

| Status | Qayda |
| --- | --- |
| Gəldi | Tam gün. Günlük tarif tam hesablanır. |
| Gəlmədi | Tarif hesablanmır. Qısa səbəb könüllüdür. |
| Qismən | İşi olub, günün bir hissəsində çıxıb və ya gec gəlib. Giriş saatı, çıxış saatı və qısa səbəb məcburidir. |
| İcazəli | Əvvəlcədən icazə. Susmaya görə ödənilmir. |
| Xəstə | Susmaya görə ödənilmir. Ödəniş yalnız sazlamada açıq yazılanda hesablanır. |

Qismən günün məbləği: iş saatı / 8 × günlük tarif. 8 rəqəmi sazlamadır. Saat və ya səbəb boşdursa sətir saxlanmır.

Bir işçi üçün eyni gündə bir sətir olur. Hər aktiv işçinin sətri dolmadan gün bağlanmır. Bağlı günün sətri silinmir. Gəlməyən və qismən çıxan adam gün yekununda ayrı görünür ki, usta həmin gün neçə nəfər olduğunu bilsin.

### 7.4. Avans

Avans layihə xərci deyil. Avans işçiyə verilmiş öndən ödənişdir və işçinin avans qalığını artırır.

- Maaş hesablananda avans qalığı tutulur.
- Tutulma maaşı azaldır, layihəyə ikinci xərc yazmır.
- Layihə maya dəyərinə yalnız hesablanmış əməkhaqqı düşür.
- Avans məbləği sıfırdan böyük olmalıdır. Qalıqdan artıq tutma bağlanır.

### 7.5. Maaş dövrü

Dövr açılır, sistem hesablayır, məsul şəxs yoxlayır, təsdiqləyir, ödəniş qeyd olunur. Təsdiqlənmiş dövrün sətirləri redaktə olunmur. Səhv üçün əks yazılış və ya növbəti dövrə düzəliş açılır. Kim təsdiqləyib, nə vaxt, saxlanır.

---

## 8. Alət, avadanlıq, geyim və təhvil-təslim

### 8.1. Əşya pasportu

- Ad, kateqoriya (alət, avadanlıq, geyim, fərdi mühafizə vasitəsi), inventar nömrəsi, marka, model.
- Alış tarixi, alış qiyməti, satıcı, zəmanət bitmə tarixi.
- Ölçü və ya xüsusiyyət, foto, qeyd.
- Cari yer: anbar, layihə (iş), işçi və ya komanda. Eyni ədəd eyni anda iki yerdə olmur.
- Vəziyyət bir qiymətdir: işlək, təmirdə, yararsız, itib.
- Model üzrə yekun: neçə dəfə alınıb, neçə ədəd alınıb, neçəsi işləkdir, neçəsi təmirdədir, neçəsi yararsızdır, neçəsi itib. İşlək sayı anbarda, işdə, işçidə və komandada olan işlək ədədlərin cəmidir.

### 8.2. Qaytarılan və sərf olunan

- Alət və avadanlıq qaytarılandır. Təhkim, qaytarma, zədə, itki və təmir izlənir.
- İş geyimi və fərdi mühafizə vasitəsi sazlamaya görə qaytarılan və ya sərf olunan ola bilər.
- Sərf olunan əşya veriləndə layihəyə və ya şirkət xərcinə yazılır və qaytarma tələb olunmur.
- Qaytarılan əşyanın işçiyə verilməsi xərc yaratmır.

### 8.3. Təhvil-təslim

- Əşya işçiyə, briqadaya və ya birbaşa layihəyə təhkim edilir.
- Verilmə tarixi, gözlənilən qaytarma, faktiki qaytarma saxlanır.
- Veriləndə və qaytarılanda vəziyyət qeyd olunur.
- İşçiyə verilən əşya onun profilində «təsdiq gözləyir» olur. İşçi təsdiqləyənə qədər təhvil tamamlanmış sayılmır.
- Layihə rəhbəri və səlahiyyətli anbar məsulu bütün təhvili mərkəzdən görür və yaradır.
- Qaytarma tarixi verilmə tarixindən əvvəl ola bilməz.
- Eyni qaytarılan əşya eyni anda iki nəfərdə ola bilməz.

### 8.4. Təmir, yararsız, itki və xarab olma

- Alış dəfəsi alış sənədlərinin sayıdır. Alış ədədi miqdarların cəmidir. İki dəfə, cəmi beş ədəd alınıbsa yekun 2 və 5 göstərir.
- Təmir: tarix, xərc və qısa səbəb məcburidir. Nəticə təmirdədir, işlək qayıtdı və ya yararsız oldu. Təmirdə olan ədəd başqasına verilmir.
- Yararsız: tarix və qısa səbəb məcburidir. İşə verilmir. İşlək sayı azalır, yararsız sayı artır.
- Xarab olma və itki: tarix, qısa səbəb, və iş, işçi və ya komandadan ən azı biri. Səbəb bir-iki cümlədir, məsələn kabel qırıldı və ya obyektdə qaldı. Boş səbəblə hadisə saxlanmır.
- Hadisədən sonra vəziyyət yenilənir. Xərc bir dəfə yazılır. Alış məbləği həmin anda ikinci dəfə layihəyə düşmür.
- İşçidən tutulan ödəniş itki xərcini azaldır. İkinci gəlir yazılmır.
- İcarə: başlanğıc, bitmə, günlük və ya aylıq haqq, aid layihə. İcarə haqqı xərcdir.
- Alış qiyməti yüksək olan əşya şirkət sazlamasındakı həddən yuxarıdırsa aktiv sayılır. Aktivin işçiyə verilməsi xərc deyil. Bu hədd Business mərhələsində amortizasiya üçün istifadə olunacaq. Kiçik alət alışda xərc və ya anbar ehtiyatı kimi, sazlamaya görə yazılır.

---

## 9. Material, anbar və vahid kataloq

### 9.1. Kataloq

Peşə, vəzifə, iş növü, material, alət kateqoriyası, ölçü vahidi və xərc növü sərbəst yazılmır. Vahid kataloqdan seçilir. Kataloqda olmayan ad üçün «təklif» açılır; təsdiqdən sonra hamı həmin adı görür. Bu, eyni materialın on cür yazılmasının qarşısını alır.

Ölçü vahidləri çevrilmə ilə saxlanır (məsələn, kisə və kiloqram), çevrilmə əmsalı kataloqda yoxdursa sistem özü uydurmur.

### 9.2. Anbar hərəkəti

- Anbar və saxlama yeri.
- Giriş, layihəyə çıxış, anbarlar arası köçürmə, sayım fərqi, itki, düzəliş.
- Hər hərəkətdə miqdar, vahid, tarix, mənbə sənəd və istifadəçi olur.
- Qalıq mənfi ola bilməz. Çatışmayan miqdar əməliyyatı dayandırır.
- Mənfiyə aparan düzəliş yalnız səlahiyyətli rolun təsdiqi və səbəb mətni ilə yazılır. Sayım fərqi ayrıca sətir kimi qalır, köhnə hərəkət silinmir.
- Minimum qalıq həddi xəbərdarlıq yaradır. Avtomatik sifariş yaratmır.

### 9.3. Material xərci bir dəfə yazılır

- Birbaşa layihəyə alınan material, anbara girmirsə, alış məbləği ilə həmin layihənin xərcinə düşür.
- Anbara alınan material alışda anbar ehtiyatıdır, layihə xərci deyil.
- Anbardan layihəyə çıxan material çıxış qiyməti ilə layihə xərcinə düşür. İlkin qayda: orta alış qiyməti. Son alış qiyməti şirkət sazlaması ola bilər, eyni vaxtda ikisi işləməz.
- Eyni alış həm anbar ehtiyatı, həm də layihə xərci kimi iki dəfə sayılmır.

---

## 10. Layihənin tam xərc hesablanması və maliyyə

### 10.1. Layihə maya dəyərinə daxil olanlar

- Layihəyə bölünmüş hesablanmış əməkhaqqı.
- Material sərfiyyatı: birbaşa alış və ya anbardan çıxış.
- Layihəyə aid alət və avadanlıq alışı, əgər o, anbar ehtiyatı və ya aktiv kimi ayrılmayıbsa.
- Alət və avadanlığın təmiri və icarəsi.
- Layihəyə aid iş geyimi və fərdi mühafizə vasitəsi, sərf olunan hissə.
- Nəqliyyat və yanacaq.
- Digər əlavə xərclər: yemək, yaşayış, rüsum, podrat və sazlamada açılan növlər.

### 10.2. Maya dəyərinə daxil olmayanlar

- İşçi avansı. O, tutulana qədər işçinin borcudur.
- Qaytarılan alətin işçiyə təhvili.
- Anbara alınan materialın alış məbləği, material layihəyə çıxana qədər.
- Müştəridən gözlənilən, hələ aktı və ya gəlir qeydi olmayan iş.

### 10.3. Gəlir, mənfəət, pul

- Gəlir: təsdiqlənmiş müqavilə məbləği və ya təsdiqlənmiş akt və əlavə satış.
- Layihə mənfəəti = gəlir − maya dəyəri.
- Pul axını = müştəridən daxil olan pul − faktiki ödənilən xərc və maaş.
- Mənfəət və pul qalığı eyni rəqəm deyil və ekranda ayrı göstərilir.
- Heç bir layihəyə bağlanmayan xərc şirkətin ümumi xərcidir. Layihə mənfəətinə səssizcə bölünmür. Business mərhələsində bölgü qaydası ayrıca sazlana bilər.

### 10.4. Borc

- Müştəridən alacaq.
- Mağaza və təchizatçıya borc.
- İşçiyə hesablanıb ödənilməmiş maaş.
- İşçinin qaytarmalı olduğu avans qalığı.

Valyuta ilk versiyada manatdır. Məbləğ iki onluq kəsrə qədər saxlanır. Mənfi məbləğ və sıfır ödəniş qəbul edilmir. Güzəşt və geri qaytarma ayrıca səbəbli sətirlə yazılır.

---

## 11. Bütün Azərbaycan üzrə ərazi sistemi

Struktur: ölkə → şəhər və ya rayon → qəsəbə və ya kənd.

- Siyahı platforma kataloqudur. İstifadəçi şəhər adını əl ilə uydurmur.
- Kataloq rəsmi inzibati bölgüdən yüklənir və administrator tərəfindən yenilənir.
- Ustanın yaşayış ərazisi bir yazıdır.
- Xidmət əraziləri çoxlu şəhər və rayon ola bilər.
- Layihənin ünvanı və ərazisi ayrıca yazılır.
- Mağazanın filialı, anbarı və çatdırılma əraziləri ayrıca yazılır.
- Eyni obyektin yaşayış yeri, xidmət ərazisi və iş ünvanı bir-birinin üzərinə yazılmır.

Axtarış sırası, koordinat olmadan:

1. Eyni qəsəbə və ya kənd.
2. Eyni şəhər və ya rayon.
3. Ustanın seçdiyi digər xidmət əraziləri.
4. Qalan bölgələr.

Koordinat və xəritə məsafəsi sonrakı genişlənmədir. İlk axtarış inzibati yaxınlığa əsaslanır ki, ünvanı natamam olan layihə də sıraya düşsün.

---

## 12. «Axtarıram / Lazımdır»

Usta ehtiyac duyduğu aləti və materialı siyahıya əlavə edir.

Hər sətir: nə lazımdır (kataloq və ya təklif), miqdar, vahid, büdcə, ərazi, lazım olan tarix, əlaqəli layihə (könüllü), status (açıq, təklif alınıb, alınıb, ləğv).

Tövsiyə, Smart Shopping və ya AI əlavəsi açıq olanda, bu mənbələrə baxır:

- ustanın peşəsi;
- aktiv layihənin iş növləri;
- anbarda və işçidə olan inventar;
- açıq ehtiyac siyahısı.

Sistem əlində olan aləti yenidən «al» deməzdən əvvəl inventarda göstərir.

Köhnə model seçiləndə yeni alternativlər xüsusiyyət, uyğunluq, zəmanət və servis üzrə müqayisə olunur. Uyğunluq iddiasının mənbəyi (kataloq, mağaza, usta qeydi) göstərilir. Mənbə yoxdursa sistem uyğunluğu fakt kimi yazmır.

Müqayisə meyarları: qiymət, keyfiyyət, zəmanət, servis, mövcudluq, çatdırılma. Ən ucuz variant avtomatik olaraq ən yaxşı variant sayılmır.

Usta mağaza və məhsula şəxsi reytinq yaza bilər. Bu reytinq yalnız onun hesabında sıralamaya təsir edir. Ödənişli reklam şəxsi reytinqi dəyişmir.

Usta ehtiyac siyahısını seçdiyi mağazalarla paylaşa bilər. Mağaza qiymət, mövcudluq və çatdırılma təklifi qaytarır. Paylaşılmayan siyahı mağazaya görünmür.

Alınan məhsul bir düymə ilə inventara düşə bilər: anbara, işçiyə və ya layihəyə. Alış təsdiqlənməyincə anbar qalığı artmır.

---

## 13. Mağazalar, qiymət müqayisəsi və reklam

3-cü mərhələdə mağaza hesabı açılır.

- Mağaza profili, filiallar, anbarlar, çatdırılma əraziləri.
- Məhsul: ad, kateqoriya, marka, model, qiymət, stok, zəmanət, servis qeydi.
- Qiymət və stokun son yenilənmə tarixi hər təklifin yanında görünür.
- Sazlamadakı gündən köhnə qiymət «köhnəlmiş» işarəsi alır. Susmaya görə 14 gün təklifdir, rəqəm açıq qərardır.
- Mağaza başqa mağazanın və ustanın daxili anbarını görmür.

Reklam:

- Sponsorlu təklif nəticədə ayrıca nişanlanır.
- İstifadəçi qiymətə, şəxsi reytinqə və əraziyə görə reklamdan asılı olmayan sıra seçə bilir.
- Sponsorlu yer «ən uyğun» balını və şəxsi reytinqi dəyişmir.
- Reklam mətni məhsul xüsusiyyəti kimi kataloqa yazılmır.

4-cü mərhələdə müştəri iş sifarişi yerləşdirə bilər. Sifariş ustanın xidmət ərazisinə görə göstərilir. Bu, 1-ci mərhələnin daxili layihəsini əvəz etmir: qəbul edilən sifariş mövcud layihə kartına çevrilir.

---

## 14. Hesabatlar və AI məsləhətçi

### 14.1. Hesabat

Birinci mərhələ: aktiv layihələr, bu ayın xərci və gəliri, gözləyən müştəri borcu.

Usta Pro: layihə üzrə plan-fakt, maya dəyəri, mənfəət, pul axını.

Briqada: davamiyyət, hesablanmış maaş, avans qalığı, kimdə hansı alət var, qaytarılmayan əşyalar.

Business: bütün layihələr, briqadalar, ümumi xərc və şirkət nəticəsi.

Hər hesabatın dövrü və mənbə əməliyyatı görünür. Proqnoz faktın yanında, eyni rəqəmin içində yox, ayrıca yazılır.

### 14.2. AI məsləhətçi

AI əlavə paketdir. O, icazəli məlumatı oxuyur və tövsiyəni izah edir.

- Hansı dövrə və hansı yazılara baxdığı göstərilir.
- Qiyməti və stoku olmayan məhsul üçün rəqəm uydurmur.
- Çatışmayan məlumatı gizlətmir.
- Alış, maaş təsdiqi, anbar çıxışı və təhvil yaratmır. İstifadəçi qəbul etsə, adi ekran açılır və insan təsdiqləyir.
- Sponsorlu məhsulu uyğunluq nəticəsi kimi qarışdırmır.

Əsas tövsiyə istiqamətləri: çatışmayan alət, əlində olan alətin yetməsi, köhnə modelin alternativi, layihədə kəskin artan xərc növü, qaytarılmayan təhvil, minimuma düşən material.

---

## 15. İstifadəçi rolları və icazələr

| Rol | Görür və edir | Görmür |
| --- | --- | --- |
| Platforma admini | Kataloq, ərazi, paket, moderasiya, reklam. | Şirkətin maaş və layihə məzmunu, dəstək icazəsi olmadan. |
| Şirkət sahibi / usta | Öz hesabının bütün modulları. | Başqa hesab. |
| Layihə rəhbəri | Öz layihəsinin briqadaları, işi, təhvili, layihə xərcləri. | Başqa layihənin maaşı, sazlama ilə bağlana bilər. |
| Briqadir | Öz briqadasının davamiyyəti, gündəlik işi, təhvili. | Başqa briqadanın maaşı. |
| Mühasib | Gəlir, xərc, maaş, avans, borc, hesabat. | Alət silinməsi və smeta dəyişikliyi, icazə verilməyibsə. |
| Anbar məsulu | Giriş, çıxış, sayım, təhvil sənədi. | Maaş. |
| İşçi | Öz jurnalı, öz davamiyyəti, öz əşyalarını təsdiq. | Başqasının maaşı və anbar qiyməti. |
| Mağaza | Öz filialı, qiyməti, stoku, ona gələn ehtiyac siyahısı. | Ustanın daxili maliyyəsi. |
| Müştəri | Öz ictimai sifarişi və statusu. 4-cü mərhələ. | Ustanın maya dəyəri və işçiləri. |

İcazə rol şablonundan gəlir və şirkət sahibi əlavə olaraq məhdudlaşdıra bilər. İşçi özünə maaş tarifi yaza bilməz. Mühasib təsdiqlənmiş maaşı səssizcə dəyişə bilməz.

---

## 16. Məlumatların düzgünlüyü

### 16.1. Məcburi və könüllü sahələr

| Yazı | Məcburi | Könüllü |
| --- | --- | --- |
| Layihə | Ad, status, ərazi | Müştəri, müqavilə məbləği, bitmə tarixi |
| Gündəlik iş | Tarix, layihə, işçi, iş növü, miqdar | Qeyd, foto |
| İşçi | Ad, telefon, peşə, maaş modeli və tarif | Şəxsiyyət nömrəsi, vəzifə mətni |
| Təhvil | Əşya, kimə, tarix | Gözlənilən qaytarma, qeyd |
| Xərc | Tarix, növ, məbləğ | Layihə; boşdursa ümumi xərc |
| Ehtiyac | Nə, miqdar, ərazi | Büdcə, tarix, layihə |
| Mağaza qiyməti | Məhsul, qiymət, yenilənmə vaxtı | Stok, zəmanət |

### 16.2. Yoxlamalar

- Təkrar işçi, təkrar müştəri telefonu, təkrar məhsul kodu və şübhəli təkrar gündəlik sətir aşkarlanır.
- Miqdar və pul mənfi ola bilməz. Məntiqsiz tarif, məsələn boş tariflə maaş hesabı, dövrü təsdiqə buraxmır.
- Anbar qalığı mənfi düşmür.
- Təsdiqlənmiş akt, maaş dövrü və anbar sənədi birbaşa dəyişmir.
- Kritik dəyişiklik — maaş tarifi, rol, qalıq düzəlişi, paket — ikinci səlahiyyət və ya sahibi tələb edir. Free və fərdi ustada ikinci şəxs yoxdursa, dəyişiklik yenə də tarixçəyə yazılır.
- Hər dəyişiklikdə kim, nəyi, köhnə dəyər, yeni dəyər və vaxt saxlanır.
- Maaş və maliyyə yalnız icazəli rola açılır.
- Mağaza qiyməti və stoku son yenilənmə vaxtı olmadan göstərilmir.
- Ehtiyat nüsxə gündəlik götürülür, bərpa sınağı buraxılışdan əvvəl və sonra mütəmadi aparılır.
- Hər şirkətin məlumatı digər şirkətdən texniki açarla təcrid olunur. Sorğu hesab şərti olmadan məlumat qaytarmır.

---

## 17. Bildirişlər və inteqrasiyalar

- Gündəlik iş təsdiq gözləyir, təhvil işçinin təsdiqini gözləyir.
- Qaytarma tarixi keçib, əşya hələ qayıtmayıb.
- Material minimum qalıqdadır.
- Maaş dövrü hesablanıb, təsdiq gözləyir.
- Müştəri ödənişinin gözlənilən tarixi keçib.
- Mağaza ehtiyac siyahısına təklif göndərib.
- İzlənilən qiymət büdcədən aşağı düşüb. Smart Shopping.
- Təmirə gedən alət qayıtma tarixinə çatıb.

İlk versiyada bildiriş tətbiqin içindədir. E-poçt, SMS və mobil push sonrakı inteqrasiyadır. Ödəniş provayderi, xəritə və mühasibat ixracı da sonrakı mərhələdir. İlk maliyyə ixracı cədvəl faylıdır.

---

## 18. Texniki arxitektura və təhlükəsizlik

İlk gündən bütün ekranlar yazılmır. Nüvə elə qurulur ki, 2–5-ci mərhələlər yeni modul olsun, usta və layihə modeli yenidən yazılmasın.

| Qat | Qərar |
| --- | --- |
| Frontend | React və TypeScript. Telefonda işləyən veb tətbiq (PWA). İşçi və briqadir üçün ekran əvvəlcə telefona görə qurulur. |
| Backend | ASP.NET Core Web API. Başlanğıcda modullu monolit: hesab, layihə, anbar, maaş, axtarış ayrı moduldur, ayrı proqram deyil. |
| Verilənlər bazası | Microsoft SQL Server. Hər cədvəldə hesab açarı, audit və təsdiq statusu. |
| Real-time | SignalR: bildiriş və təhvil təsdiqi. 2-ci mərhələdan etibarən. |
| Fayl | İş fotosu, akt və qaimə üçün ayrı saxlama. Format və ölçü yoxlanır. |
| Paket | İmkan bayrağı verilənlərdə saxlanır. Ekranlar proqramın surətini çıxarmır. |
| AI | Ayrı xidmət. Yazma hüququ yoxdur. Deterministik hesab (maaş, qalıq, maya) AI-ya həvalə olunmur. |
| Mobil tətbiq | İlk mərhələ PWA. Ayrıca Android və iOS ehtiyac sübutundan sonra. |

### Təhlükəsizlik

- Rol əsaslı giriş və hesablar arasında sərt ayrılma.
- Şifrələnmiş bağlantı, parolun açıq saxlanmaması, sessiya və token müddəti.
- Audit jurnalı silinməyə qarşı qorunur.
- Foto və sənəddə tip, ölçü və zərərli fayl yoxlaması.
- Müştəri telefonu və ünvanı yalnız icazəli roldadır.
- İstehsal və sınaq mühiti ayrılır. API versiyalanır. Maaş, anbar qalığı və təhvil üçün avtomatik test yazılır.
- Gündəlik ehtiyat nüsxə və yoxlanılmış bərpa.

### Zəif internet

Tikinti yerində şəbəkə kəsilə bilər. 2-ci mərhələdə gündəlik iş və davamiyyət qaralama kimi telefonda saxlanıb, bağlantı qayıdanda göndərilə bilər. Serverdə artıq təsdiqlənmiş sətir qaralamanı səssizcə əvəz etmir. Ziddiyyət istifadəçiyə göstərilir. Eyni qaralama iki dəfə göndərilsə, bir sətir yaranır.

---

## 19. Verilənlər bazasının ilkin xəritəsi

| Sahə | Əsas obyektlər |
| --- | --- |
| Hesab | Tenant, User, Role, Permission, Package, FeatureFlag |
| Ərazi | Country, Region, Settlement, ServiceArea |
| İş | Customer, Project, WorkType, Estimate, EstimateLine, WorkLog, WorkPhoto, HandoverAct |
| İşçi | Employee, Brigade, BrigadeMember, Attendance, PayScheme, PayrollPeriod, PayrollLine, Advance |
| Əşya | Item, ItemCategory, Custody, CustodyEvent, DamageReport, Repair, Rental |
| Anbar | Warehouse, Material, Unit, StockMovement, StockBalance, StockCount |
| Pul | Expense, ExpenseType, Revenue, Payment, Receivable, Payable |
| Axtarış | NeedList, NeedLine, Product, Offer, PersonalRating, PriceWatch |
| Mağaza | Shop, ShopBranch, ShopWarehouse, DeliveryZone, AdPlacement |
| Sistem | Notification, Attachment, AuditLog, Approval |

Bu, ilkin obyekt xəritəsidir, yekun cədvəl siyahısı deyil. İndekslər, hesab açarı, pulun tipi və tarixçə cədvəlləri texniki layihədə yazılacaq.

Birinci mərhələdə fiziki cədvəl kimi açılan nüvə: Tenant, User, Role, Package, Region, Settlement, Customer, Project, WorkType, WorkLog, Expense, Payment, AuditLog, Attachment. Qalan obyektlər öz mərhələsində əlavə olunur, nüvənin açarlarını dəyişdirmədən.

---

## 20. Mərhələli inkişaf və MVP

| Addım | Nəticə |
| --- | --- |
| 1. Standart | Qeydiyyat, giriş, layihə, gündəlik iş, xərc, daxilolma və layihə qalığı. |
| 2. Bir usta | Müştəri, smeta, alət alış-təmir-yararsız yekunu, material anbarı. |
| 3. İşçi və komanda | Günlük say, qismən gün və qısa səbəb, alətin işdə, işçidə və ya komandada itkisi və xarab olması, maaş, avans. |
| 4. Genişlənmə | İkinci usta hesabı və ya eyni şirkətdə ikinci istifadəçi. Köhnə məlumat qalır. |
| 5. Tam versiya | Mağaza, Axtarıram, AI, müştəri sifarişi, şirkət hesabatı. |

Yazı sırası və qəbul yoxlamaları Excel planındadır. Birinci işlək versiya yalnız Addım 1-dir. Alət cədvəlində işçi və komanda sütunları Addım 2-də boş saxlanır, Addım 3-də doldurulur. Cədvəl yenidən yazılmır. Hesab, layihə, kataloq və pul Addım 1-də açılır.

---

## 21. Qəbul meyarları, risklər və uğur göstəriciləri

### 21.1. Qəbul meyarları

- Başqa şirkətin layihəsi, maaşı və anbarı sorğuda gəlmir.
- Paket yüksələndə köhnə layihə və müştəri yerində qalır.
- Gündəlik material çıxışı qalığı azaldır və yalnız bir dəfə layihə xərcinə düşür.
- Anbara alış layihə mənfəətini həmin anda azaltmır.
- Avans maya dəyərində görünmür; maaş təsdiqində tutulur.
- Eyni alət eyni anda iki işçiyə təhkim olunmur.
- İşçi təsdiqləməyənə qədər təhvil tamamlanmış sayılmır.
- Təsdiqlənmiş maaş sətri və akt sətri birbaşa dəyişmir.
- Axtarış əvvəl eyni ərazini, sonra digər bölgələri göstərir.
- Sponsorlu təklif nişansız qarışmır və şəxsi reytinqi dəyişmir.
- Qiymətin yanında son yenilənmə vaxtı görünür.
- Mənfi miqdar və mənfi ödəniş saxlanmır.
- Hesabatdakı maya dəyəri mənbə sətirlərin cəmi ilə üst-üstə düşür.

### 21.2. Risklər

- Avansın və anbar alışının xərcə ikinci dəfə yazılması mənfəəti səhv göstərər.
- Sərbəst mətnli material və peşə adları kataloqu yararsız edər.
- İşçi telefonu təkrar olanda maaş və təhvil parçalanar.
- Mağaza köhnə qiyməti yeniləməsə, müqayisə aldadıcı olar.
- Reklam üzvi sıraya qarışsa, istifadəçi etibarı düşər.
- Bütün mərhələləri ilk buraxılışa yığmaq nüvəni gecikdirər.
- Maaş qaydası əmək qanunvericiliyi ilə ayrıca yoxlanmalıdır. Bu sənəd mühasibat uçotu məntiqidir, hüquqi əmək müqaviləsi deyil.
- Şəxsi məlumat və müştəri ünvanı üçün giriş məhdudiyyəti pozularsa, hesabların ayrılması yetərli sayılmır.

### 21.3. Uğur göstəriciləri

- Aktiv ustanın həftədə gündəlik iş daxil etmə faizi.
- Layihə bağlananda maya dəyəri və mənfəətin dolu olması.
- Anbar qalığının sayımla uyğunluğu.
- Təhvilin işçi tərəfindən təsdiq faizi və vaxtı keçmiş qaytarma sayı.
- Maaş dövrünün əl ilə yenidən hesablanma sayı. Az olmalıdır.
- Ehtiyac siyahısından alışa və inventara keçən sətirlərin payı.
- Paket yüksəldən istifadəçidə məlumat itkisi şikayətinin sıfır olması.

---

## 22. Növbəti addımlar və açıq qərarlar

| Addım | İş | Nəticə |
| --- | --- | --- |
| 1 | Bu sənədi oxuyub düzəlişləri qeyd etmək. | Təsdiqlənmiş əhatə. |
| 2 | Açıq qərarları bağlamaq. | MVP sərhədi. |
| 3 | Bir usta və bir briqadanın real layihə, xərc və alət nümunəsini toplamaq. | Sınaq məlumatı. |
| 4 | 1-ci mərhələ ekranlarını çəkmək. | Prototip. |
| 5 | SQL açarlarını və maaş-anbar testlərini yazmaq. | Texniki layihə. |
| 6 | 1-ci mərhələni yığıb bir ustada işlətmək. | Pilot. |

### Açıq qərarlar

- Free, Usta Pro və Briqada limitlərinin dəqiq rəqəmləri.
- Aylıq maaşda icazəli və xəstə günün ödənilməsi. Susmaya görə ödənilmir.
- Kiçik alətin alışda xərc, yoxsa anbar ehtiyatı sayılması və aktiv həddinin məbləği.
- Anbar çıxış qiyməti: orta alış, yoxsa son alış. Təklif orta alışdır.
- Köhnə qiymət neçə gündən sonra «köhnəlmiş» sayılsın. Təklif 14 gündür.
- İlk buraxılışın dili yalnız Azərbaycan dilidir. Rus və ingilis dili sonradır.
- İlk pilot peşələr: təmir-tikinti üzrə bir neçə peşə seçilməlidir, kataloq boş açılmamalıdır.
- Müştəri sifarişində ödəniş platformadan keçəcək, yoxsa yalnız əlaqə olacaq. Bu, 4-cü mərhələ qərarıdır.

### Yekun prinsip

MasterPro-nun dəyəri ekran sayında deyil. Layihə, gündəlik iş, maaş, anbar, alət və alış eyni yazını bölüşəndə usta həm bu günkü işini, həm layihənin real mənfəətini görür.

Fərdi usta bu sistemdə başlayır. Briqadası olanda həmin hesabda işçi və təhvil açılır. Şirkətə keçəndə köhnə layihələr silinmir, idarəetmə genişlənir.
