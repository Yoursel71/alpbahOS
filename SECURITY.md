# Güvenlik / Security

## Türkçe

**Güvenlik açığı bildirmek:** açığı herkese açık bir issue olarak yazma. Bu deponun **Security** sekmesindeki
**Report a vulnerability** düğmesini kullan (GitHub'ın gizli bildirimi). Bir hafta içinde cevap vermeye çalışırız.

**Düzeltmeler nasıl gelir:** alpbahOS'ta güvenlik düzeltmeleri de imzalı sistem güncellemeleriyle gelir
([`system-updates-v1`](https://github.com/Yoursel71/alpbahOS/releases/tag/system-updates-v1)). Güncelleme listesi Ed25519
ile imzalıdır; imzası tutmayan ya da dosya özeti uyuşmayan güncelleme kurulmaz. Her güncelleme geri alınabilir. Kurulu
sistem açılışta ve 4 saatte bir yeni güncelleme var mı diye bakar ve bildirim gösterir.

**Kim neyi günceller:**

| Parça | Nasıl güncellenir |
|---|---|
| Temel sistem (çekirdek, glibc, OpenSSL, OpenSSH, curl, sudo, polkit, Plasma...) | alpbahOS imzalı güncellemeleri |
| Flathub uygulamaları (Discord, Steam, Spotify, Chrome...) | Flathub; `sudo alp upgrade` ya da Discover |
| Debian kutusundaki komut satırı paketleri | Debian güvenlik depoları; `sudo alp upgrade` |
| NVIDIA sürücüsü | `sudo alp upgrade` (alp paketi) |

**Dürüst durum (beta 0.9):** alpbahOS tek kişilik bir proje. Temel paketler için yayımlanan güvenlik bildirimleri
(çekirdek, OpenSSL, glibc, OpenSSH, sudo, polkit, xz, curl gibi) elle takip ediliyor; otomatik bir CVE taraması henüz yok.
Kritik bir açıkta hedef, düzeltmeyi birkaç gün içinde güncelleme olarak yayımlamak; bunun bir garantisi yok. Henüz Secure
Boot desteği yok. Önemli verileri olan bilgisayarlarda bunu göz önünde bulundur.

**Varsayılan ayarlar:** güvenlik duvarı gelen bağlantıları reddeder (yazıcı bulmak için mDNS hariç); LLMNR kapalı; SSH
sunucusu açık gelmez; setuid programlar standart listeyle sınırlı (passwd, su, sudo, mount, ping...).

## English

**Reporting a vulnerability:** please do not open a public issue. Use **Security → Report a vulnerability** in this
repository (GitHub private reporting). We aim to answer within a week.

**How fixes ship:** security fixes arrive as signed system updates (`system-updates-v1`). The manifest is signed with
Ed25519; an update whose signature or file hash does not match is refused, and every update can be rolled back. Installed
systems check at login and every 4 hours.

**Honest status (beta 0.9):** one-person project. Upstream security advisories for the base packages are followed by hand;
there is no automated CVE scanning yet. For critical issues the goal is a fixed update within a few days, with no
guarantee. No Secure Boot yet. Flathub apps are updated by Flathub (`sudo alp upgrade` or Discover).

Source, build scripts and test records: [Yoursel71/alp-development](https://github.com/Yoursel71/alp-development).
