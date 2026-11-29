# Flan Eatery · Personel Uygulaması

Tek şube için vardiya takvimi, mesai, mola ve stok takibi. Netlify (yayın) + Supabase (veri ve giriş).

## 1) Supabase kurulumu
1. supabase.com'da yeni proje aç.
2. **SQL Editor** → `supabase/schema.sql` içeriğini yapıştır → Run.
3. **Authentication → Sign In / Providers → Email**: **"Allow new users to sign up" seçeneğini KAPAT.**
   (Kapatmazsan linki bulan herkes hesap açabilir. Hesapları sadece sen açacaksın.)
4. **Project Settings → API**: `Project URL` ve `anon public` anahtarı `config.js` içine yaz.
   (anon anahtar herkese açıktır, güvenliği yetki kuralları (RLS) sağlar. `service_role` anahtarını ASLA koyma.)

## 2) İlk admin (sen)
1. **Authentication → Users → Add user**: e-posta + şifre gir, **Auto Confirm User** işaretli olsun.
2. SQL Editor'de çalıştır:
```sql
update public.profiles
set role = 'admin', full_name = 'Adın Soyadın'
where id = (select id from auth.users where email = 'senin@epostan.com');
```

## 3) Personel ve şefler
- Her kişi için **Add user** (e-posta + şifre belirle, Auto Confirm işaretli). Şifreyi kişiye sen iletirsin.
- Uygulamaya admin olarak gir → **Yönetim** sekmesinde ad, rol (Personel / Şef / Admin) ve departman ata.
- Şef yetkisi = rolü "Şef" yapmak. Şef sadece kendi departmanının stoğunu görür ve girer.
- Ayrılan personeli silme, "Aktif" kutusunu kaldır: geçmiş vardiya ve mesai kayıtları korunur.

## 4) Netlify'a yayın
- app.netlify.com → **Add new site → Deploy manually** → bu klasörü sürükle bırak.
- Çıkan adresi (isteğe bağlı kendi alan adını) personele gönder.

## 5) Telefona ekleme
- iPhone: Safari → Paylaş → **Ana Ekrana Ekle**
- Android: Chrome → ⋮ → **Ana ekrana ekle / Uygulamayı yükle**

## Notlar
- Mola sayacı başlangıç saatini sunucuya yazar; uygulama kapalıyken de süre doğru hesaplanır.
- Vardiya, mesai, mola ve stok kayıtları silinmeden saklanır (geriye dönük görüntülenebilir).
- Şifre sıfırlama: Supabase → Authentication → Users → ilgili kullanıcı.
- Çevrimdışı çalışmaz (internet gerekir).

## Sonraki faz
`kitchen_logs` tablosu zayi / sipariş / üretim kayıtları için hazır (şef kendi departmanını yazar, admin hepsini okur).
Ekranı eklemek yeterli. Raporlar için bir ajana Supabase'de **salt-okunur** bir veritabanı kullanıcısı
(veya sadece okuma yetkili bir API anahtarı) verilmesi önerilir; yazma yetkisi verme.
