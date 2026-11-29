<div align="center">

<img src="assets/readme/hero-tr.svg" width="100%" alt="Aracım Cepte — aracını tek yerde yönet: yakıt, bakım, masraf, hatırlatıcı ve belgeler">

<a href="README.md"><img src="https://img.shields.io/badge/T%C3%BCrk%C3%A7e-aktif-35D0C5?style=for-the-badge&labelColor=0B2236" alt="Türkçe (aktif)"></a>&nbsp;<a href="README.en.md"><img src="https://img.shields.io/badge/English-switch-72CBEA?style=for-the-badge&labelColor=0B2236" alt="Switch to English"></a>&nbsp;<a href="https://play.google.com/store/apps/details?id=com.hilalaltunay.aracimcepte"><img src="https://img.shields.io/badge/Google_Play-%C4%B0ndir-2FAFEA?style=for-the-badge&logo=googleplay&logoColor=white&labelColor=0B2236" alt="Google Play'den indir"></a>

![Expo](https://img.shields.io/badge/Expo-SDK_57-72CBEA?style=flat-square&logo=expo&logoColor=72CBEA&labelColor=10283B) ![React Native](https://img.shields.io/badge/React_Native-0.86-35D0C5?style=flat-square&logo=react&logoColor=35D0C5&labelColor=10283B) ![React](https://img.shields.io/badge/React-19-72CBEA?style=flat-square&logo=react&logoColor=72CBEA&labelColor=10283B) ![TypeScript](https://img.shields.io/badge/TypeScript-strict-2FAFEA?style=flat-square&logo=typescript&logoColor=2FAFEA&labelColor=10283B) ![Supabase](https://img.shields.io/badge/Supabase-Auth_%C2%B7_Postgres_%C2%B7_RLS-9EE6C9?style=flat-square&logo=supabase&logoColor=9EE6C9&labelColor=10283B) ![Zustand](https://img.shields.io/badge/Zustand-state-F6D58E?style=flat-square&labelColor=10283B) ![Vitest](https://img.shields.io/badge/Vitest-test-C9B5F7?style=flat-square&logo=vitest&logoColor=C9B5F7&labelColor=10283B) ![Android](https://img.shields.io/badge/Android-%C3%B6ncelikli-35D0C5?style=flat-square&logo=android&logoColor=35D0C5&labelColor=10283B)

</div>

<br>

## 🚗 Aracım Cepte nedir?

Aracım Cepte; Türkiye’deki araç sahiplerinin yakıt, bakım, diğer masraf, hatırlatıcı,
gövde durumu, ekspertiz, not ve belgelerini tek araç odaklı bir arayüzde yönetmesini sağlayan
Expo tabanlı mobil MVP’dir. Veri modeli ve repository katmanı birden fazla aracı destekleyecek
şekilde tasarlanmıştır.

> [!NOTE]
> **Google Play'de yayında.** Mağaza açıklamasından: Aracım Cepte, aracınızla ilgili önemli bilgileri düzenli ve güvenli bir şekilde takip etmenizi sağlayan araç yönetim uygulamasıdır. Şu anda ücretsizdir ve reklam içermez.

<div align="center">

| 📱 Ürün | 💻 Geliştir | 🧭 Mimari |
| :---: | :---: | :---: |
| [Ekranlar](#-ekranlar) · [Özellikler](#-özellikler) | [Kurulum](#-kurulum) · [Supabase](#-supabase-kurulumu) | [Mimari özeti](#-mimari-özeti) |
| [Güvenlik ve gizlilik](#-güvenlik-ve-gizlilik) | [Komutlar](#-geliştirme-komutları) · [Expo Go](#-expo-go-önizleme) · [Web](#-web-önizleme) | [QA ve release](#-prompt-3-qa-ve-release-kontrolleri) · [Sorun giderme](#-sorun-giderme) |

</div>

## 📱 Ekranlar

<table>
  <tr>
    <td width="25%"><img src="assets/readme/screenshots/01-tek-yerde-yonet.webp" alt="Aracını tek yerde yönet"></td>
    <td width="25%"><img src="assets/readme/screenshots/02-gecmis-ve-giderler.webp" alt="Geçmişi ve giderleri takip et"></td>
    <td width="25%"><img src="assets/readme/screenshots/03-araci-tanimla.webp" alt="Aracını kolayca tanımla"></td>
    <td width="25%"><img src="assets/readme/screenshots/04-arac-dosyasi.webp" alt="Araç dosyan her zaman hazır"></td>
  </tr>
  <tr>
    <td width="25%"><img src="assets/readme/screenshots/05-govde-durumu.webp" alt="Gövde durumunu görsel olarak kaydet"></td>
    <td width="25%"><img src="assets/readme/screenshots/06-hatirlaticilar.webp" alt="Hatırlatıcılarla tarihleri kaçırma"></td>
    <td width="25%"><img src="assets/readme/screenshots/07-ekspertiz-ve-belgeler.webp" alt="Ekspertiz ve belgeler elinin altında"></td>
    <td width="25%"><img src="assets/readme/screenshots/08-veriler-ve-ayarlar.webp" alt="Verilerin ve ayarların kontrolü sende"></td>
  </tr>
</table>

<sub>Ekran görselleri uygulamanın <a href="https://play.google.com/store/apps/details?id=com.hilalaltunay.aracimcepte">Google Play sayfasındaki</a> tanıtım görselleridir. En üstteki telefon ise animasyonlu bir çizimdir; içindeki plaka, kilometre ve tutarlar örnektir.</sub>

## ✨ Özellikler

<img src="assets/readme/features-tr.svg" width="100%" alt="Özellikler: yakıt-bakım-masraf kaydı, aylık rapor ve maliyet/km, hatırlatıcılar, belgeler, gövde durumu ve ekspertiz, araç geçmişi ve notlar">

## 🧰 Teknoloji

- Expo SDK 57, React Native 0.86, React 19 ve strict TypeScript
- Expo Router
- Supabase Auth, Postgres, RLS ve özel Storage bucket
- Zustand ve AsyncStorage
- React Native StyleSheet, SVG ve Linear Gradient
- Expo Notifications, Image Picker ve Document Picker
- Vitest ve Expo ESLint

## 📋 Ön koşullar

- Node.js 20 veya üzeri (bu proje Node.js 24 ile doğrulandı)
- npm
- Fiziksel önizleme için güncel Expo Go
- Yerel Supabase için çalışan Docker Desktop
- Uzak kullanım için bir Supabase projesi

## 📦 Kurulum

```powershell
npm install
Copy-Item .env.example .env
```

`.env` içinde yalnızca mobil istemcide kullanılabilen proje değerlerini girin:

```dotenv
EXPO_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_OR_LEGACY_ANON_KEY
```

> [!CAUTION]
> `service_role`, secret key veya veritabanı parolasını mobil uygulamaya eklemeyin.

## 🟢 Supabase kurulumu

**Yerel geliştirme**

```powershell
npx supabase start
npx supabase db reset
npx supabase gen types typescript --local > src/data/supabase/database.types.ts
```

**Uzak proje**

```powershell
npx supabase login
npx supabase link --project-ref YOUR_PROJECT_REF
npx supabase db push
```

Tarayıcı girişi tamamlandıktan sonra `.env` değerlerini Dashboard’daki **Connect** ekranından
alın. Mobil uygulamada yayınlanabilir key veya eski anon key kullanılabilir; secret/service-role
key kullanılamaz.

## 💻 Geliştirme komutları

```powershell
npm run start:clear
npm run android
npm run web
npm run typecheck
npm run lint
npm test
npx expo-doctor
```

## 📲 Expo Go önizleme

1. Bilgisayar ve telefonun aynı Wi-Fi ağında olduğundan emin olun.
2. Proje kökünde `npm run start:clear` çalıştırın.
3. Android telefona Expo Go kurun ve terminalde görünen QR kodu Expo Go ile tarayın.
4. LAN erişimi engellenirse `npx expo start --tunnel` kullanın.

Yerel bildirimler Expo Go’da çalışır. Uzaktan push bildirimi bu MVP’nin kapsamında değildir.

## 🌐 Web önizleme

```powershell
npm run web
```

> [!TIP]
> Web önizleme hızlı görsel kontrol içindir. Sistem bildirimleri, dosya açma davranışları,
> fotoğraf izinleri ve yerel cihaz entegrasyonları tarayıcıya göre farklılık gösterebilir; son
> inceleme fiziksel Android cihazda yapılmalıdır.

## 🧪 Prompt 3 QA ve release kontrolleri

<details>
<summary><b>Komutları ve ilgili belgeleri göster</b></summary>

<br>

```powershell
npm run test:coverage
npm run qa:remote:probe
npx supabase db query --linked --file supabase/tests/rls_negative.sql
npx expo export --platform web --output-dir .qa-export/web --clear
npx expo export --platform android --output-dir .qa-export/android --clear
```

Deterministik fixture ve authenticated remote CRUD komutları için
[QA seed belgesi](docs/qa-seed.md), parola dönüş URL’leri için
[Supabase Auth redirect belgesi](docs/supabase-auth-redirects.md), sayısal kurallar için
[hesaplama spesifikasyonu](docs/calculation-specification.md), manuel test için
[kabul listesi](docs/manual-acceptance-test.md) ve kalan riskler için
[release-readiness raporu](docs/release-readiness.md) kullanılmalıdır.

</details>

## 🧭 Mimari özeti

<img src="assets/readme/architecture-tr.svg" width="100%" alt="Mimari: src/app ekranları → src/store Zustand → src/domain AppRepository → src/data SupabaseAppRepository → Supabase Auth, Postgres + RLS, özel Storage">

Rota dosyaları `src/app` altında yalnızca ekran kompozisyonu yapar. Domain modelleri
`src/domain`, Supabase ve mapper’lar `src/data`, özellik mantığı `src/features`, ortak UI ve saf
hesaplamalar `src/shared`, oturum dışı istemci durumu `src/store` altındadır. Ayrıntılar için
[mimari belgesi](docs/architecture.md) ve [veritabanı belgesi](docs/database.md) dosyalarına bakın.

## 🔐 Güvenlik ve gizlilik

| Katman | Nasıl korunuyor |
| --- | --- |
| Veri erişimi | Kullanıcı kapsamlı **RLS**; sorgular owner / vehicle kapsamında |
| Belgeler | **Özel Storage bucket** ve süreli **imzalı URL** |
| Anahtarlar | Mobil istemcide yalnızca yayınlanabilir / anon key; `service_role` asla |
| Yerel depolama | AsyncStorage yalnızca oturum ve hassas olmayan tercihler için |
| Mağaza beyanı | Üçüncü taraflarla veri paylaşımı yok · aktarımda şifreleme · veri silme talep edilebilir |

Yasal metinler: [Gizlilik politikası](docs/legal/gizlilik-politikasi.md) · [KVKK aydınlatma metni](docs/legal/kvkk-aydinlatma-metni.md) · [KVKK başvurusu ve hesap silme](docs/legal/kvkk-basvuru-ve-hesap-silme.md) · [Saklama ve silme politikası](docs/legal/saklama-ve-silme-politikasi.md)

## 🧯 Sorun giderme

<details>
<summary><b>Sık karşılaşılan durumlar</b></summary>

<br>

- “Supabase bağlantısı henüz yapılandırılmadı”: `.env` dosyasını oluşturup Expo sunucusunu
  yeniden başlatın.
- Docker pipe/motor hatası: Docker Desktop’ı açın ve `docker version` komutunda Server sürümü
  görünene kadar bekleyin.
- Ağ hatası: telefon ve bilgisayarı aynı ağa alın veya Expo tunnel kullanın.
- Bildirim reddedildi: cihazın uygulama ayarlarından izni açın.
- Metro önbelleği: `npm run start:clear`.

</details>

<sub>Android paket adı ve iOS bundle identifier `com.hilalaltunay.aracimcepte` olarak ayarlandı.
Mağaza kaydından önce bu kimliğin küresel benzersizliği doğrulanmalıdır.</sub>

<br>

<img src="assets/readme/footer.svg" width="100%" alt="">

<div align="center"><sub><a href="#">↑ Başa dön</a> · <a href="README.en.md">English</a> · <a href="https://play.google.com/store/apps/details?id=com.hilalaltunay.aracimcepte">Google Play</a></sub></div>
