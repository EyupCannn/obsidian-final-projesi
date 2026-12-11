# 11.12.2026 Çalışma Günlüğü

## Yapılanlar
* `Kavramlar` klasörüne [[Box-Model]], [[Flexbox]] ve [[JavaScript-Temelleri]] notları eklendi.
* `Uygulamalar` klasörüne [[Basit-Kart-Uygulamasi]] notu eklendi ve diğer kavram notlarıyla ilişkilendirildi.
* Tüm güncel notlar yerel depoya commit edilip GitHub üzerindeki `main` dalına gönderildi.

## Karşılaşılan Sorun ve Çözüm
* **Sorun:** `git pull --rebase` sırasında `Gunluk` klasörü açık olduğu için işlem yarıda kesildi ve henüz uzak depoda olmayan günlük dosyaları geçici olarak silindi.
* **Çözüm:** Günlük dosyaları yeniden oluşturuldu, yerel commit alındı ve `--no-rebase` ile birleştirilerek GitHub'a güvenle gönderildi.