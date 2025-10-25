# Gömülü Yazılım Projelerinde Git, GitHub ve CI/CD Uygulamaları

Bu eğitim, gömülü yazılım geliştiricilerinin Git ve GitHub kullanarak projelerini versiyon kontrollü şekilde yönetmesini ve STM32CubeIDE tabanlı CI/CD süreçlerini uygulamalı olarak öğrenmesini hedefler.

## Git ve GitHub’a Giriş

Git, bir versiyon kontrol sistemi (VCS) olup yazılım projelerindeki değişiklikleri takip etmeye, sürümler arasında geçiş yapmaya ve ekip içi paralel çalışmayı kolaylaştırır.
GitHub ise bu projelerin barındırıldığı uzak (remote) bir platformdur.

### 1. Yeni Repo Başlatma

Yeni bir proje üzerinde çalışmaya başladığında iki senaryo vardır:

**a. Local’de yeni repo başlatmak**
```bash
mkdir my_project
cd my_project
git init
```
> Bulunduğun klasörde `.git` dizini oluşur - bu dizin, tüm commit ve branch geçmişini içerir. 

**b. GitHub’daki mevcut repoyu klonlamak** 
```bash
git clone https://github.com/kullanici_adi/proje_adi.git
cd proje_adi
```
> Bu komut, uzak depodaki (remote) tüm dosyaları ve geçmişi local ortama indirir. 

### 2. Remote Bağlantısı 
Eğer local’de başlattığın repo’yu GitHub’a göndermek istiyorsan:
```bash
git remote add origin https://github.com/kullanici_adi/proje_adi.git
git branch -M main
git push -u origin main
```

> origin, uzak repo’nun kısa adıdır.
> -u parametresi sayesinde sonraki push/pull komutlarında branch’i tekrar belirtmene gerek kalmaz.

### 3. Değişiklik Yönetimi 
| Komut                   | Açıklama                                   |
| ----------------------- | ------------------------------------------ |
| `git status`            | Çalışma alanındaki değişiklikleri gösterir |
| `git add .`             | Tüm değişiklikleri commit’e ekler          |
| `git commit -m "mesaj"` | Değişiklikleri local repoya kaydeder       |
| `git push`              | Local commit’leri GitHub’a gönderir        |
| `git pull`              | GitHub’daki son değişiklikleri indirir     |
| `git log --oneline`     | Commit geçmişini özet biçimde listeler     |


### 4. Branch Yapısı
Branch’ler, paralel geliştirme yapabilmek için oluşturulur.

| Komut                                 | Açıklama                                                                              |
| ------------------------------------- | ------------------------------------------------------------------------------------- |
| `git branch`                          | Local branch listesini gösterir                                                       |
| `git branch -a`                       | Hem local hem de remote (origin/...) branch’leri listeler                             |
| `git fetch --all`                     | Remote branch listesini günceller (dosyaları değiştirmez)                             |
| `git checkout -b feature/dali-driver` | Yeni branch oluşturur ve ona geçer                                                    |
| `git checkout main`                   | Mevcut branch’ten ana (main) branch’e geçer                                           |
| `git merge feature/dali-driver`       | Branch’teki değişiklikleri aktif branch’e (örneğin `develop` veya `main`) birleştirir |
| `git push origin feature/dali-driver` | Yeni oluşturulan branch’i GitHub’a gönderir                                           |
| `git pull origin main`                | Main branch’teki güncel değişiklikleri local’e çeker                                  |

> Not: git fetch --all komutundan sonra git branch -a kullanmak, uzaktaki tüm branch’leri (örnek: remotes/origin/feature/ethernet-driver) görmeni sağlar. git checkout main ile yeniden ana branch’e geçip kodu stabilize edebilir veya git pull origin main ile güncel halini alabilirsin.

*Örnek* 
```bash
git checkout -b feature/ethernet
git status
git add .
git commit -m "feat: add ethernet driver"
git push origin feature/ethernet
```

### 5. GitHub Üzerinde İşbirliği 
* Pull Request (PR):
Farklı bir branch’te geliştirme yaptıktan sonra, bu branch’in main veya develop branch’ine birleştirilmesi için istek oluşturur.
Takım üyeleri kodu gözden geçirir (code review), onay verirse merge edilir.

* Issues:
Hata, iyileştirme veya yeni özellik taleplerini kaydetmek için kullanılır.
CI/CD süreçleriyle entegre edilebilir (örneğin “close #42” commit mesajı ile issue kapatma).

### 6. Tag ve Versiyonlama
| Komut                    | Açıklama                                    |
| ------------------------ | ------------------------------------------- |
| `git tag v1.0.0`         | Versiyon etiketi oluşturur                  |
| `git push origin v1.0.0` | Tag’i GitHub’a gönderir                     |
| `git describe --tags`    | Geçerli commit’in en yakın tag’ini gösterir |

### 7. `.gitignore` Kullanımı

`.gitignore` dosyası, Git tarafından takip edilmemesi gereken dosya ve klasörleri belirler. STM32CubeIDE projelerinde bu dosya, derleme çıktılarının (`.elf`, `.bin`, `.hex`, `Debug/`, `Release/`) ve kullanıcıya özel IDE ayarlarının repoya dahil edilmemesini sağlar.

* Neden Kullanılır?
  * Repo boyutunun gereksiz büyümesini önler
  * Her geliştiricide farklı olan IDE ayarlarının commit edilmesini engeller
  * Ortak paylaşılan proje dizinini “temiz” tutar
  * Sadece kaynak kod ve proje konfigürasyon dosyalarını takipte tutar

* STM32CubeIDE için örnek .gitignore
Aşağıda STM32CubeIDE tek çekirdekli projeler için yaygın olarak kullanılan bir yapı örneği verilmiştir:

```bash
# === Build artifacts ===
Debug/
Release/
Binaries/
*.elf
*.bin
*.hex
*.map
*.list
*.out

# === Object & dependency files ===
*.o
*.obj
*.d
*.su

# === IDE backup / log / local files ===
*.log
*.user
*.uvoptx
*.uvprojx
*.mxproject
*.stm32cubemx
*.save

# === Temporary / local ===
*.bak
*.tmp
*.swp
*.swo
*.swd
*.sdf
*.idb
*.pdb
*.db

# === OS specific ===
.DS_Store
Thumbs.db

# === Compiled libraries ===
*.a
*.lib

# === Linker output ===
*.ilk
*.exp
*.lst

# === Middleware build output ===
Middlewares/*/lib/
!Middlewares/**/src/
!Middlewares/**/include/

# === Keep essential project configuration ===
!.gitignore
!README.md
!*.ioc
!*.ld
!*.c
!*.h
!.project
!.cproject

# === Ignore user-specific IDE settings ===
.settings/
*.launch

# === Optional ===
mx.scratch
```

| Bölüm                                    | Amacı                                                                                                |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Build artifacts**                      | Derleme sonrası oluşan binary ve map dosyalarını dışlar                                              |
| **Object & dependency files**            | Derleyici tarafından oluşturulan geçici `.o`, `.d` dosyalarını dışlar                                |
| **IDE backup / log / local files**       | Kullanıcıya özel STM32CubeIDE ve CubeMX dosyalarını dahil etmez                                      |
| **Middleware build output**              | Otomatik derlenen kütüphaneleri hariç tutar, ancak `src/` ve `include/` klasörlerini korur           |
| **Keep essential project configuration** | `.ioc`, `.ld`, `.c`, `.h`, `README.md` gibi gerekli dosyaların versiyon kontrolünde kalmasını sağlar |
| **Ignore user-specific IDE settings**    | `.settings/`, `.launch` gibi kişisel Eclipse ayarlarını engeller                                     |

* .gitignore Dosyasını Commit Etmek
```bash
git add .gitignore
git commit -m "chore: add STM32CubeIDE .gitignore rules"
git push origin main
```

> .gitignore sadece henüz Git tarafından izlenmeyen dosyaları etkiler.
> Daha önce commit edilmiş dosyaları dışlamak istiyorsan:
> ``` bash
> git rm --cached <dosya_veya_klasör>
> ```
> komutu ile takipten çıkarabilirsin.


## CI/CD Pipeline - STM32CubeIDE Build & Release Süreci 

Bu CI/CD (Continuous Integration / Continuous Deployment) yapısı, STM32CubeIDE ile geliştirilen gömülü yazılım projelerinin otomatik olarak derlenmesini (build) ve GitHub üzerinden yayınlanabilir hale gelmesini (release) sağlar.

Bu sayede; 
* Manuel derleme hatasları önlenir, 
* Her commit/test versiyonu otomatik olarak oluşturulur, 
* Takım üyeleri aynı firmware sürümüne erişebilir

```bash
Commit → GitHub Actions Trigger → Build (CubeIDE) → Artifacts (.bin, .elf)
     ↳ Version check → Conditional Release → Firmware ready
```

### CI/CD Workflow Dosyası 

```yaml
.github/workflows/build-and-release.yml
```

#### 1. Genel Görünüm 

```yaml
name: CI/CD - Build and Release STM32 Single-Core Firmware
```
> Bu, GitHub Actions üzerinde pipeline’ın adıdır. Reponun “Actions” sekmesinde bu isimle görünecektir.

#### 2. Olay Tetikleyicileri (Triggers)

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:
```

> Pipeline iki durumda otomatik olarak çalışır:
> 1. `main` branch’e push yapıldığında (yeni commit geldiğinde) 
> 2. `main` branch’e yönelik pull request açıldığında
> 3. Kullanıcı GitHub Actions arayüzünden pipeline’ı manuel olarak çalıştırdığında

#### 3. Job Tanımı
```yaml
jobs:
  build-and-release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
```
* Job adı: build-and-release
* Çalışma ortamı: ubuntu-latest
* İzinler: contents: write
    → Release oluşturmak için depoya yazma izni gerekir.

> Her job, kendi izole edilmiş Linux konteynerında çalışır.

#### 4. Repository Checkout 
```yaml
- name: Checkout repository
  uses: actions/checkout@v4
  with:
    fetch-depth: 0
```
* Kaynak kod GitHub Actions ortamına indirilir.
* fetch-depth: 0, commit geçmişinin tamamını ve tag’leri içerir.

> Bu, ileride versiyon bilgisi çıkarırken gereklidir.

#### 5. STM32CubeIDE Projesinin Derlenmesi 
```yaml
- name: Build STM32CubeIDE project
  uses: xanderhendriks/action-build-stm32cubeide@v15.0
  with:
    project-path: '.'
    project-target: 'stm32_wireless_mqtt_node/Debug'
```

> STM32CubeIDE projesini otomatik olarak derleyen eylem (action).

| Parametre        | Açıklama                                                              |
| ---------------- | --------------------------------------------------------------------- |
| `project-path`   | Proje kök dizini (`.` genellikle root)                                |
| `project-target` | CubeIDE’deki build hedefi (örnek: `ProjectName/Debug` veya `Release`) |

Bu adımda GitHub runner STM32CubeIDE’yi terminal modunda açar:

```cpp
stm32cubeide --headless -import . -build stm32_wireless_mqtt_node/Debug
```

Sonuçta `.elf`, `.bin`, `.hex` dosyaları üretilir. 

> Eğer binary file, ve hex file almak istiyorsanız STM32CubeIDE'de proje ayarlarında bunları aktif etmeniz gerekiyor. 

#### 6. Build Sonuçlarının Listelenmesi
```yaml
- name: List files after build
  run: |
    echo "=== Build output ==="
    ls -R stm32_wireless_mqtt_node/Debug || true
```
Build dizinindeki dosyalar listelenir.
Bu, CI loglarında derleme çıktısının nerede oluştuğunu kontrol etmeyi sağlar.

> Hata durumunda log’tan .elf veya .bin dosyalarının üretilip üretilmediğini görebilirsin.

#### 7. Versiyon Bilgisi veya Tag Çıkartılması
```yaml
- name: Extract version or tag
  id: extract_version
  run: |
    COMMIT_MSG=$(git log -1 --pretty=%B)
    TAG_NAME=$(git describe --tags --abbrev=0 2>/dev/null || echo "")
    echo "Found tag: $TAG_NAME"
    echo "Commit message: $COMMIT_MSG"

    if [[ "$COMMIT_MSG" =~ (v[0-9]+\.[0-9]+\.[0-9]+) ]]; then
      VERSION=${BASH_REMATCH[1]}
      echo "VERSION_SOURCE=commit" >> $GITHUB_OUTPUT
      echo "VERSION=$VERSION" >> $GITHUB_OUTPUT
    elif [[ ! -z "$TAG_NAME" ]]; then
      echo "VERSION_SOURCE=tag" >> $GITHUB_OUTPUT
      echo "VERSION=$TAG_NAME" >> $GITHUB_OUTPUT
    else
      echo "VERSION_SOURCE=none" >> $GITHUB_OUTPUT
    fi
```
Bu script commit mesajını ve repo’daki mevcut tag’leri kontrol eder.

| Durum                             | Örnek                         | Sonuç                                     |
| --------------------------------- | ----------------------------- | ----------------------------------------- |
| Commit mesajı `v1.2.0` içeriyorsa | `feat: add OTA update v1.2.0` | `VERSION_SOURCE=commit`, `VERSION=v1.2.0` |
| Tag oluşturulmuşsa                | `git tag v1.2.0`              | `VERSION_SOURCE=tag`, `VERSION=v1.2.0`    |
| Hiçbiri yoksa                     | `fix: update sensor read`     | `VERSION_SOURCE=none`                     |

> Bu bilgi bir sonraki adıma aktarılır. eğer version yoksa, release atlanır. 

#### 8. Koşullu Release Oluşturma
```yaml
- name: Create GitHub Release
  if: ${{ steps.extract_version.outputs.VERSION_SOURCE != 'none' }}
  uses: softprops/action-gh-release@v2
  with:
    tag_name: ${{ steps.extract_version.outputs.VERSION }}
    name: "STM32 Firmware ${{ steps.extract_version.outputs.VERSION }}"
    files: |
      **/*.elf
      **/*.bin
      **/*.hex
    generate_release_notes: true
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
Bu adım yalnızca versiyon tespit edilmişse çalışır.

| Durum                                       | Sonuç                 |
| ------------------------------------------- | --------------------- |
| Commit mesajında veya tag’de versiyon varsa | Release oluşturulur |
| Hiçbiri yoksa                               | Adım atlanır        |

Release içine eklenen dosyalar:
* .elf
* .bin
* .hex
Ayrıca commit mesajları otomatik sürüm notu olarak eklenir.

> Release’ler GitHub deposundaki “Releases” sekmesinde görünür.


#### 9. Build Artifacts'in Yüklenmesi 
```yaml
- name: Upload Firmware Artifacts
  uses: actions/upload-artifact@v4
  with:
    name: stm32-firmware-artifacts
    path: |
      **/*.elf
      **/*.bin
      **/*.hex
```
Bu adım her zaman çalışır.
Üretilen firmware dosyaları GitHub Actions’ın Artifacts sekmesine yüklenir.

> Böylece QA veya test ekipleri, her build sonrası firmware dosyasını doğrudan indirip test edebilir.

**Pipeline Akış Özeti**
| Aşama                | Açıklama                    | Her Commit’te mi? |
| -------------------- | --------------------------- | ----------------- |
| 1. Checkout         | Kodun indirilmesi           | ✅                 |
| 2. Build            | STM32CubeIDE derlemesi      | ✅                 |
| 3. List Output      | Dosya doğrulama             | ✅                 |
| 4. Version Extract  | Versiyon tespiti            | ✅                 |
| 5. Release          | Yalnızca versiyon/tag varsa | ⚙️ Koşullu        |
| 6. Artifacts Upload | Firmware çıktısını kaydetme | ✅                 |

**Örnek Senaryolar**
| Commit Mesajı / Tag           | Pipeline Davranışı | Sonuç                 |
| ----------------------------- | ------------------ | --------------------- |
| `feat: add BLE module v1.3.0` | Versiyon bulundu   | ✅ Release oluşturulur |
| `fix: update ADC driver`      | Versiyon yok       | 🚫 Release atlanır    |
| `git tag v1.4.1` + push       | Tag bulundu        | ✅ Release oluşturulur |
| `refactor: optimize code`     | Versiyon yok       | 🚫 Release atlanır    |

**Uygulama Önerisi**
1. .github/workflows/build.yml dosyasını oluştur
2. Yukarıdaki içeriği ekle
3. project-path ve project-target’ı kendi CubeIDE projenine göre düzenle
4. Push et:
```bash
git add .github/workflows/build.yml
git commit -m "ci: add conditional release pipeline v1.0.0"
git push origin main
```
5. GitHub → Actions sekmesine git, çalışmayı kontrol et.

