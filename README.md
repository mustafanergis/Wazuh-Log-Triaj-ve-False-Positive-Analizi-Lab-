# Wazuh Log Triajı ve False-Positive Analizi Labı

## 1. Senaryo
Sysadmin'in `/tmp` dizininde bakım betiği çalıştırması sonucu FIM kuralı (`id="100001"`) `level="10"` alarm üretti. Amaç: Alarmın True Positive mi False Positive mi olduğunu doğrulamak.

## 2. Triaj ve Doğrulama Adımları
* **Ham Log Analizi:** `uid=root`, mesai içi zaman ve bilinen bakım süreci kontrol edildi.
* **False Positive (Yanlış Alarm):** İşlemi yetkili `root` kullanıcısının planlı bakımda yaptığı doğrulandı, alarm kapatıldı.
* **True Positive (Gerçek Tehdit):** Servis hesaplarının (`www-data`), mesai dışı saatlerin veya şüpheli dosya adlarının (`backdoor.sh`) tespiti durumunda eskalasyon prosedürü belirlendi.


## 3. Kural Tuning (İyileştirme)
Tekrarlayan False Positive alarmlarını önlemek için kurallara istisnalar (`<ignored_user>`) eklenerek gürültü (noise) azaltıldı.


## 4. Kazanımlar
* Tier 1 log triajı ve olay doğrulama süreçleri tamamlandı.
* True/False Positive ayrımı operasyonel olarak uygulandı.
* Kural tuning ile alarm gürültüsü yönetimi sağlandı.
