# React Native Todo List Starterkit

[English](README.md) · **Türkçe**

2016 Mayıs'ında React Native 0.25'i öğrenirken yazdığım küçük bir iOS yapılacaklar listesi uygulaması.

> **Durum:** Arşivlendi. 2016 tarihli öğrenme projesi; kayıt için duruyor, artık geliştirilmiyor.

Adı "starter kit" olsa da kod, ekleme, düzenleme ve silme ekranları olan tek bir yapılacaklar
uygulaması. `NavigatorIOS`, `ListView` ve `tcomb-form-native` form kütüphanesiyle yazıldı; arayüz
metinleri Türkçe. Maddeler ilk ekranın component state'inde tutuluyor, uygulama yeniden
yüklenince kayboluyor.

## Özellikler
- Üç örnek maddeyle açılan liste ekranı (`ListView`); yapılmış maddeler gri ve üstü çizili görünür.
- "Yeni Liste Oluştur" ekranı: metin alanı ve "Yapıldı mı?" anahtarı.
- Bir maddeye dokununca dolu formla düzenleme ekranı açılır.
- Bir maddeye uzun basınca "Düzenle" ve "Sil" seçenekli uyarı penceresi çıkar.
- Yalnız iOS: `index.android.js` hâlâ React Native şablonu.

## Kullanılan teknolojiler
- React Native 0.25 (`^0.25.1`), React 0.14 (`^0.14.8`)
- `NavigatorIOS`, `ListView`
- `tcomb-form-native` (kodda kullanılıyor ama `package.json`'da yok, aşağıya bak)

## Proje yapısı
```text
index.ios.js              # giriş: ilk ekranı Main olan NavigatorIOS
index.android.js          # dokunulmamış React Native şablonu
app/
├── style.js              # ortak StyleSheet
└── Components/
    ├── Main.js           # liste ekranı: maddeleri state'te tutar, ekle / düzenle / sil
    ├── ListItem.js       # ListView satırları: dokun = düzenle, uzun bas = düzenle / sil penceresi
    ├── NewList.js        # yeni madde formu
    ├── ListDetail.js     # düzenleme formu
    ├── MainPage.js       # kullanılmayan navigasyon denemesi
    └── PageOne.js        # kullanılmayan navigasyon denemesi
```

## Yerelde çalıştırma
```bash
npm install
react-native run-ios
```

`app/Components/NewList.js` ve `app/Components/ListDetail.js` `tcomb-form-native` paketini de
kullanıyor; bu paket `package.json`'da olmadığı için ayrıca kurman gerekir.

> 2016'da React Native 0.25 (React 0.14) için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## İlgili projeler
- [rn-acs](https://github.com/furkancelik/rn-acs) — Action – Components – Store yapısını deneyen React Native 0.35 örneği (2016)
- [TotoListApp](https://github.com/furkancelik/TotoListApp) — MobX store'larıyla `ListView` ve `FlatList` karşılaştırması, sayfalama (2017)
- [react-native-map-clustering-example](https://github.com/furkancelik/react-native-map-clustering-example) — react-native-maps ve supercluster ile harita işaretçisi kümeleme (2017)
- [react-native-email-tag-input](https://github.com/furkancelik/react-native-email-tag-input) — etiket görünümlü React Native e-posta girişi (2024)
