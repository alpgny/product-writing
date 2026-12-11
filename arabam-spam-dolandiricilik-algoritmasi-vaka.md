# Spam ve Dolandırıcılık Tespit Algoritması — arabam.com

## BAĞLAM
İkinci el araç pazar yerlerinde dolandırıcılık ve sahte mesajlar sık görülür. Platform içi mesajları incelediğimizde, kötü niyetli kullanıcıların ve botların diğer kullanıcılara belirli mesaj kalıplarını tekrar tekrar gönderdiğini gördük.

## PROBLEM
Kullanıcı şikâyetleri ile destek ve müşteri hizmetleri ekiplerinden gelen geri bildirimler, platform içi mesajlaşmada dolandırıcılık ve spam mesajların arttığını gösterdi. Bu durum kullanıcıların platforma güvenini zedeliyor ve destek ekiplerine manuel inceleme yükü getiriyordu.

## ROLÜM
- Problemi ilgili ekiplerle birlikte tespit ettim ve analizini yaptım.
- Spam ve dolandırıcılık tespit kurallarını tanımladım.
- Algoritmanın geliştirilmesini Ar-Ge ve backend ekipleriyle birlikte yönettim.
- UAT ve test süreçlerini yürüttüm.
- Canlıya çıktıktan sonra algoritmanın performansını haftalık olarak kontrol ettim.

**Birlikte çalıştığım ekipler:** Data, Ar-Ge, Backend, Müşteri Hizmetleri

## ÇÖZÜM

### 1. Kalıp tabanlı otomatik tespit
Tekrarlayan dolandırıcılık ve spam mesaj kalıplarını topladık. Gelen mesajları kelime ve cümle bazında bu kalıplarla karşılaştıran bir algoritma geliştirildi. Bilinen kelime gruplarını ve cümleleri içeren mesajlar yakalanıyor, gönderen kullanıcı otomatik olarak spama alınıyor.

### 2. Spam skoru
Her kullanıcının bir spam skoru var. Kullanıcı spam ya da dolandırıcılık şüphesi taşıyan mesajlar gönderdikçe skor artıyor. Skor risk eşiğine ulaştığında:
- Bireysel kullanıcılar spama alınıyor ve hesaplarına erişemiyor.
- Kurumsal üyelere ise mesaj yasağı geliyor.

### 3. Farklılaştırılmış yaptırım
Kurumsal üyeler site içinden paket satın alıyor ve platformda harcama yapıyor. Bu yüzden onların hesabını tamamen kapatmak yerine yalnızca mesajlaşmalarını kısıtladık. Böylece hem kullanıcıları koruduk hem de platformda para harcayan kurumsal üyelerin ilan faaliyetlerinin sürmesini sağladık.

### 4. Davranışa dayalı skor düşüşü
Sistem kullanıcının son 5 mesajını değerlendiriyor. Kullanıcının davranışı normale dönerse spam skoru düşüyor ve kullanıcı riskli aralıktan çıkıyor. Bu da yanlışlıkla işaretlenen kullanıcıların kalıcı olarak cezalandırılmasını önlüyor.

## SONUÇ
- Algoritma her hafta 50'ye yakın kullanıcıyı otomatik olarak spama alıyor.
- Bu kullanıcılar manuel incelemeye gerek kalmadan tespit edilip engelleniyor.
- Müşteri hizmetleri ve destek ekibine gelen spam ve dolandırıcılık şikâyetleri %70 azaldı.
