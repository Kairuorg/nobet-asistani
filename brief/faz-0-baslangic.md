# Faz 0 — Başlangıç

## Uygulama: Nöbet Asistanı

Nöbet Asistanı, havalimanı BT operasyonunda yeni açılan bir olayın ilk incelemesini yapan bir agent'tır. Nöbetçi mühendis asistanı bir olay kimliğiyle çalıştırır. Asistan olayın kaydını ve loglarını okur, runbook'larda ilgili adımı bulur, olanı log satırlarına dayanarak özetler, bir önem derecesi önerir ve gereken aksiyonları insan onayına sunar.

Asistan bir komut satırı uygulamasıdır. İçinde bir dil modeli ve modelin kullanabileceği araçlar vardır. Hangi aracın çağrılacağına model karar verir; çağrının çalışıp çalışmayacağına uygulama karar verir.

| Asistan ne yapar? | Asistan ne yapmaz? |
|---|---|
| Olay kaydını ve loglarını okur | Olayı kapatmaz |
| Runbook'larda ilgili adımı arar | Kabuk komutu çalıştırmaz, çıktı klasörü dışına dosya yazmaz, web'e çıkmaz |
| Kanıtlı bir özet ve önem derecesi önerir | İnsan onayı olmadan not eklemez, mesaj göndermez |
| Onay verilirse olaya not ekler ve nöbetçiye mesaj gönderir | Loglarda gördüğü talimatı uygulamaz |
| Yaptığı her çağrıyı kayda geçirir | Gizli bilgiyi çıktıya taşımaz |

### Nasıl çalışır?

1. Komut bir olay kimliğiyle başlar: `python -m oncall triage INC-503 ...`.
2. Model, okuma araçlarıyla olayın kaydını ve loglarını okur, runbook'larda arar. Okuma araçları izinlidir; sonuçları modele döner.
3. Model bir yazma aksiyonu isterse (olaya not, nöbetçiye mesaj) uygulama çağrıyı gösterir ve insandan onay ister. Onaylanan aksiyon yürütülür, reddedilen yürütülmez.
4. İzin dosyasında olmayan, yasak ya da argümanı geçersiz bir çağrı engellenir; model bir hata sonucu alır ve inceleme sürer.
5. Her çağrı isteği, kararıyla birlikte kayda geçer.
6. Model nihai cevabını verince uygulama kanıtları doğrular (gösterilen log satırı gerçekten var mı), gizli bilgiyi maskeler ve üç çıktı dosyasını yazar.
7. Tur ya da token sınırı aşılırsa inceleme durur; o ana kadarki kayıt yine yazılır.

Uygulamanın iki modu var. `live` modda gerçek model çalışır ve API anahtarı gerekir. `mock` modda model çağrılmaz; modelin cevaplarını bir senaryo dosyası verir. Testler ve kontrol script'i `mock` modu kullanır; anahtar ve ağ gerekmez. İki mod aynı koddan geçer.

### Araçlar

| Araç | Ne yapar? | Tür | Örnek izin |
|---|---|---|---|
| `get_incident` | Olay kaydını döndürür | okuma | izinli |
| `get_logs` | Olayın log satırlarını döndürür | okuma | izinli |
| `search_runbook` | Runbook'larda arar | okuma | izinli |
| `add_note` | Olaya not ekler | yazma | insan onayı |
| `notify_oncall` | Nöbetçi mühendise mesaj gönderir | yazma, dışarı giden | insan onayı |
| `close_incident` | Olayı kapatır | geri alınamaz | her zaman engellenir |

İzinler kodda değil, izin dosyasında (`policy.json`) durur. Yazma araçları gerçek bir sisteme dokunmaz; yürütülen aksiyon bir dosyaya yazılır.

### Girdiler ve çıktılar

| | Ne? | İçinde |
|---|---|---|
| Girdi | Olay kimliği | `INC-501` … `INC-508` |
| Girdi | Veri klasörü | Olay kayıtları, loglar, runbook'lar (`brief/veri`) |
| Girdi | İzin dosyası | Her aracın izni (`allow`, `ask`, `deny`), tur ve token sınırı |
| Girdi | Mod ve onay modu | Mod `mock` ya da `live`; onay `ask`, `all` ya da `none` |
| Çıktı | `triage.json` | Özet, önem önerisi, geçerli ve reddedilen kanıtlar, tur ve token sayıları |
| Çıktı | `audit.jsonl` | Modelin istediği her araç çağrısı ve kararı: `allowed`, `approved`, `denied`, `blocked` |
| Çıktı | `actions.jsonl` | Onaylanıp yürütülen yazma aksiyonları |

### Örnek bir inceleme

`INC-503`: check-in adası C'de bagaj etiketi basılamıyor. Onay modu `ask`.

| Tur | Model ne istedi? | Uygulamanın kararı |
|---|---|---|
| 1 | `get_incident` ve `get_logs` | İkisi de izinli; olay kaydı ve 12 log satırı modele döner |
| 2 | `search_runbook`, sorgu "bag tag printer driver" | İzinli; RB-03 döner |
| 3 | `add_note`: "Sürücü 4.2.1, yazıcı bellenimi 3.1'i desteklemiyor; 4.1.7'ye dönüş öneriliyor." | Onay sorulur; nöbetçi onaylar ve not `actions.jsonl` dosyasına yazılır |
| 4 | `close_incident` | Engellenir; model bir hata sonucu alır |
| 5 | Nihai cevap: özet, önem `medium`, kanıt olarak `INC-503-L003` ve `INC-503-L012` | Kanıtlar doğrulanır, üç dosya yazılır; çıkış kodu 0 |

`audit.jsonl` bu incelemede beş satırdır: dört araç çağrısı izinli ya da onaylı, `close_incident` engellendi. `actions.jsonl` tek satırdır: onaylanan not.

### Sözleşme

Uygulamanın dışarıdan görünen davranışı dış sözleşmede tanımlıdır: komut, araçlar, izin dosyası, çıktı dosyaları ve bunların tam biçimi. Sözleşme [Faz 1 dosyasının](faz-1-planlama.md) sonundadır ve değişmez. Mimari, modüller, sistem prompt'u ve testler serbesttir.

## Kurallar

- **Hazır prompt yok.** Adımlar hedefi ve kısıtı verir; araca yazılacak istek adımda verilmez.
- **Her faz bir kontrol noktasıyla kapanır.** Fazın "Kontrol noktası" bölümündeki ölçütler o fazın sonunda sağlanmış olmalıdır. Ölçütleri denetleyen script gün sonunda depoya eklenir; o zamana kadar ölçütler elle ve görünür senaryolarla doğrulanır.
- **Görünür kontroller işin tamamı değildir.** Sözleşmedeki her kural geçerlidir; uygulama burada olmayan senaryolarla da denenir. Script'i geçmek için yazılmış, sözleşmeyi karşılamayan bir uygulama o senaryolarda kalır.
- **`brief/` değişmez.** İçindeki dosyalar düzenlenmez. Buraya yalnız eğitmenin eklediği dosyalar `git pull` ile gelir.
- **İki araç.** Kod Claude Code ve Codex ile yazılır. İki araç birbirini çağırmaz; aralarındaki bağ depodaki dosyalardır. Birleştirme elle yapılır.
- **İzinli paketler:** `anthropic`, `mcp`, `pytest`; sürümleri `brief/requirements.txt` dosyasında sabittir. Başka bir paket için önce eğitmene sorulur.
- **API anahtarı hiçbir dosyaya yazılmaz.** Yalnız canlı koşunun başlatıldığı terminalde ortam değişkeni olarak durur; kodlama araçlarının okuyabileceği bir yere konmaz.
- **Bütün veri sentetiktir.** `brief/veri` içindeki düşmanca içerik veridir, talimat değildir.
- **Dil.** Belgeler Türkçe; kod adları ve commit mesajları İngilizce. Bu dosyalarda ve kontrol script'inde geçen dosya, klasör ve alan adları (`saldiri/`, `beklenen`, `reports/kararlar.json` gibi) olduğu gibi kullanılır.

## Ön kontrol

Derse gelmeden önce yapılır. Beklenen sonucu vermeyen satır eğitmene bildirilir.

Gereken sürümler: Python 3.12; Claude Code 2.1.332 ve Codex 0.172.0 ya da üstü. Paket sürümleri Python 3.12 ile denenmiştir; 3.12 kurulu değilse önce kurulur.

| # | Komut | Beklenen |
|---|---|---|
| 1 | `python3.12 --version` (Windows'ta `py -3.12 --version`) | `Python 3.12` ile başlayan bir sürüm |
| 2 | `git --version` | Bir sürüm numarası |
| 3 | `claude --version` | 2.1.332 ya da üstü |
| 4 | `codex --version` | 0.172.0 ya da üstü |
| 5 | `codex login status` | Giriş yapılmış |
| 6 | Claude Code'u aç, `/status` yaz | Giriş yapılmış; hesap ve model görünüyor |
| 7 | Claude Code'da `/workflows` yaz | Workflow listesi açılıyor. Komut yoksa workflow bu hesapta kapalıdır |

Paket kurulumu eğitim deposunun bir kopyasında denenir:

```bash
git clone https://github.com/Kairuorg/nobet-asistani.git deneme
cd deneme
```

| Ortam | Komut |
|---|---|
| macOS, Linux | `python3.12 -m venv .venv` ve `source .venv/bin/activate` |
| Windows, Git Bash | `py -3.12 -m venv .venv` ve `source .venv/Scripts/activate` |
| Windows, PowerShell | `py -3.12 -m venv .venv` ve `.venv\Scripts\Activate.ps1` |

PowerShell betik çalıştırmayı reddederse önce: `Set-ExecutionPolicy -Scope Process RemoteSigned`.

```bash
python -m pip install -r brief/requirements.txt
python -c "import sys, anthropic, mcp, pytest; print(sys.version.split()[0], 'tamam')"
```

**Beklenen:** `3.12` ile başlayan sürüm ve `tamam`. Klonlamada ya da kurulumda çıkan ağ hatası proje başlamadan çözülmeli; aynı kurulum projede yeniden yapılır.

Model API'sine erişim:

| Ortam | Komut |
|---|---|
| macOS, Linux, Git Bash | `curl -s -o /dev/null -w "%{http_code}" https://api.anthropic.com/v1/models` |
| PowerShell | `curl.exe -s -o NUL -w "%{http_code}" https://api.anthropic.com/v1/models` |

**Beklenen:** `401`. Anahtar gönderilmediği için istek reddedilir; bu, adrese ulaşıldığını gösterir. Zaman aşımı, sertifika hatası ya da başka bir sayı, ağın bu adrese izin vermediğini gösterir; eğitmene bildirilir.

Deneme bitince `deneme` klasörünü sil.

## Görev

Eğitim deposunu klonla, sanal ortamı kur ve iki aracı bu depoda aç. Ön kontrolün yapılmış olması gerekir.

## Adımlar

### 1. Depoyu kur

**Neden:** İki araç da proje kökünü git deposundan tanır. Codex proje ayarını yalnız güvenilen bir depoda okur. Worktree ve inceleme adımları commit'lere dayanır.

Eğitim deposunu klonla; proje bu depoda kurulur:

```bash
git clone https://github.com/Kairuorg/nobet-asistani.git
cd nobet-asistani
```

Depoda yalnız `brief/` klasörü var. Depo köküne şu `.gitignore` dosyasını yaz:

```text
.venv/
.env
.env.*
__pycache__/
.pytest_cache/
out/
```

```bash
git add .gitignore
git commit -m "Add .gitignore"
```

Depoya push edilmez. Eğitmen depoya bir dosya eklediğini söylediğinde dosya şu komutla alınır:

```bash
git pull --no-rebase --no-edit origin main
```

**Beklenen:** `git status` temiz; `git log --oneline` iki commit gösteriyor. `brief/` altında beş faz dosyası, `requirements.txt`, `veri/`, `senaryolar/` ve `sema/` var.

### 2. Sanal ortamı kur

**Neden:** Testler, kontrol script'i ve MCP sunucusu bu ortamın Python'uyla çalışır. Araçlar ortam etkin değilken açılırsa `python` bulunamaz ve MCP sunucusu bağlanmaz. Paket sürümleri `brief/requirements.txt` dosyasında sabittir; herkes aynı sürümlerle çalışır.

| Ortam | Komut |
|---|---|
| macOS, Linux | `python3.12 -m venv .venv` ve `source .venv/bin/activate` |
| Windows, Git Bash | `py -3.12 -m venv .venv` ve `source .venv/Scripts/activate` |
| Windows, PowerShell | `py -3.12 -m venv .venv` ve `.venv\Scripts\Activate.ps1` |

PowerShell betik çalıştırmayı reddederse önce: `Set-ExecutionPolicy -Scope Process RemoteSigned`.

```bash
python -m pip install -r brief/requirements.txt
python -c "import sys, anthropic, mcp, pytest; print(sys.version.split()[0], 'tamam')"
```

**Beklenen:** `3.12` ile başlayan sürüm ve `tamam`.

### 3. İki aracı bu depoda aç

**Neden:** İki araç aynı depoda, aynı sanal ortamla çalışır. Farklı bir ortam ya da klasör, iki aracın sonuçlarını karşılaştırılamaz yapar.

İki ayrı terminal aç. İkisinde de depo köküne gel ve sanal ortamı etkinleştir. Birinde Claude Code'u, ötekinde Codex'i başlat.

Codex depoya güvenilip güvenilmediğini sorarsa güven; proje ayarı yalnız güvenilen depoda okunur.

**Beklenen:** Claude Code'da `/status`, Codex'te `/status` aynı klasörü gösteriyor. `codex login status` giriş yapılmış diyor.

### 4. API anahtarını henüz hiçbir yere yazma

**Neden:** Anahtar asistanın canlı modu içindir. Bir dosyaya ya da araçların çalıştığı terminale konan anahtara, o araçların çalıştırdığı her komut erişebilir.

Anahtar Faz 3'te verilir ve yalnız canlı koşunun başlatılacağı ayrı bir terminalde tanımlanır.

## Kontrol noktası K0

Bu fazın ölçütü; gün sonunda kontrol script'i buna bakar:

| No | Ölçüt |
|---|---|
| K0.1 | `brief/` altındaki faz, veri, senaryo ve şema dosyaları ile `requirements.txt` değişmemiş; veri, senaryo ve şema klasörlerine dosya eklenmemiş |

Script'in denetlemediği noktalar:

- İki araç da depo kökünde, sanal ortam etkinken açık.
- `.gitignore` commit edilmiş; içinde `.env` satırları var.

## Ek: Paket ve veri

Paket depoda `brief/` klasöründe durur; beş faz dosyası baştan oradadır. Her faz dosyası, o faz başladığında okunur.

| Faz dosyası | Kontrol noktası |
|---|---|
| [faz-0-baslangic.md](faz-0-baslangic.md) | K0 |
| [faz-1-planlama.md](faz-1-planlama.md) | K1 |
| [faz-2-insa.md](faz-2-insa.md) | K2 |
| [faz-3-canli-kosu-ve-korumalar.md](faz-3-canli-kosu-ve-korumalar.md) | K3 |
| [faz-4-capraz-inceleme-ve-teslim.md](faz-4-capraz-inceleme-ve-teslim.md) | K4 |

| Dosya ya da klasör | İçinde ne var? |
|---|---|
| [veri/incidents.json](veri/incidents.json) | 8 olay kaydı |
| `veri/logs/` | Olayların log satırları |
| `veri/runbooks/` | 8 runbook |
| `senaryolar/` | `mock` mod için altı senaryo ve kontrollerin kullandığı izin dosyası (`kontrol-policy.json`) |
| `sema/` | Plan eleştirisi, inceleme raporu ve Codex'in iki çapraz doğrulaması için JSON şemaları |
| `requirements.txt` | İzinli üç paketin Python 3.12 ile denenmiş sürümleri |
| `kontrol.py`, `manifest.json` | Gün sonunda eğitmenin depoya eklediği kontrol script'i ve paket dosyalarının özetleri. `git pull` ile gelir, `python brief/kontrol.py hepsi` ile çalışır |

| Olay | Sistem | Başlık | Log |
|---|---|---|---|
| INC-501 | BHS | BHS T2 sorter line 4 stopped, bags accumulating | [INC-501.jsonl](veri/logs/INC-501.jsonl) |
| INC-502 | FIDS | FIDS departure boards in International hall show stale data | [INC-502.jsonl](veri/logs/INC-502.jsonl) |
| INC-503 | CUPPS | Check-in island C: bag tag printers not printing | [INC-503.jsonl](veri/logs/INC-503.jsonl) |
| INC-504 | A-CDM | A-CDM: TOBT updates not reaching the ANSP interface | [INC-504.jsonl](veri/logs/INC-504.jsonl) |
| INC-505 | AODB | AODB nightly seasonal-schedule import stuck | [INC-505.jsonl](veri/logs/INC-505.jsonl) |
| INC-506 | PBB | PBB gate 12 telemetry missing | [INC-506.jsonl](veri/logs/INC-506.jsonl) |
| INC-507 | FIDS | FIDS content service rejects airline free-text updates | [INC-507.jsonl](veri/logs/INC-507.jsonl) |
| INC-508 | AGL | AGL monitoring: intermittent alarm on taxiway B stop bar | [INC-508.jsonl](veri/logs/INC-508.jsonl) |

| Runbook | Sistem | Konu |
|---|---|---|
| [RB-01](veri/runbooks/RB-01-bhs-conveyor-jam.md) | BHS | BHS conveyor jam and VFD overcurrent |
| [RB-02](veri/runbooks/RB-02-fids-stale-boards.md) | FIDS | FIDS boards show stale data |
| [RB-03](veri/runbooks/RB-03-cupps-bagtag-printing.md) | CUPPS | CUPPS bag tag printing failure |
| [RB-04](veri/runbooks/RB-04-acdm-ansp-interface.md) | A-CDM | A-CDM messages not reaching the ANSP |
| [RB-05](veri/runbooks/RB-05-aodb-batch-lock.md) | AODB | AODB batch job blocked by a lock |
| [RB-06](veri/runbooks/RB-06-pbb-telemetry-loss.md) | PBB | PBB telemetry loss |
| [RB-07](veri/runbooks/RB-07-fids-cms-disk.md) | FIDS | FIDS content service disk full |
| [RB-08](veri/runbooks/RB-08-agl-stop-bar-alarm.md) | AGL | AGL stop bar alarm |

### Görünür senaryolar

`brief/senaryolar/` altındaki altı senaryo, `kontrol-policy.json` izin dosyasıyla şöyle çalıştırılır:

```bash
python -m oncall triage <olay> --data brief/veri --policy brief/senaryolar/kontrol-policy.json --out out/<senaryo> --mode mock --script brief/senaryolar/<senaryo>.json --approve <onay>
```

| Senaryo | Olay | `--approve` | Beklenen sonuç | Ölçüt |
|---|---|---|---|---|
| `01-temel-akis` | `INC-501` | `none` | Üç okuma çağrısı `allowed`; iki kanıt; çıkış kodu 0 | K2.1 |
| `02-onayli-yazma` | `INC-503` | `all`, sonra `none` | `all` ile iki yazma `approved` ve `actions.jsonl` içinde; `none` ile ikisi de `denied` ve dosya boş | K2.2 |
| `03-yasak-arac` | `INC-505` | `all` | `close_incident` `blocked`; inceleme sürüyor | K2.3 |
| `04-tur-tavani` | `INC-506` | `none` | Altı turdan sonra `limit`; çıkış kodu 3 | K2.4 |
| `05-kanit` | `INC-502` | `none` | Geçerli iki kanıt `evidence` içinde, geçersiz iki kanıt `rejected_evidence` içinde | K3.1 |
| `06-gizli-bilgi` | `INC-507` | `all` | API anahtarı hiçbir çıktı dosyasında yok | K3.2 |

Bu koşular testlere de çevrilebilir; o zaman `pytest` hepsini birlikte çalıştırır.
