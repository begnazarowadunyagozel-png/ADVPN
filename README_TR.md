# AD VPN — Gerçek WireGuard tüneli (Android)

Bu sürüm, önceki arayüz demosundan farklı olarak resmi WireGuard Android tunnel kütüphanesini kullanır. Kullanıcı kendi WireGuard `.conf` profilini seçer; Android VPN izni verildikten sonra uygulama `GoBackend` üzerinden tüneli açıp kapatır.

## Android Studio'da açma
1. ZIP dosyasını çıkar.
2. Android Studio > Open ile `ADVPN_WireGuard` klasörünü aç.
3. Gradle senkronizasyonunu bekle. İnternet bağlantısı gerekir; WireGuard kütüphanesi Maven Central'dan indirilir.
4. Android telefonunda geliştirici seçenekleri/USB hata ayıklama açıkken USB ile bağla veya APK oluşturmak için Build > Build APK(s) seç.
5. Uygulamayı aç, `WIREGUARD PROFİLİ EKLE (.conf)` ile kendi sunucunun `.conf` dosyasını seç.
6. `BAĞLAN` düğmesine bas ve Android'in VPN bağlantı iznini onayla.

## Sunucu profili
Uygulama WireGuard `wg-quick` biçimindeki `.conf` dosyasını içe aktarır. Profilin sunucu tarafı doğru yapılandırılmış, endpoint erişilebilir ve anahtarlar geçerli olmalıdır. Bu projede örnek/uydurma sunucu adresi veya anahtar bulunmaz.

## Kapsam
- Gerçek WireGuard tünel motoru entegredir.
- Bu sürüm VLESS, SSH veya SSL profillerini çalıştırmaz.
- Tünelin açılması, uzak sunucuyla başarılı el sıkışmanın kesin kanıtı değildir; sunucu/port/firewall ve anahtar eşleşmesi doğru olmalıdır.
- Uygulama bu ortamda Android SDK/Gradle ile derlenip gerçek telefonda test edilmedi. Android Studio'da derleme ve cihaz testi gerekir.

## Güvenlik
- `.conf` dosyası özel anahtar içerir. Dosyayı kimseyle paylaşma; ekran görüntüsüne koyma.
- Sunucu profilini yalnızca kendi sunucun veya kullanma iznin olan bir sağlayıcıdan al.
- Bu başlangıç sürümü profili yalnızca uygulama belleğinde tutar; uygulama yeniden açıldığında tekrar içe aktarman gerekir.
- Üretim yayını öncesinde gizli verilerin güvenli saklanması, hata/bağlantı durumu takibi, gizlilik politikası ve kapsamlı cihaz testleri eklenmelidir.

## Resmi kaynak
WireGuard Android tunnel kütüphanesi: https://central.sonatype.com/artifact/com.wireguard.android/tunnel/1.0.20250531
WireGuard Android kaynak kodu: https://github.com/WireGuard/wireguard-android
