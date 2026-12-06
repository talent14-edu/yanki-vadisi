# Yankı Vadisi · AI-LA 3D bilgi macerası

Bir fırtına gecesi Yankı Vadisi'nin feneri söndü. Fenerin altı ışık kristali, kumsaldan fener tepesine uzanan
patika boyunca duran tilki bekçilere emanet. Oyuncu, tilki arkadaşı **Kıvılcım** ile yürür. Her bekçi bir soru
sorar: doğru cevap kristali parlatır ve yolu açar. Kristaller fenere taşınınca vadi yeniden aydınlanır.

| # | Durak | Açılınca |
|---|-------|----------|
| 1 | İskele Kapısı | demir kapı açılır |
| 2 | Dere Köprüsü | köprü dereden yükselir |
| 3 | Rüzgâr Değirmeni | kanatlar dönmeye başlar |
| 4 | Kamp Ateşi | ateş yanar |
| 5 | Taş Kemer | taş kapı yere gömülür |
| 6 | Yankı Feneri | fener yanar, gökkuşağı ve havai fişek |

Çözülen her durakla hava fırtınadan açık havaya döner: yağmur azalır, sis incelir, gün ışığı gelir.
Yan cep yollarında üç sandık var. Her biri bir ipucu parşömeni verir. İpucu bir yanlış şıkkı eler ve `i` metnini gösterir.
Yanlış cevapta doğru cevap ve açıklama gösterilir. Oyuncu sönük bir kristal alır ama yol yine açılır.
Yıldızlar: 6 ilk deneme doğru 3★, 4–5 doğru 2★, daha azı 1★.

İki mod var:
- **Tek oyuncu:** yumuşak bir süre sayacı, yıldızlar ve tarayıcıda rekor tutulur (try/catch içinde).
- **Sınıfla Oyna:** projeksiyon için büyük yazı, süre sayacı yok, "Sınıf karar versin!" notu.

## Kullanım (ince HTML)

AI aracının çıktısı yalnızca şudur. Kod, model ve sesler bu depodan gelir.

```html
<!DOCTYPE html><html lang="tr"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"></head><body><script type="application/json" id="oyun">{ ...veri... }</script><script src="https://talent14-edu.github.io/yanki-vadisi/boot.js"></script></body></html>
```

`sandbox="allow-scripts"` (origin null) içinde çalışır. alert, confirm, prompt, fullscreen ya da pointer-lock kullanmaz.
Kontroller fare veya dokunmatik sürükleme, WASD veya ok tuşları ve mobil joystick ile çalışır.

## Veri şeması

```json
{
  "baslik": "Konu adı (≤70)",
  "dil": "tr | en",
  "hikaye": "isteğe bağlı giriş (≤360)",
  "sorular": [
    { "s": "Soru (≤220)", "c": ["A", "B", "C", "D"], "d": 0, "a": "Kısa açıklama (≤260)", "i": "İpucu (≤160, isteğe bağlı)" }
  ],
  "final": "isteğe bağlı kapanış cümlesi (≤220)"
}
```

- 6 soru beklenir. `questions` anahtarı da kabul edilir.
- En az 3 geçerli soru yoksa yerleşik "Su Döngüsü" örneği oynatılır. 3–5 soru gelirse eksik duraklar ilk sorularla doldurulur.
- `d` doğru şıkkın 0'dan başlayan sırasıdır.

## Dosyalar

| Dosya | İçerik |
|-------|--------|
| `boot.js` | kacis-odasi ile aynı yükleyici |
| `index.html` | motor (three.js r160, importmap, jsdelivr) |
| `assets/dunya.glb` | Draco sıkıştırmalı statik dünya: 4×4 parça, köşe renkleri, `_sway` rüzgâr niteliği |
| `assets/parcalar.glb` | kristal ve sandık |
| `assets/kasif.glb` | kaşif karakter (animasyonlu) |
| `assets/tilki.glb` | tilki karakter (animasyonlu) |
| `assets/world.json` | yükseklik, yol ve t ızgarası, duraklar, kapılar, platformlar, ışıklar |
| `assets/ses/` | Mixkit sesleri, yüksekliği eşitlenmiş |
| `assets/krediler.json` | model ve ses lisansları |

Test kancaları (`window.__oyun`, `?fps=1`, `?kamera=sahne`, `?hava=0..1`) yalnız otomatik test ve önizleme içindir.

## Üretim hattı

Blender 5.2 ile tek bir deterministik betik çalışır: `blender -b -P build_world.py -- --stage N`. Betik ve indirilen dosyalar `_blender/` altındadır ve depoya girmez.

| Aşama | İçerik |
|-------|--------|
| 0 | oyuncak kutular (yerleşim) |
| 1 | gri modeller |
| 2 | renkler (malzeme veya doku rengi köşe rengine yakılır ve HSV ile tek palete çekilir) |
| 3 | ışık ve gökyüzü |
| 4 | efektler (kristal, alev, ışık sütunu, ateş böcekleri, sis) |
| 5 | GLB dışa aktarımı ve yeniden içe alınmış önizleme |

### Ne ters gitti, nasıl düzeldi

- Poly Pizza ölçekleri tutarsızdı: çadır 25 m, iskele 22 m, kamp ateşi 0,4 m, çit 0,56 m çıktı. Quaternius iskeleti ×100 geldi. Her model için hedef boy tablosu kuruldu.
- Dokulu yaprak modelleri köşe rengine yakılamadı. Yerlerine dokusuz CC0 karşılıkları seçildi.
- Izgara kenarı kare bir ada gibi duruyordu. Eliptik ada maskesi eklendi ve kıyı sırtları alçaltıldı.
- En yakın yol parçası değişince yükseklikte kırışıklık oluşuyordu. Bunun yerine yumuşak minimum yol yüksekliği kullanıldı.
- Dünya hacim sisi güneşi yutup sahneyi kararttı. Sınırlı bir sis küpüne geçildi.
- İlk dışa aktarım 872k üçgendi. Decimate ve uzak ağaçlar için düşük poli modellerle 351k'ya inildi.
- İskelenin kara ucu su altında kaldı, iskele kuzeye taşındı.
- Fenerler eğimde havada asılı kalıyordu. Sabit yan ofsete alındılar.
- Değirmen yamacın çok üstündeydi, yola yaklaştırıldı.
- Işık sütunları ince çizgi gibi görünüyordu, sis lekeleri fazla opaktı.
- Fener ışın demeti yukarı bakıyordu.
- Bariyer bloklu görünüyordu. Aurora perdesi shader'ına geçildi.
- Soru kamerasını bir fener direği kapatıyordu. Kamera artık yola göre konumlanıyor.
- glTF içe alımı dışa aktarım seçimini sıfırladı ve kristal eksik kaldı. Seçim döngüden sonra yapılıyor.
- Karakter Box3 bayat matrislerle ölçülünce 3 kat büyük çıktı. Ölçümden önce `updateMatrixWorld(true)` çağrılıyor.
- Hareketli parçalar dünya orijinine düştü (değirmen kanadı, demir kapı kanatları, alev). Sebep: ebeveynin `matrix_world` değeri yerleşimden hemen sonra henüz güncellenmemişti. Artık matris konum, dönüş ve ölçekten doğrudan kuruluyor.
- Demir kapı kanatları orta dikişten menteşelenmişti. Menteşe dış kenara alındı.
- Değirmen sinemasında kamera gövdenin arka yüzüne bakıyordu. Kamera artık kanat tarafına geçiyor.
- Dar ekranda HUD başlığı ezilip "Su Dö…" görünüyordu. Başlık ikinci satıra indi, konuşma balonu da aşağı kaydı.
- Küçük ekranda bazı kutuların iç boşluğu 3 px'e kadar düşüyordu. Bütün çerçeveli ve renkli kutulara en az 12 px iç boşluk verildi.

## Krediler

- **3D modeller:** Poly Pizza üzerinden 44 model, hepsi CC0 1.0 (Quaternius 39, Kay Lousberg 2, Kenney, MaverickFX, iPoly3D). Liste `assets/krediler.json` içinde.
- **Sesler:** Mixkit (Mixkit Free License).
- **Motor:** three.js (MIT), Draco decoder (Apache-2.0).
