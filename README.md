# Audit.OS

**Audit.OS**, denetim ve inceleme süreçleri için tasarlanmış, temiz ve izole bir çalışma ortamıdır.

Temel amacı; denetlenecek sistem, uygulama, dosya veya diğer dijital materyalleri günlük kullanım ortamından bağımsız bir sistem üzerinde incelemek ve yapılan çalışmayı daha sonra **denetim kanıtı** olarak saklanabilir, tekrarlanabilir ve incelenebilir hale getirmektir.

> **Clean environment. Reproducible inspection. Preservable evidence.**

![Audit.OS Boot Menu](./assets/audit-os-boot.png)
![Audit.OS](./assets/audit-os-desktop.png)

## Amaç

Bir denetim sırasında kullanılan işletim sistemi, kurulu araçlar, kullanıcı dosyaları, geçmiş yapılandırmalar veya arka planda çalışan servisler inceleme sonucunu etkileyebilir.

Audit.OS bu problemi mümkün olduğunca azaltmak için denetçiye:

* temiz ve kontrollü bir çalışma ortamı,
* denetim araçlarının merkezi bir ortamdan kullanılabilmesi,
* incelenen materyalin mevcut çalışma sisteminden izole edilmesi,
* inceleme çıktılarının düzenli biçimde saklanabilmesi,
* yapılan çalışmanın daha sonra tekrar gözden geçirilebilmesi,
* denetim sürecinin kanıt olarak arşivlenebilmesi

için taşınabilir bir ortam sağlamayı hedefler.

## Neden Audit.OS?

Denetimin yalnızca sonucu değil, **sonuca nasıl ulaşıldığı** da önemlidir.

Bir bulgunun daha sonra başka bir denetçi tarafından doğrulanabilmesi için kullanılan ortamın mümkün olduğunca belirli ve tekrar üretilebilir olması gerekir.

Audit.OS'un yaklaşımı basittir:

```text
Boot
  ↓
Temiz Denetim Ortamı
  ↓
İncelenecek Materyal
  ↓
Analiz / Doğrulama
  ↓
Kanıtların Toplanması
  ↓
Raporlama ve Arşivleme
```

Böylece denetim, denetçinin günlük kullandığı bilgisayardan bağımsız bir ortam içerisinde gerçekleştirilebilir.

## Kullanım Alanları

Audit.OS özellikle aşağıdaki çalışmalar için kullanılabilecek bir temel ortam oluşturmayı amaçlar:

* Bilgi güvenliği denetimleri
* Sistem ve yapılandırma incelemeleri
* Dosya ve artefakt analizi
* Log incelemeleri
* Uygulama denetimleri
* Güvenlik kontrollerinin doğrulanması
* Uyumluluk kontrolleri
* Teknik kanıt toplama
* Tekrarlanabilir test ortamları
* Denetim çıktılarının arşivlenmesi

