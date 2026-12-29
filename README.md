# GecitVPN

Windows için VPN programı. İnternet trafiğinizi WireGuard ile şifreler ve tek bir
güvenli bağlantı üzerinden sunucuya taşır.

**[Kurulum paketini indir (sürüm 2.10.1)](https://github.com/alibahadir84ist-cpu/gecitvpn/raw/main/GecitVPN-Kullanici.zip)**

> Bağlanmak için sunucunun yöneticisinin verdiği bir anahtar gerekir. Programdan
> kayıt olmak şu an kapalı. Anahtarınız yoksa program açılır ama bağlanamaz.

## Kurulum

1. Zip dosyasını indirip açın, içindeki `GecitVPN-Kur.exe` dosyasına çift tıklayın.
2. Program imzalı olmadığı için Windows uyarabilir. Dosyayı bu sayfadan indirdiyseniz
   **Ek bilgi**, sonra **Yine de çalıştır** seçin.
3. **Kur** düğmesine basın, Windows izin isteyince **Evet** deyin.
4. Program açılınca `gecit1-` ile başlayan anahtarınızı yapıştırın.
5. **Tüneli aç** düğmesine basın ve Windows iznine yine **Evet** deyin.

Anahtar ilk kullanıldığı bilgisayarda etkinleşir ve başka bilgisayarda çalışmaz.

## Güncelleme

Yeni sürüm çıkınca program size söyler. **Güncelle** düğmesine basmanız yeterli,
buradan yeniden indirmeniz gerekmez.

## Bağlanamıyorsanız

- Başka bir VPN, GoodbyeDPI ya da Zapret açıksa önce onu kapatın.
- Sayfanın altındaki **Sorunu bul** düğmesine basın, hangi adımın takıldığını yazar.
- **Raporu kopyala** ile raporu yöneticinize gönderin. Raporda anahtarınız bulunmaz.

## Gizlilik

Sunucunun yöneticisi ne zaman ve hangi IP adresinden bağlandığınızı ve ne kadar veri
kullandığınızı görebilir. Girdiğiniz sitelerin adı yalnızca siz izin verirseniz
kaydedilir. Ayrıntılar programın altındaki **KVKK aydınlatma metni** bağlantısındadır.

## Dosyayı doğrulama

`GecitVPN-Kullanici.zip` dosyasının SHA-256 özeti:

```
7ce4ea9afc35771f40c18774c302eb371f3d7a754912b74d3b7d6aaef536f7a7
```

PowerShell'de kendiniz bakabilirsiniz:

```powershell
Get-FileHash .\GecitVPN-Kullanici.zip
```

## Gereksinimler

64 bit Windows 10 ya da 11. Program [wireguard-go](https://git.zx2c4.com/wireguard-go/)
ve [Wintun](https://www.wintun.net/) kullanır.
