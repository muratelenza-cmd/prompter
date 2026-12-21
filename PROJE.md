# Prompter - Sesli Teleprompter

Kameranın altında akan, konuşmayı takip eden teleprompter web uygulaması.

## Yayın
- GitHub repo: https://github.com/muratelenza-cmd/prompter
- Çalışan site (GitHub Pages): https://muratelenza-cmd.github.io/prompter/
- Site linki her zaman çalışır (PC kapalı olsa da). Repo herkese açık olmalı, aksi halde ücretsiz planda Pages kapanır.

## Dosyalar (bu klasör)
| Dosya | Ne işe yarar |
|---|---|
| `prompter.html` | **Ana uygulama** - tek dosyalık tam sürüm (CSS+JS içinde). GitHub'a `index.html` olarak yükleniyor. |
| `index.html` | Kök adresi `prompter.html`'e yönlendiren küçük sayfa. |
| `index-eski.html` | Eski parçalı sürümün yedeği (index.html + style.css + app.js + prompter.js). |
| `sesli-telepromter.html` | Sade alternatif sürüm (basit, kendi kendine yeten). |
| `baslat.cmd`, `tunel.py`, `sunucu.py` | Yerel HTTPS tüneli (trycloudflare). Telefonda kamera için https gerekir; link her başlatmada değişir. |
| `bin/cloudflared.exe` | Tünel aracı. |

## Önemli bilgiler
- iPhone'da kamera/mikrofon yalnızca `https://` adreslerde çalışır (dosyayı doğrudan açmak yetmez).
- Kelime takibi Chrome/Edge'de çalışır (konuşma tanıma servisi internet ister). Desteklenmezse uygulama ses seviyesi moduna düşer.
- Son istek: metindeki sarı vurgu ve soluk renkler kaldırıldı - tüm metin beyaz; akış konuşmaya göre devam ediyor.

## Yeni sohbette devam etmek için
Yeni sohbete şunu yaz yeterli:
"`C:\Users\Administrator\Documents\Varsayılan Proje\telepromter` klasöründeki Prompter projesini geliştireceğiz. Önce PROJE.md ve prompter.html dosyalarını oku."
