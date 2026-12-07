---
source:
  - lidra/docs/GIZLILIK.md
  - lidra/Uygulama/Sources/Lidra/YapayZekaIzni.swift
  - lidra/Uygulama/Kaynaklar/PrivacyInfo.xcprivacy
layout: default
lang: tr
title: Lidra gizlilik politikası
alt_url: /en/lidra/privacy/
permalink: /tr/lidra/gizlilik/
description: Lidra ölçümleri, isteğe bağlı yapay zekâ özellikleri, kredi, çökme raporları, duyurular ve destek iletişimi hakkında gizlilik bilgileri.
---
# Lidra gizlilik politikası

Son güncelleme: 7 Aralık 2026.

Lidra, ölçümlerinizi telefonunuzda yapar. Hesap açmanız gerekmez, reklam ve izleme yoktur.

## Telefonunuzda kalanlar

Kamera ve LiDAR görüntüsü, ölçümler, oda taramaları, kayıtlarınız ve kayıtlara eklenen küçük fotoğraflar yalnız telefonunuzda işlenir ve saklanır. Uygulamayı silince bu veriler de silinir. Kayıtları ve fotoğrafları uygulamanın içinden de silebilirsiniz.

## İzinler

- Kamera: nesneleri, kişileri ve odayı ölçmek için. Lidra mikrofon, konum, kişiler veya fotoğraf arşivi izni istemez.
- Bildirimler (isteğe bağlı): yalnız Ayarlar'da "Duyuruları al" anahtarını açarsanız sorulur.
İzni Ayarlar'dan istediğiniz zaman kapatabilirsiniz; kamera dışında hiçbir izin ölçüm için gerekmez.

## Yapay zekâ özellikleri (isteğe bağlı)

Yalnız bir yapay zekâ özelliğini kendiniz başlattığınızda (örneğin "Ne var, ölç" ya da "Aradığım yok, ara"), o anki tek kamera karesi ve isteğiniz Lidra sunucusu üzerinden Google Gemini'ye gönderilir. Oda taramasında fotoğraflar (en çok yedi kare) yalnız Ayarlar'daki "Oda fotoğraflarını yapay zekâya gönder" anahtarını açtıysanız gönderilir; bu anahtar varsayılan olarak kapalıdır. Ölçüleriniz ve kayıtlarınız gönderilmez. Gönderilen görüntüleri Lidra saklamaz; Google, ücretli Gemini hizmetinin şartlarına göre bunları model eğitiminde kullanmaz, yalnız kötüye kullanımı önlemek için sınırlı bir süre tutabilir. Mezura ve oda ölçümü internetsiz çalışır.

## İzin ve geri alma

Yapay zekâya hiçbir şey, siz ilk kez bir yapay zekâ özelliğini başlattığınızda gösterilen "Yapay Zekâ İzni" ekranında "İzin Ver" demeden gönderilmez. "Şimdi Değil" derseniz hiçbir şey gönderilmez; ölçüm çalışmaya devam eder. İzni Ayarlar'daki Yapay Zekâ bölümünden istediğiniz zaman geri alabilirsiniz; geri alınca oda fotoğrafı gönderimi de kapanır.

## Duyurular

"Duyuruları al" anahtarını açarsanız, size uygulama haberleri ve kullanım ipuçları gönderebilmemiz için telefonunuza Apple ve Google Firebase tarafından bir bildirim kimliği verilir. Bu kimlik adınızla, e-postanızla veya ölçümlerinizle ilişkilendirilmez. Anahtarı kapatınca kimlik silinir ve duyuru gelmez.

## Satın almalar ve kredi

Ödemeler Apple üzerinden yapılır; kart bilgilerinizi görmeyiz. Yapay zekâ kredi bakiyeniz, adınız veya e-postanız olmadan, telefonda üretilen rastgele bir kimlikle sunucumuzda tutulur. Bu kimlik yalnız kredi bakiyesi ve Apple işlem numarası için kullanılır. Kimliğin gizli parçası yalnız bu telefonun Anahtar Zinciri'nde durur; bu yüzden krediler başka telefona taşınmaz. Sunucuya gelen isteklerin gerçek Lidra uygulamasından geldiğini doğrulamak için Apple App Attest ve Google Firebase App Check kullanılır; bunlar sizi tanımlayan bilgi göndermez. Geliştiriciye destek (bağış) satın almaları yalnız Apple'da kayıtlıdır; sunucumuza bilgi gitmez.

## Çökme raporları

Uygulama çökerse, hatayı bulabilmemiz için çökme anındaki teknik bilgi (uygulama sürümü, telefon modeli, iOS sürümü, hatanın kod içindeki yeri) Google Firebase Crashlytics ile gönderilir. Bu bilgi adınızla, hesabınızla veya ölçümlerinizle ilişkilendirilmez ve izleme için kullanılmaz. Ayarlar'daki "Çökme raporlarını gönder" anahtarıyla kapatabilirsiniz.

## Saklama ve silme

Telefondaki veriler uygulamayı silince silinir. Sunucudaki kredi kaydı (rastgele kimlik, bakiye, Apple işlem numaraları) kredileriniz kullanılabilsin diye saklanır; geri bildirim mesajları uygulamayı düzeltmek için saklanır. Sunucudaki kayıtlarınızın silinmesini istiyorsanız bize yazın; silinince kalan kredileriniz de silinir.

## Geri bildirim (isteğe bağlı)

Ayarlar'daki "Sorun bildir ya da öneri gönder" ile yazdığınız mesaj; uygulama sürümü, dil, telefon modeli ve VoiceOver'ın açık olup olmadığıyla birlikte sunucumuza gönderilir. Mesajı sınıflandırıp kısaca özetlemek için Google Gemini'ye iletilir; geri bildirim ekranında bu yazılıdır. Adınız, e-postanız veya kredi hesabınız eklenmez; mesaja kişisel bilgi yazmamanızı öneririz.

## Paylaşmadıklarımız

Verilerinizi satmayız, reklam için kullanmayız, üçüncü taraf izleme veya analiz aracı kullanmayız.

## Çocuklar

Lidra çocuklara yönelik değildir ve çocuklardan bilerek kişisel veri toplamaz. Yapay zekâ özellikleri (Google Gemini) yalnız 18 yaş ve üzeri kullanıcılar içindir; Google'ın hizmet koşulları bunu şart koşar. Mezura ve oda taraması telefondan veri göndermez.

## Değişiklikler

Bu politika değişirse güncel hâli bu sayfada, yeni tarihiyle yayımlanır.

## İletişim

Sorularınız ve silme istekleriniz için [Forali desteğine e-posta gönderin](mailto:support@forali.app). [Lidra destek](/tr/lidra/destek/).
