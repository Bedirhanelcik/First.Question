# First Question

[English](README.md) · **Türkçe**

Yapay zekânın 1950'den bugüne nasıl geldiğini anlatan kısa bir film ve etkileşimli bir site. İkisi de tarayıcıda canlı çalışıyor, Türkçe ve İngilizce.

![Filmin kapanış sahnesi: "Can machines think?" yazısı ve camdan bir soru işareti](docs/cover.jpg)

Alan Turing 1950'de makinelerin düşünüp düşünemeyeceğini sordu. Ben de bu sorudan sonra olanları önce izleyebileceğin, sonra kendi elinle deneyebileceğin bir şekilde anlatmak istedim. Proje iki parçadan oluşuyor:

1. **Film.** Üç buçuk dakika, anlatımlı ve özgün müzikli. Video dosyası değil: her sahne WebGL ile gerçek zamanlı çiziliyor, fotoğraflar ve modeller parçacıklara ayrılıp bir sonraki sahneye dönüşüyor.
2. **Site.** Film bitince kamera doğrudan siteye geçiyor. Aynı yıllar burada daha ayrıntılı ve denenebilir küçük demolarla anlatılıyor.

> Bu bir tanıtım reposu. Projeyi ekran görüntüleri ve notlarla anlatıyor, kaynak kod kapalı.

## Film

| | |
|---|---|
| ![1950, Bombe](docs/film-1950.jpg) | ![1974, yapay zekâ kışı](docs/film-1974.jpg) |
| ![1986, geri yayılım](docs/film-1986.jpg) | ![1997, Deep Blue - Kasparov](docs/film-1997.jpg) |
| ![2017, Transformer](docs/film-2017.jpg) | ![2020, AlphaFold](docs/film-2020.jpg) |

Turing, Dartmouth, Perceptron ve ELIZA ile başlıyor; yapay zekâ kışları, geri yayılım, Deep Blue, AlexNet, AlphaGo, Transformer ve AlphaFold'dan geçip dil modellerine, RAG'e, akıl yürüten modellere ve ajanlara geliyor.

| Tuş | İşlev |
|---|---|
| `Boşluk` | Oynat / duraklat |
| `←` `→` | 5 saniye geri / ileri |
| `Esc` | Siteye geç |

Alttaki çubuktan sahneler arasında atlayabilir, film sürerken dili değiştirebilirsin.

## Neleri deneyebilirsin

| Demo | Ne yapıyor | Arkasında ne var |
|---|---|---|
| **Geri yayılım** | Bir ağa XOR'u öğretip hatanın düşüşünü izliyorsun | Tarayıcında eğitilen, dört gizli nöronlu gerçek bir ağ |
| **Deep Blue - Kasparov** | 1997'deki altıncı oyunu 3B tahtada oynatıyorsun | Gerçek hamleler |
| **AlphaGo - Lee Sedol** | İkinci oyunu 37. hamleye kadar adım adım izliyorsun | Gerçek hamleler |
| **ELIZA** | 1966'daki programın küçük bir benzeriyle yazışıyorsun | On kadar kalıp kuralı, yapay zekâ modeli yok |
| **Dikkat** | Bir kelime seçip hangi kelimelere baktığını görüyorsun | Fikri anlatmak için elle verilmiş ağırlıklar |
| **Sıradaki kelime** | Cümle kurup sıcaklığı değiştiriyorsun | Örnek puanlar, gerçek softmax ve örnekleme |
| **RAG** | Aynı soruyu belgeli ve belgesiz soruyorsun | Üç kurgusal belgede kelime eşleştirme |
| **Ajan** | Bir ajanın planını, hatasını ve düzeltmesini izliyorsun | Önceden yazılmış bir örnek |

| | |
|---|---|
| ![XOR öğrenen küçük ağ](docs/site-backprop.jpg) | ![Deep Blue - Kasparov oyunu](docs/site-chess.jpg) |
| ![RAG demosu](docs/site-rag.jpg) | ![Ajan demosu ve METR kuleleri](docs/site-agents.jpg) |

## Nasıl çalışıyor

Düz HTML, CSS ve JavaScript. 3B için [three.js](https://threejs.org) r170, yumuşak kaydırma için [Lenis](https://github.com/darkroomengineering/lenis) kullanılıyor.

- **Sahneleri tek bir parçacık sistemi bağlıyor.** Her sahne gerçek bir yüzeyden ve ondan örneklenen noktalardan oluşuyor; masaüstünde 190.000 noktaya kadar. Geçişte yüzey shader içinde çözülürken noktalar bir sonraki şekle akıyor.
- **Film anlatımı takip ediyor.** Her dilin kendi zamanlaması var, görüntü iki dilde de sesle birlikte ilerliyor.
- **Kalite bilgisayara göre ayarlanıyor.** Sayfa açılışta birkaç gerçek sahneyi ölçüp dört kalite kademesinden birini seçiyor. Oynatma takılırsa bir kademe iniyor.
- **Görüntü efektleri projeye özel.** Alan derinliği, ışık parlaması, film greni ve bozulma efekti GLSL ile yazıldı.
- **Her şey yerelden geliyor.** Kütüphaneler, yazı tipleri, sesler ve modeller projenin içinde. Content Security Policy sayesinde sayfa dışarıdan hiçbir şey yüklemiyor.
- **Kısıtlı ortamda da çalışıyor.** WebGL olmadan metinler ve demolar açılıyor, `prefers-reduced-motion` ayarına uyuluyor.

## Kaynaklar

Bilgilerin dayandığı makaleler sitenin en altında bağlantılı. Fotoğraf, model, enstrüman ve seslerin sahipleri ile lisansları [İngilizce README'de](README.md#sources-and-credits) listeli; her biri kendi lisansına tabi.

## İletişim

**Bedirhan Elçik** tarafından yapıldı. [LinkedIn](https://www.linkedin.com/in/bedirhanelcik/) · [bedrhanelck@outlook.com](mailto:bedrhanelck@outlook.com)
