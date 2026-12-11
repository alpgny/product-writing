# Swipe ile Favoriye Ekleme — arabam.com

## BAĞLAM
Favoriye eklenen araçlar, kullanıcıyı uygulamaya geri getiren en önemli kanallardan biri. Kullanıcı bir aracı favoriye eklediğinde, ilanın fiyatı düştüğünde push bildirimiyle haber verebiliyoruz. Ancak favoriye ekleme akışı uygulamanın sınırlı yerlerinde bulunuyordu ve kullanıcı için sıkıcı bir deneyimdi.

## PROBLEM
Favoriye ekleme oranı düşüktü. Verileri incelediğimizde push izni oranının da aynı ölçüde düşük olduğunu gördük. Fiyat düşüşü bildirimleri favorilere bağlı olduğu için, düşük favori oranı kullanıcıya push izni vermesi için yeterli bir neden sunmuyordu.

## AMAÇ
- Favoriye ekleme sayısını artırmak
- Fiyat düşüşü bildirimleri sayesinde push izinlerini artırmak
- Favoriye ekleme akışını uygulamanın farklı yerlerine taşıyarak daha az sıkıcı hâle getirmek

## ROLÜM
- Sorunu fark ettim.
- Favoriye eklemenin farklı modüllerle nasıl yapılabileceğine dair pazar araştırması yaptım.
- Kullanıcı akışını belirledim.
- Tasarım ve geliştirme süreçlerini yönettim.
- UAT ve test süreçlerini yürüttüm.

**Birlikte çalıştığım ekipler:** Tasarım, Mobil, Backend, Data

## ÇÖZÜM

### 1. Swipe ile favoriye ekleme
Araç kategori ekranına kart kaydırma (swipe) deneyimi ekledik. Kullanıcı ilanı sağa kaydırınca araç favorilerine ekleniyor, sola kaydırınca ilan geçiliyor. Yapı hem daha kolay ve kompakt hem de kullanıcı dostu.

### 2. Geri alma
Kullanıcı yanlışlıkla geçtiği ilanı geri alabiliyor. Böylece ilgilendiği bir aracı kaçırma endişesi ortadan kalkıyor.

### 3. Kişiselleştirilmiş ilanlar
Swipe ekranında sıradan ilanları değil, kullanıcının son baktığı araçlara uygun, ona özel ilanları listeliyoruz.

### 4. Favoriden bildirime
Favoriye eklenen araçların fiyatı düştüğünde kullanıcıya push bildirimiyle haber veriliyor. Bu da kullanıcının push izni vermesi için somut bir neden yaratıyor.

## SONUÇ
- Uygulamadaki tüm favoriye eklemelerin %10'u swipe ekranından geliyor.
