---
title: "Monitör 144 Hz Ama Oyun 60 FPS’e Takılıyor: Ne Yapmalı?"
description: "Ekran gerçekten 144 Hz çalışıyor ama oyun 60 FPS’te kalıyorsa oyun içi sınırı, V-Sync’i ve sürücüdeki oyuna özel sınırı sırasıyla kontrol edin."
date: 2027-03-11
updated: 2027-03-11
category: Teknik Rehber
product: ""
packageCta: false
readingTime: 4
tags:
  - 144 Hz monitör 60 FPS
  - oyun 60 FPS sınırı
  - V-Sync FPS sınırı
relatedFrom:
  - /blog/144-hz-monitor-60-hz-calisiyor/
  - /blog/oyunlarda-fps-ve-input-lag-azaltma-rehberi/
  - /blog/fps-yuksek-oyun-akici-degil-kare-suresi/
---

Ekranın gerçekten 144 Hz çalıştığını doğruladıysanız ve oyun sayacı sürekli 60 FPS civarında duruyorsa önce oyun içi FPS sınırını kontrol edin. Ardından aynı sahnede V-Sync’i ve ekran kartı yazılımının oyuna özel sınırını ayrı ayrı deneyin.

## Önce 144 Hz’i doğrulayın

144 Hz ekranın saniyedeki yenileme sıklığını, 60 FPS ise oyunun saniyede hazırladığı kare sayısını gösterir. Windows ayarlarında birden fazla ekran varsa oyunun açıldığı monitörü seçin. Microsoft, etkin değerin [Windows gelişmiş ekran ayarlarında](https://support.microsoft.com/en-gb/windows/hardware/display-graphics/change-the-refresh-rate-on-your-monitor-in-windows) kontrol edilebildiğini açıklıyor. Windows yalnızca 60 Hz gösteriyorsa önce [monitörün 60 Hz çalışması rehberine](/blog/144-hz-monitor-60-hz-calisiyor/) geçin.

## Sınırı hangi ayar koyuyor?

1. **Oyun içi sınır.** Aktif maç veya antrenman alanındaki FPS’i izleyin. Menü için ayrı sınır varsa menü sayacına bakarak karar vermeyin. Oyun içi sınır 60 ise başlangıç değerini not edip yalnızca bu ayarı değiştirin.
2. **V-Sync.** Sonuç aynıysa dikey senkronizasyon ayarını ayrı bir denemede karşılaştırın. Önceki seçeneği not edin. Ayarı kapatınca bir değişiklik olup olmadığına bakın, görüntüde yırtılma görürseniz gözleminize ekleyin. 60 FPS görmeniz tek başına V-Sync’in neden olduğunu ispatlamaz.
3. **Ekran kartı yazılımı.** Oyuna atanmış sürücü profilini açıp bir maksimum kare hızı tanımlanmış mı bakın. Örneğin NVIDIA, bu özelliği [Max Frame Rate](https://www.nvidia.com/content/Control-Panel-Help/vLatest/en-us/mergedProjects/nv3d/Manage_3D_Settings_%28Reference%29.htm) adıyla belgeliyor. Profili değiştirirken başka oyunları etkileyen genel ayarlara dokunmadan önce oyuna özel ayarı kontrol edin.

## Sayaç 60’ta sabit mi, yoksa dalgalı mı?

Aynı haritada aynı noktaya bakarken sayacın tekrar tekrar 60 civarında düz bir çizgide kalması, bir sınırı araştırmak için gerekçedir. Daha ağır sahnelerde aşağı inip hafif sahnelerde yukarı çıkıyorsa sistem yükünü de değerlendirin. Her denemede görüntü ayarını ve sahneyi sabit tutun. Önce hangi değişikliğin etkili olduğunu bulun, sonra hangi değerin size daha dengeli göründüğüne karar verin.

FPS sınırı kalksa da görüntü düzensizse [FPS ve input lag rehberine](/blog/oyunlarda-fps-ve-input-lag-azaltma-rehberi/) veya [kare süresi rehberine](/blog/fps-yuksek-oyun-akici-degil-kare-suresi/) geçin.
