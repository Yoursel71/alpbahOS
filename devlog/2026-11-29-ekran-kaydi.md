# Spectacle ile MP4 ekran kaydı — 2026.11.29.1

Spectacle ekran kayıtlarını artık varsayılan olarak MP4 (H.264) biçiminde kaydediyor. Güncelleme, FFmpeg 9.0.1’e yazılımsal libx264 kodlayıcısını ekliyor. Spectacle’da daha önce seçtiğiniz kayıt biçimi öncelikli kalır.

**Spectacle → Kayıt** bölümünden ekranı, pencereyi veya bölgeyi seçebilirsiniz. Kayıt, Spectacle’ın video kayıt klasörüne gider.

Güncelleme eski R52 kurulumunun ve güncel sistemin kopyalarında denendi. Spectacle, temiz bir KDE test oturumunda 10,8 saniyelik H.264 MP4 kaydetti. Dosyanın tamamı FFmpeg ile hatasız okundu.

Derlemede kullanılan FFmpeg ve x264 arşivleri, BLFS yaması ve derleme betiği tek pakette. [Kaynak paketi](https://github.com/Yoursel71/alpbahOS/releases/download/system-updates-v1/u19-source.tar.gz)
