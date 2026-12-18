# Rasathane’de bir bültenin veri akışı

[Av. Mehmet Arın Gülüm](../README.md) · [English](rasathane.en.md) · [Kaynak kodu](https://github.com/aringm/rasathane-core)

Bir haber yayımlandıktan sonra düzeltilebilir. Geçen hafta kaydettiğiniz bülteni bugün açtığınızda hangi metni görürsünüz? Rasathane, bülteni oluşturduğunuz andaki derlemeyi gösterir. Güncel metni karşılaştırmak için kayıtlı bağlantıdan kaynağa dönebilirsiniz.

## Örnek çalışma

1. **Akış** bölümünde bir kaynak seçin. **Bülten seçenekleri** altında tarih aralığını son haftayla, haber sayısını beşle sınırlayın.
2. Önizlemede hangi kayıtların filtreyi geçtiğini kontrol edin. **Bülten oluştur** komutu, yüklenmiş metinlerden cümleler seçer. Bu derleme için dil modeli gerekmez.
3. Kaydettiğiniz bülteni **Bülteni oku** ile yeniden açın. Bir alıntıyı kaynak bağlantısındaki güncel metinle karşılaştırın.

## Uygulama içinde

```text
Electron arayüzü
  └─ Sınırlı preload API → Electron ana süreci
       └─ Yerel servis
            ├─ SQLite ve tam metin araması
            ├─ Kaynak edinimi ve isteğe bağlı web araması
            └─ İş kuyruğu → Gerektiğinde yerel analiz motoru
```

## Ağ bağlantıları

| İşlem | Veri akışı |
| --- | --- |
| Oturum açma | Masaüstü uygulaması Muhakeme hesabını doğrular. Yerel özellikler için ücretli abonelik gerekmez. |
| Kaynak yenileme | Uygulama ilgili yayıncıya bağlanır. Kaynak kayıtlarını ve içerik özet değerlerini cihazda saklar. |
| Bülten oluşturma | Derlemeyi, bağlantıları ve kapsam bilgisini yerel veritabanına kaydeder. |
| Araştır bölümünde web araması | Web aramasını açarsanız güncel sorgu seçilen arama sağlayıcısına gider. Bu işlem yerel arşivi veya konuşma geçmişini topluca göndermez. |

**Lisans kapsamı.** Yerel çekirdek AGPL-3.0-or-later kapsamındadır. Yönetilen servislerin sunucu kodu, marka hakları ve üçüncü taraf modellerin lisans koşulları ayrıdır.

## Kaynaklar

[Bülten ve araştırma kılavuzu](https://github.com/aringm/rasathane-core/blob/main/docs/urun/BULTEN-ARASTIRMA.md) · [Mimari](https://github.com/aringm/rasathane-core/blob/main/docs/urun/MIMARI.md) · [Lisans bildirimleri](https://github.com/aringm/rasathane-core/blob/main/NOTICE.md)
