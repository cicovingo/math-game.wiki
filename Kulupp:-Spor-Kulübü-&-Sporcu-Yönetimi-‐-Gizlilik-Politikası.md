<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kulupp - Gizlilik Politikası</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.6;
      color: #333;
      max-width: 800px;
      margin: 0 auto;
      padding: 24px 16px;
      background-color: #f8fafc;
    }
    .card {
      background: #ffffff;
      padding: 32px;
      border-radius: 16px;
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
      border: 1px solid #e2e8f0;
    }
    h1 { color: #1e40af; font-size: 26px; margin-top: 0; border-bottom: 2px solid #e2e8f0; padding-bottom: 12px; }
    h2 { color: #1e3a8a; font-size: 18px; margin-top: 24px; }
    p, li { font-size: 14px; color: #475569; }
    ul { padding-left: 20px; }
    .badge {
      display: inline-block;
      background: #dbeafe;
      color: #1d4ed8;
      padding: 4px 10px;
      border-radius: 9999px;
      font-size: 12px;
      font-weight: bold;
      margin-bottom: 16px;
    }
    .footer {
      margin-top: 32px;
      font-size: 12px;
      color: #94a3b8;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">Son Güncelleme: 16 Ekim 2026</span>
    <h1>Kulupp: Spor Kulübü & Sporcu Yönetimi - Gizlilik Politikası</h1>

    <p>
      Bu Gizlilik Politikası, <strong>Kulupp</strong> mobil uygulaması ve web platformu (“Uygulama”) tarafından kişisel verilerinizin nasıl toplandığını, kullanıldığını, saklandığını ve korunduğunu açıklamaktadır. 
      Kişisel verilerinizin güvenliği ve 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) ile uluslararası veri koruma standartlarına uyum bizim için en yüksek önceliktir.
    </p>

    <h2>1. Toplanan Bilgiler ve Veri Türleri</h2>
    <p>Uygulama, kulüp faaliyetlerinin, sporcu takibinin ve antrenman yönetiminin eksiksiz yürütülebilmesi amacıyla aşağıdaki verileri işleyebilir:</p>
    <ul>
      <li><strong>Hesap ve İletişim Bilgileri:</strong> Ad, soyad, e-posta adresi, telefon numarası ve kullanıcı rolü (Yönetici, Antrenör, Veli).</li>
      <li><strong>Sporcu Bilgileri:</strong> Sporcunun adı, soyadı, doğum tarihi, branşı, seans grubu, kuşak/seviye bilgisi.</li>
      <li><strong>Fiziksel Ölçümler ve Gelişim Verileri:</strong> Antrenörler tarafından kaydedilen boy (cm), kilo (kg), vücut kitle endeksi (BMI), 5 temel performans puanı (disiplin, teknik, takım çalışması, dayanıklılık, hız) ve başarı rozetleri.</li>
      <li><strong>Ödeme ve Aidat Verileri:</strong> Kulüp aidat borç durumları ve veliler tarafından yüklenen banka dekontu görsel dosyaları. (<em>Not: Uygulamamız kredi kartı numarası, son kullanma tarihi veya CVV gibi hassas bankacılık verilerini kaydetmez ve saklamaz</em>).</li>
      <li><strong>Yoklama ve Katılım Bilgileri:</strong> Sporcuların antrenman seanslarına ve turnuva/etkinliklere katılım durumları.</li>
      <li><strong>Cihaz ve Bildirim Bilgileri:</strong> Duyurular ve önemli bilgilendirmeler için Firebase Cloud Messaging (FCM) anlık bildirim cihaz tokenları.</li>
    </ul>

    <h2>2. Bilgilerin Kullanım Amaçları</h2>
    <p>Toplanan bilgiler yalnızca spor kulübü yönetimi faaliyetleri doğrultusunda şu amaçlarla kullanılır:</p>
    <ul>
      <li>Sporcuların antrenman yoklamalarının alınması ve seans takibinin yapılması,</li>
      <li>Sporcu fiziksel gelişiminin ölçülmesi, gelişim karnelerinin hazırlanması ve veli ile paylaşılması,</li>
      <li>Kulüp içi duyuru, kamp ve turnuva davetlerinin velilere iletilmesi,</li>
      <li>Kulüp aidatlarının takibi, dekont onay süreçlerinin yürütülmesi,</li>
      <li>Mobil bildirimler aracılığıyla veli ve sporculara anlık bilgilendirme sağlanması.</li>
    </ul>

    <h2>3. Çocukların ve 18 Yaş Altı Sporcuların Gizliliği</h2>
    <p>
      Uygulamamız çocuk sporcuların gelişim takibini içerdiğinden çocukların gizliliğine azami hassasiyet gösterilmektedir. 
      18 yaşın altındaki sporcuların verileri yalnızca velilerinin veya yetkili kulüp yönetiminin onayı ve gözetimiyle sisteme kaydedilir. 
      Çocuklara ait veriler kesinlikle hedefli reklamcılık, pazarlama veya ticari profilleme amacıyla kullanılmaz ve üçüncü taraflara satılmaz.
    </p>

    <h2>4. İzinler ve Cihaz Erişimi</h2>
    <ul>
      <li><strong>Bildirim İzni (POST_NOTIFICATIONS):</strong> Kulüp duyuruları, yoklama durumları ve ödeme onayları hakkında veliye anlık bildirim gönderebilmek için istenir.</li>
      <li><strong>Depolama / Galeri Erişimi:</strong> Yalnızca velinin banka havalesi dekontunu sisteme yükleyebilmesi amacıyla fotoğraf seçimi için kullanılır.</li>
    </ul>

    <h2>5. Veri Güvenliği ve Saklama</h2>
    <p>
      Verileriniz, Google Cloud ve Firebase altyapısında SSL/TLS 256-bit uçtan uca şifreleme ile korunmaktadır. 
      Her spor kulübünün verisi çok kiracılı (multi-tenant) güvenlik kurallarıyla izole edilmiştir; bir kulübün veya velinin başka bir kulübün veya sporcunun verisine erişmesi teknik güvenlik kurallarıyla engellenmiştir.
    </p>

    <h2>6. Verilerin Paylaşımı</h2>
    <p>
      Kişisel verileriniz hiçbir koşulda ticari amaçla satılmaz, kiralanmaz veya üçüncü parti reklam ağlarıyla paylaşılmaz. 
      Veriler yalnızca uygulamanın teknik altyapısını sağlayan güvenilir servis sağlayıcılar (Google Firebase) ile kanuni yükümlülüklerin gerektirdiği resmi makamlar haricinde paylaşılmaz.
    </p>

    <h2>7. Kullanıcı Hakları ve Veri Silme</h2>
    <p>
      KVKK ve Google Play politikaları uyarınca; kullanıcılar diledikleri zaman kişisel verilerinin silinmesini, düzeltilmesini veya hesaplarının tamamen kapatılmasını talep etme hakkına sahiptir. 
      Hesap ve veri silme taleplerinizi aşağıdaki iletişim adresimizden bize iletebilirsiniz. Talebiniz en geç 30 gün içinde işleme alınacaktır.
    </p>

    <h2>8. İletişim</h2>
    <p>
      Gizlilik Politikası, kişisel verileriniz veya veri silme taleplerinizle ilgili her türlü soru için bizimle iletişime geçebilirsiniz:
    </p>
    <ul>
      <li><strong>E-posta:</strong> destek@kulupp.com (veya iletisim@kulupp.com)</li>
      <li><strong>Uygulama:</strong> Kulupp: Spor Kulübü & Sporcu Yönetim Sistemi</li>
    </ul>

    <div class="footer">
      &copy; 2026 Kulupp. Tüm hakları saklıdır.
    </div>
  </div>
</body>
</html>
