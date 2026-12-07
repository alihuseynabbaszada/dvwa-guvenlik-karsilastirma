# DVWA Güvenlik Seviyelerinin Karşılaştırılması

Bu proje, **DVWA (Damn Vulnerable Web Application)** uygulamasının **Low**, **Medium**, **High** ve **Impossible** güvenlik seviyelerinde kaynak kodlarındaki farklılıkları ve zararsız girdilere verdiği tepkileri incelemek amacıyla hazırlanmıştır.

## İzole Ortam Bilgisi

* Uygulama yalnızca yerel makinede izole olarak (`http://127.0.0.1:8080`) çalıştırılmıştır.
* Docker ve WSL 2 ortamı kullanılarak dış ağa kapalı yerel test ortamı kurulmuştur.

## İncelenen Modül ve Test Girdisi

* **Modül:** SQL Injection
* **Zararsız Girdi:** `1` (User ID)

## Seviye Karşılaştırması

| Seviye | Girdi / Kaynak | Kaynak Kod ve Güvenlik Kontrolleri | Zararsız `1` Girdisi Davranışı |
| :--- | :--- | :--- | :--- |
| **Low** | `$_REQUEST['id']` | Herhangi bir filtre veya doğrulama yoktur; değer doğrudan SQL sorgusuna eklenir. Hata durumunda veritabanı hata mesajı basılır. | `ID: 1` (`admin`) kaydı normal şekilde listelenir. |
| **Medium** | `$_POST['id']` | `mysqli_real_escape_string` uygulanır; sorguda `user_id` tırnaksız (`WHERE user_id = $id;`) kullanılmıştır. | `ID: 1` (`admin`) kaydı normal şekilde listelenir. |
| **High** | `$_SESSION['id']` | Girdi oturum üzerinden okunur, sorguya `LIMIT 1` eklenir ve hata durumunda genel bir mesaj gösterilir. | `ID: 1` (`admin`) kaydı normal şekilde listelenir. |
| **Impossible** | `$_GET['id']` + `user_token` | Anti-CSRF token doğrulanır, `is_numeric` ile sayısal kontrol yapılır ve PDO prepared statement (`bindParam` ile `PDO::PARAM_INT`) kullanılır. | `ID: 1` (`admin`) kaydı normal şekilde listelenir. |

## Temel Bulgular

1. Zararsız ve beklenen bir girdi (`1`) verildiğinde, tüm güvenlik seviyeleri kullanıcıya aynı beklenen sonucu (`ID: 1`) döndürür.
2. Güvenlik seviyesinin artmasıyla birlikte girdi doğrulama, oturum/token kontrolleri ve parametreli sorgu kullanımı gibi savunma mekanizmaları devreye girer.
3. Uygulama güvenlik kontrolleri, normal kullanım akışını bozmadan beklenmeyen veya kötü niyetli girdilerin sorgu yapısını değiştirmesini engellemeye odaklanır.