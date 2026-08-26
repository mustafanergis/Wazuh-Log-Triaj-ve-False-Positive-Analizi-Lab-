# Wazuh Log Triajı ve False-Positive (Yanlış Alarm) Analizi Labı

Bu çalışmada, daha önce oluşturduğum özel Wazuh kuralının (`id="100001"`) operasyonel ortamlarda nasıl yönetileceğini, gelen alarmların log triajını ve False-Positive (Yanlış Alarm) ile True Positive (Gerçek Tehdit) ayrımını pratik olarak ele aldım.

## 1. Senaryo
Sistem yöneticim (sysadmin), bakım amacıyla `/tmp` dizini altında geçici bir betik dosyası (`update_cache.sh`) oluşturdu ve çalıştırdı. Yazdığım FIM kuralı gereği sistem hemen yüksek öncelikli (`level="10"`) bir alarm üretti. 

* **Analist Olarak Durumum:** Ekranıma düşen bu alarmın gerçek bir sızma girişimi mi yoksa rutin bir yönetim faaliyeti mi olduğunu log triajı yaparak çözmem gerekiyordu.


## 2. Uyguladığım Adım Adım Log Triajı Süreci

### Adım A: Alarm Detaylarının İncelenmesi
Alarm düştüğünde ham log verilerini (`/var/ossec/logs/alerts/alerts.log` veya merkezi panel üzerinden) inceledim:
* **İşlemi Yapan Kullanıcı:** `uid="root"` / `user="root"` (Yetkili hesap).
* **Çalıştırılan Süreç:** Standart sistem kabuğu ve bakım betiği.
* **Zamanlama:** Mesai saatleri içi, planlı operasyon zamanı.

### Adım B: True Positive vs. False Positive Ayrımı
* **False Positive (Yanlış Alarm):** İşlemi yapan kişinin kurumun yetkili sistem yöneticisi olduğunu, kullanılan dosya adının ve zamanın bilinen bir bakım faaliyetiyle uyuştuğunu doğrulayarak alarmın **False Positive** olduğuna karar verdim.
* **True Positive (Gerçek Tehdit) Kriteri:** Eğer bu işlemi standart bir servis hesabı (`www-data` vb.) yapsaydı, dosya adı şüpheli (`backdoor.sh`, `nc.sh`) olsaydı veya mesai dışı saatte bilinmeyen bir dış IP üzerinden tetiklenseydi bu bir **True Positive** olacaktı ve acil eskalasyon başlatacaktım.


## 3. Kural Tuning (İyileştirme) ve Gürültü Azaltma Mantığı
Sistem yöneticisinin `/tmp` dizinindeki bu tür rutin işlemlerinin sürekli sahte alarm (False Positive) üretmesini engellemek için SOC operasyonlarında kural tuning yapılması gerektiğini uyguladım. Alarm gürültüsünü (noise) azaltmak amacıyla kuralı belirli istisnalarla (`<ignored_user>` vb.) optimize ettim.


## 4. Kazanımlar
* Tier 1 seviyesinde düşen bir alarmın ham loglar üzerinden triaj (önceliklendirme ve doğrulama) aşamalarını bizzat gerçekleştirdim.
* False-positive ile True-positive arasındaki operasyonel farkı deneyimledim.
* SOC operasyonlarında alarm gürültüsünü yönetmek için kural tuning mantığını kavradım.
