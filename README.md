# MoveWise Mobil Rezervasyon Sistemi – Fonksiyonel Analiz

## Proje Özeti
Bursa merkezli bir nakliye firmasının dijital dönüşüm süreci kapsamında,  
**"MoveWise"** adlı mobil uygulamanın uçtan uca fonksiyonel analizi ve süreç tasarımları gerçekleştirilmiştir.

---

## Gerçekleştirilen Görevler & Yetkinlikler

### 🔹 Fonksiyonel Ayrıştırma (Functional Decomposition)
- Uygulama mimarisi aşağıdaki ana modüller altında hiyerarşik olarak modellenmiştir:
  - Kullanıcı Yönetimi  
  - Rezervasyon  
  - Ödeme  
  - Bildirim  

### 🔹 Mobil Ekran Envanteri
- Uygulama içerisindeki tüm ekranlar analiz edilmiştir:
  - Giriş  
  - Araç Seçimi  
  - Adres & Tarih  
  - Ödeme  
  - İptal vb.  
- Ekranların işlevsel özetleri hazırlanmış ve fonksiyonel gereksinimlerle eşleştirilmiştir.

### 🔹 Süreç Modelleme (BPMN)
- Rezervasyon ve ödeme akışları modellenmiştir.
- Süreçlere aşağıdaki kritik adımlar dahil edilmiştir:
  - Kapasite kontrolü  
  - Dinamik fiyatlandırma  
- AND / OR / XOR mantıksal operatörleri kullanılmıştır.

### 🔹 Bug Analizi ve Çözüm Tasarımı
- "Çift rezervasyon" (aynı zaman diliminin birden fazla satılması) problemi analiz edilmiştir.
- Bu riski ortadan kaldıracak şekilde süreç yeniden tasarlanmıştır.

### 🔹 UML Use Case Modelleme
- Kullanıcı, sistem ve dış servisler (örneğin ödeme sistemleri) arasındaki etkileşimler belirlenmiştir.
- Use Case diyagramları ve detaylı senaryo dokümanları hazırlanmıştır.

### 🔹 Sistem Etkileşim Analizi (Sequence Diagram)
- Rezervasyon iptal süreci modellenmiştir.
- Mobil Client, Backend ve Ödeme Servisi arasındaki veri akışı görselleştirilmiştir.

### 🔹 Servis Tasarımı
- İptal ve iade süreçleri için gerekli servisler tanımlanmıştır:
  - `CancelReservation`
  - `RefundPayment`
- Backend ve harici API gereksinimleri belirlenmiştir.

### 🔹 Problem Çözme ve Ürün Stratejisi
- Kullanıcıların ödeme adımından önce sistemi terk etme nedenleri analiz edilmiştir.
- Aşağıdaki iyileştirme önerileri geliştirilmiştir:
  - Aşamalı fiyatlandırma  
  - Tarih bazlı doluluk gösterimi  

---

## Kullanılan Araçlar & Metotlar

### 🛠️ Diyagram Araçları
- Visio  
- Draw.io (BPMN, UML, Sequence, Use Case)

### 🎨 Prototipleme
- Balsamiq (Low-fidelity mockup tasarımı)

### 📊 Analiz Metotları
- Fonksiyonel Ayrıştırma  
- Karar Mantığı (Decision Logic)  
- Kök Neden Analizi (Root Cause Analysis)
