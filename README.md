#Vertex Yer İstasyonu Yazılımı v2.0

Bu proje, roket sistemlerinin telemetri verilerini anlık olarak izlemek, görev planlamalarını yapmak ve operasyonel süreçleri yönetmek amacıyla PyQt5 kullanılarak geliştirilmiş bir yer istasyonu arayüzüdür. 

Özellikle roketin finale gitmeye ve atış yapmaya hak kazandığı o kritik fırlatma günlerinde, anlık hava durumu analizleriyle uçuş öncesi **GO/NO-GO** kararlarını destekleyecek şekilde tasarlanmıştır.

##  Temel Özellikler
*  Canlı Telemetri İzleme:** İrtifa, hız, ivme ve uçuş süresi verilerinin `pyqtgraph` ile anlık grafiksel takibi.
*  Görev Planlama:** Motor tipi (L3000, M2500 vb.) ve faydalı yük parametrelerine göre simülasyon ve veritabanı kaydı.
*  Donanım Envanteri:** Aviyonik, mekanik ve kurtarma sistemlerine ait parçaların stok ve uçuşa hazırlık durumlarının takibi.
*  Meteoroloji Analizi:** Rüzgar, sıcaklık ve nem verilerine göre otomatik fırlatma izni (GO/NO-GO) değerlendirmesi.
*  Otomatik PDF Raporlama:** Tamamlanan uçuşlara ait maksimum hız, irtifa ve ekip bilgilerini içeren teknik çıktıların `reportlab` ile oluşturulması.

##  Kurulum ve Çalıştırma
Projeyi kendi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyebilirsiniz:

1. Gerekli kütüphaneleri kurun:
   pip install -r requirements.txt

2. Arayüzü başlatın:
   python yer_istasyonu.py
