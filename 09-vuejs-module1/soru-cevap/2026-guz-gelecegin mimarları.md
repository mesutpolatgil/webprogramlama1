# Soru-Cevap: Vue.js Modules

**Takım adı:** Geleceğin Mimarları\
**Ders:** Web Programlama I\
**Modül:** 09 -- Vue.js Modules (1. Takım)\
**Sorumlu:** Yunus Sezgi (@yunus-sezgi34)

## Konular

**Kurulum, Modern SPA ve Temeller:** - Quick Start & Creating a Vue
Application (Kurulum ve Uygulama Oluşturma) - Template Syntax (Şablon
Sözdizimi) - Components Basics (Bileşenlere Giriş)

## Yasal Uyarı

Bu içerik, SCÜ Şarkışla UBYO Web Programlama I dersi kapsamında tamamen
eğitim amaçlı hazırlanmıştır. Orijinal dokümantasyon kaynakları (MDN Web
Docs vb.) kendi orijinal lisanslarına (CC BY-SA) tabidir. Bu çalışmanın
hiçbir ticari amacı yoktur.

# Bölüm 1: Sorular ve Cevaplar

## Soru 1 -- Quick Start & Creating a Vue Application

**Soru:** Vue.js ile yeni bir proje oluştururken `npm create vue@latest`
komutu ne işe yarar? Proje oluşturulduktan sonra uygulamayı çalıştırmak
için hangi komutlar kullanılır?

**Cevap:**

`npm create vue@latest` komutu, Vue.js'in resmî proje oluşturma aracı
olan create-vue aracını başlatır ve yeni bir proje oluşturulmasını
sağlar.

Proje oluşturulduktan sonra:

-   `npm install`: Projenin ihtiyaç duyduğu paketleri yükler.
-   `npm run dev`: Geliştirme sunucusunu başlatır ve uygulamayı
    çalıştırır.

## Soru 2 -- Modern SPA

**Soru:** SPA mimarisinde sayfanın tamamı yeniden yüklenmeden içerikler
nasıl güncellenir? Vue.js bu konuda nasıl kolaylık sağlar?

**Cevap:**

SPA mimarisinde yalnızca değişmesi gereken içerikler güncellenir.
Vue.js, reaktif veri sistemi sayesinde veriler değiştiğinde ilgili
arayüz bölümlerini otomatik olarak günceller. Böylece sayfanın tamamını
yeniden yüklemeye gerek kalmaz.

## Soru 3 -- Template Syntax

**Soru:** Aşağıdaki Vue.js kodunda ekranda hangi yazı görüntülenir? Çift
süslü parantezlerin (`{{ }}`) görevi nedir?

``` vue
<script setup>
const message = 'Merhaba Vue.js'
</script>

<template>
  <h1>{{ message }}</h1>
</template>
```

**Cevap:**

Ekranda **Merhaba Vue.js** yazısı görüntülenir. `{{ }}` işaretleri,
JavaScript değişkenlerinin değerlerini HTML şablonunda metin olarak
göstermek için kullanılır.

## Soru 4 -- Components Basics

**Soru:** Vue.js'te Component (bileşen) nedir? Bir web uygulamasında
bileşen kullanmanın sağladığı avantajlar nelerdir?

**Cevap:**

Component, web sayfasını daha küçük ve bağımsız parçalara ayırmamızı
sağlayan yapılardır.

**Avantajları:**

-   Kod tekrarını azaltır.
-   Aynı bileşenin farklı yerlerde kullanılmasını sağlar.
-   Projenin daha düzenli olmasını sağlar.
-   Güncelleme ve bakım işlemlerini kolaylaştırır.

## Soru 5 -- Components Basics

**Soru:** Aşağıdaki kodda `UserCard` bileşeni nasıl projeye aktarılmış
ve nerede kullanılmıştır?

``` vue
<script setup>
import UserCard from './UserCard.vue'
</script>

<template>
  <UserCard />
</template>
```

**Cevap:**

`import` komutuyla UserCard bileşeni projeye aktarılmıştır. Daha sonra
`<template>` içerisinde `<UserCard />` etiketiyle kullanılmıştır.
`<script setup>` kullanıldığı için bileşenin ayrıca kaydedilmesine gerek
yoktur.
