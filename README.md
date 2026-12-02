# Programlama Dillerinin Prensipleri Ödevleri

Sakarya Üniversitesi Programlama Dillerinin Prensipleri dersi için Java ile yazılmış Eclipse projeleri. Her klasörde ödev tanımı ve rapor `docs/` altındadır.

| Klasör | Yıl | Konu |
|---|---|---|
| [2023-odev-1-yorum-bulucu](2023-odev-1-yorum-bulucu) | 2023 | Bir `.java` dosyasındaki fonksiyonları bulup her fonksiyondaki tek satırlı, çok satırlı ve Javadoc yorumlarını sayma |
| [2023-odev-3-koloni-simulasyonu](2023-odev-3-koloni-simulasyonu) | 2023 | Soyut sınıf ve kalıtımla koloni savaşı simülasyonu (2. ödevin C sürümünün Java'ya uyarlaması) |
| [2024-odev-1-git-depo-analizi](2024-odev-1-git-depo-analizi) | 2024 | Bir GitHub deposunu JGit ile klonlayıp içindeki Java sınıflarının yorum/kod istatistiklerini çıkarma |

## 2023 – 1. Ödev: Yorum Bulucu

`YorumBulucu.java`, kullanıcıdan bir `.java` dosyasının yolunu alır ve dosyayı satır satır okur:

- Fonksiyon başlıklarını düzenli ifade ile yakalar: `(public|private|protected)? isim(parametreler) {`
- Her fonksiyon için tek satırlı (`//`), çok satırlı (`/* */`) ve Javadoc (`/** */`) yorumlarını sayar ve ekrana yazar.
- Yorumların metinlerini fonksiyon adıyla birlikte `teksatir.txt`, `coksatir.txt` ve `javadoc.txt` dosyalarına kaydeder (programın çalıştığı klasöre).

`ornek/ornek.java` örnek girdi dosyasıdır. Çıktıdan bir parça:

```
Fonksiyon adı: Motor
            Tek satır yorum sayısı   : 1
            Çok satırlı yorum sayısı : 1
            Javadoc sayısı           : 1
-----------------------------------------
```

## 2023 – 3. Ödev: Koloni Simülasyonu

Kullanıcı boşlukla ayrılmış sayılar girer (ör. `20 35 50`); her sayı bir koloninin başlangıç popülasyonudur. Kurallar ödev tanımından (`docs/odev-2-tanimi-c.pdf`, `docs/odev-tanimi.pdf`):

- Her koloni rastgele bir sembolle gösterilir, başlangıç yemek stoğu popülasyonun karesidir.
- Her turda bütün koloniler birbiriyle savaşır. Savaş gücü koloninin **taktiği** ile belirlenir; iki güç arasındaki farkın onda biri kadar yüzde, kaybedenin popülasyonundan ve yemeğinden düşülür, düşülen yemek kazanana eklenir.
- Tur sonunda her koloni **üretim** türüne göre 1–10 arası yemek üretir; popülasyon %20 artar, yemek stoğu popülasyonun iki katı kadar azalır.
- Popülasyonu veya yemeği biten koloni elenir; tek koloni kalana kadar devam edilir. Her tur tablo hâlinde yazdırılır.

| Sınıf | Görevi |
|---|---|
| `Taktik` (soyut) → `ATaktik`, `BTaktik` | `Savas()` ile savaş gücü üretir; iki farklı rastgele strateji |
| `Uretim` (soyut) → `AUretim`, `BUretim` | `Uret()` ile 1–10 arası yemek üretir; iki farklı strateji |
| `Koloni` | Popülasyon, yemek stoğu, sembol, kazanma/kaybetme sayısı; rastgele bir taktik ve üretim türü alır |
| `Oyun` | Tur döngüsü, ikili savaşlar, koloni güncelleme ve ekrana tablo yazdırma |
| `main` | Kullanıcıdan popülasyonları alıp oyunu başlatır |

## 2024 – 1. Ödev: Git Deposu Analizi

Kullanıcıdan bir GitHub depo adresi alır, depoyu [JGit](https://www.eclipse.org/jgit/) ile klonlar ve içindeki her Java **sınıfı** için şunları yazdırır: Javadoc sayısı, yorum satırı sayısı, kod satırı sayısı, LOC, fonksiyon sayısı ve yorum sapma yüzdesi.

| Sınıf | Görevi |
|---|---|
| `main` | Depo adresini alır, klonlama ve analizi başlatır |
| `DosyaKlonlama` | `Git.cloneRepository()` ile depoyu yerel klasöre klonlar |
| `DosyaIslemleri` | `.java` dosyalarını bulur, sınıf olup olmadığını kontrol eder, satırları sınıflandırıp istatistikleri hesaplar |

Bağımlılıklar `lib/` altındadır (`org.eclipse.jgit-6.8.0`, `slf4j-api-2.0.12`).

> Not: Bu projenin kaynak dosyalarındaki `@author` bilgisi ve `docs/rapor.pdf` başka bir öğrenciye (B18121027) aittir.

## Kullanılan Teknolojiler

- Java 17
- Eclipse IDE
- JGit (2024 ödevi)

## Derleme ve Çalıştırma

### Eclipse

**File > Import > Existing Projects into Workspace** ile ilgili klasörü içe aktarıp ana sınıfı **Run As > Java Application** ile çalıştırın.

### Komut satırı (JDK 17+)

```bash
# 2023 – 1. ödev
cd 2023-odev-1-yorum-bulucu
javac -encoding UTF-8 -d out src/YorumBulucu.java
java -cp out YorumBulucu            # dosya yolu olarak ornek/ornek.java verin

# 2023 – 3. ödev
cd 2023-odev-3-koloni-simulasyonu
javac -encoding UTF-8 -d out src/proje3/*.java
java -cp out proje3.main            # ör. 20 35 50

# 2024 – 1. ödev
cd 2024-odev-1-git-depo-analizi
javac -encoding UTF-8 -cp "lib/*" -d out src/*.java
java -cp "out:lib/*" main           # Windows'ta ayraç olarak ; kullanın
```

Üç proje de JDK 17 ile derlenmiştir. 2024 ödevi çalışırken depoyu klonlamak için internet bağlantısı gerekir.
