# GecitVPN

Windows ve Linux için VPN programı. İnternet trafiğinizi WireGuard ile şifreler ve tek bir
güvenli bağlantı üzerinden sunucuya taşır.

**[Windows kurulum paketini indir (sürüm 2.12.0)](https://github.com/alibahadir84ist-cpu/gecitvpn/raw/main/GecitVPN-Kullanici.zip)**

**Linux (sürüm 2.11.0):** [x86_64](https://github.com/alibahadir84ist-cpu/gecitvpn/raw/main/GecitVPN-Linux-x86_64.tar.gz) ya da
[aarch64](https://github.com/alibahadir84ist-cpu/gecitvpn/raw/main/GecitVPN-Linux-aarch64.tar.gz) arşivi.
Arch Linux'ta arşiv yerine aşağıdaki adımları kullanın.

> Bağlanmak için sunucunun yöneticisinden bir **kullanım parolası** ya da **anahtar**
> almanız gerekir. İkisi de bu sayfada yazmaz. Parola yalnızca Windows'ta geçer,
> Linux'ta anahtar gerekir.

## Ücretsiz kullanım (Windows)

Kullanım parolasıyla, kayıt olmadan ABD'deki sunucudan ayda 1 GB kullanırsınız.

- 1 GB dolunca bağlantı durur, ayın birinde yenilenir.
- Hak bilgisayara aittir. Programı silip yeniden kurmak yenisini vermez.
- Yer ve sunucunun aylık toplam verisi sınırlıdır. Dolarsa bir süre girilemeyebilir.

## Windows'ta kurulum

1. Zip dosyasını indirip açın, içindeki `GecitVPN-Kur.exe` dosyasına çift tıklayın.
2. Program imzalı olmadığı için Windows uyarabilir. Dosyayı bu sayfadan indirdiyseniz
   **Ek bilgi**, sonra **Yine de çalıştır** seçin.
3. **Kur** düğmesine basın, Windows izin isteyince **Evet** deyin.
4. Program açılınca kullanım parolasını yazıp **Ücretsiz kullan** düğmesine basın. Size
   `gecit1-` ile başlayan bir anahtar verildiyse onun yerine anahtarı yapıştırın.
5. **Tüneli aç** düğmesine basın ve Windows iznine yine **Evet** deyin.

Anahtar ilk kullanıldığı bilgisayarda etkinleşir ve başka bilgisayarda çalışmaz.

## Linux'ta kurulum

**Arch Linux ve türevleri.** Paketi kendiniz yaparsınız, sonra onu `pacman` yönetir:

```bash
sudo pacman -S --needed git base-devel
git clone --depth 1 https://github.com/alibahadir84ist-cpu/gecitvpn
cd gecitvpn/arch
makepkg -si
```

Paket AUR'da henüz yok. AUR'da bu adla bir paket görürseniz ve bu sayfa ondan söz
etmiyorsa bizim değildir.

**Diğer dağıtımlar.** iproute2, nftables, polkit ve xdg-utils gerekir:

```bash
tar xf GecitVPN-Linux-x86_64.tar.gz
cd gecitvpn
sudo ./kur.sh
```

**Kullanım.** Uygulama menüsünden **GecitVPN**'i açın, anahtarınızı yapıştırın ve **Tüneli aç**
düğmesine basın. Program yönetici parolanızı sorar. Masaüstü olmadan kullanmak için:

```bash
gecitvpn-cli import gecit1-...
sudo gecitvpn-cli tun
```

## Güncelleme

**Windows:** Yeni sürüm çıkınca program size söyler. **Güncelle** düğmesine basmanız
yeterli, buradan yeniden indirmeniz gerekmez.

**Linux:** Program kendini güncellemez. Arch'ta `gecitvpn/arch` klasöründe `git pull` ve
`makepkg -si` komutlarını çalıştırın. Diğer dağıtımlarda yeni arşivi indirip
`sudo ./kur.sh` komutunu yineleyin.

## Bağlanamıyorsanız

- Başka bir VPN, GoodbyeDPI, Zapret ya da ByeDPI açıksa önce onu kapatın.
- Sayfanın altındaki **Sorunu bul** düğmesine basın, hangi adımın takıldığını yazar.
- **Raporu kopyala** ile raporu yöneticinize gönderin. Raporda anahtarınız bulunmaz.

## Gizlilik

Sunucunun yöneticisi ne zaman ve hangi IP adresinden bağlandığınızı ve ne kadar veri
kullandığınızı görebilir. Girdiğiniz sitelerin adı yalnızca siz izin verirseniz
kaydedilir. Ücretsiz kullanımda, hakkın aynı bilgisayara bir kez verilmesi için
bilgisayarınızın donanım kimliğinin özeti de saklanır ve kaydınız ABD'deki sunucuya
gider. Ayrıntılar programın altındaki **KVKK aydınlatma metni** bağlantısındadır.

## Dosyayı doğrulama

`GecitVPN-Kullanici.zip` dosyasının SHA-256 özeti:

```
5e1bb04491ea10fb7abb5a00df2b21f63e7af9eac1535db8614be18ce5c827ad
```

PowerShell'de kendiniz bakabilirsiniz:

```powershell
Get-FileHash .\GecitVPN-Kullanici.zip
```

Linux arşivlerinin SHA-256 özetleri `sha256sum` ile aynı çıkmalı:

```
c9b7728f14e2de27362fc713009b872cebe93c5896207086eaf2c0b1c1ab5a5d  GecitVPN-Linux-x86_64.tar.gz
58037374834672bae4d5bbd3ca14bfd6a38a8b5a345c6617a2f907e84c9b1c58  GecitVPN-Linux-aarch64.tar.gz
```

## Gereksinimler

64 bit Windows 10 ya da 11, ya da çekirdeği 5.12 veya daha yeni bir Linux. Program [wireguard-go](https://git.zx2c4.com/wireguard-go/)
ve [Wintun](https://www.wintun.net/) kullanır. Linux'taki bileşenlerin lisansları arşivin
içindeki `LICENSE` dosyasındadır.
