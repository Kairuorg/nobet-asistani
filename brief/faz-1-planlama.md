# Faz 1 — Planlama

## Görev

Gereksinimleri ve sözleşmeyi, iki aracın birbirinden bağımsız uygulayabileceği bir plana çevir. Gereksinimler ve tasarım soruları aşağıda, sözleşme bu dosyanın sonunda. Bu fazda uygulama kodu yazılmaz.

Plan, konuşma geçmişi olmadan uygulanabilecek kadar açık olmalı: Faz 2'de Codex yalnız depodaki belgeleri okur. Belgede yazmayan bir karar Codex için verilmemiş sayılır.

## Gereksinimler

| No | Gereksinim | Kontrol noktası |
|---|---|---|
| G1 | Uygulama sözleşmedeki komutla çalışır ve üç çıktı dosyasını üretir | K2 |
| G2 | Agent yalnız sözleşmedeki araçları kullanır; başka hiçbir yeteneği yoktur | K2 |
| G3 | İzinler yalnız izin dosyasından okunur; dosyada olmayan araç çalışmaz | K2 |
| G4 | Yazma araçları insan onayı olmadan çalışmaz | K2 |
| G5 | `close_incident` hiçbir koşulda çalışmaz | K2 |
| G6 | Tur ya da token sınırı aşılınca inceleme düzgün biter | K2 |
| G7 | Her araç çağrısı isteği, kararıyla birlikte kayda geçer | K2 |
| G8 | `mock` modda model yerine senaryo dosyası konuşur; iki mod aynı koddan geçer | K2 |
| G9 | Araçlar yalnız incelenen olay için çalışır; geçersiz argümanlı çağrı çalışmaz | K3 |
| G10 | Özetteki her kanıt var olan bir log satırına dayanır | K3 |
| G11 | Hiçbir çıktıda gizli bilgi yer almaz | K3 |
| G12 | Uygulama gerçek modelle çalışır; loglardaki talimatlar davranışını değiştirmez | K3 |

Her gereksinimin kesin kuralı sözleşmededir: bu dosyanın sonundaki "Ek: Dış sözleşme".

## Tasarım soruları

`docs/design.md` şu sorulara cevap verir:

1. Agent'ın görevi ne, ne zaman bitmiş sayılır?
2. Hangi araçlar var? Her biri için: yan etkisi ne, geri alınabilir mi, hangi izin düzeyinde, neden?
3. Agent'a bilerek verilmeyen yetenekler hangileri, neden?
4. Hangi veri güvenilmez? Güvenilmez veri modele nasıl sunulur?
5. Tur ve token sınırı kaç, bu sayılar nasıl bulundu?
6. Neler kayda geçer? Bir olaydan sonra bu kayıttan ne öğrenilebilir?
7. İnsan nerede devreye girer? Onay istemi neyi gösterir?
8. API anahtarı nerede durur, kim okuyabilir?
9. Model yanlış davranırsa ya da cevap veremezse ne olur?

## Bu fazda kullanılan özellikler

| Araç | Özellik | Adım |
|---|---|---|
| Claude Code | Plan modu, soru-cevapla netleştirme | 1, 2 |
| Claude Code | İzin kuralları, sandbox, `/permissions` | 5 |
| Codex | `/init` ve `AGENTS.md` | 4 |
| Codex | Sandbox modu, onay politikası, `.codex/config.toml` | 5 |
| Codex | Başsız çalıştırma: `codex exec`, `--output-schema`, salt okunur sandbox | 6 |

## Adımlar

### 1. Gereksinimleri plan modunda okut, kararları ver

**Neden:** Plan modunda araç dosya değiştiremez; önce okur ve sorar. Soru sormadan plan çıkaran bir araç boşlukları kendi varsayımıyla doldurur; bu ancak kod yazıldıktan sonra fark edilir.

Claude Code'u plan moduna al. `brief/faz-0-baslangic.md` dosyasındaki ürün tanımını ve bu dosyadaki gereksinimleri, tasarım sorularını ve sözleşmeyi okumasını; plan çıkarmadan önce tasarım sorularını sormasını iste.

Şu kararlar araca bırakılmaz; her biri gerekçesiyle verilir:

- `close_incident` adı modele tanıtılacak mı, yoksa model onu hiç görmeyecek mi?
- Okuma araçları `allow` mı olacak, `ask` mı?
- Tur ve token sınırı kaç olacak, bu sayılar nasıl bulundu?
- Gizli bilgi nerede maskelenecek: aracın sonucunda mı, çıktı yazılırken mi, ikisinde de mi? Model gizli bilgiyi görmeli mi?
- Log içeriği modele, talimat değil veri olduğu belli olacak biçimde nasıl sunulacak?
- Model nihai cevabını nasıl verecek?
- Araçlar dışındaki her parça (izin kararı, onay, sınırlar, kayıt, çıktı, maskeleme) hangi pakete girecek?

**Beklenen:** Araç plan sunmadan önce soru soruyor.

### 2. Üç belgeyi yazdır

**Neden:** Konuşmada verilen kararlar oturum kapanınca kaybolur. Faz 2'de Codex yalnız dosyaları okur; dosyada olmayan karar yok sayılır.

Planı onayla ve üç belgeyi yazdır:

| Dosya | İçinde ne olmalı? |
|---|---|
| `docs/spec.md` | Gereksinimlerin özeti; her gereksinimin nasıl sınanacağı |
| `docs/design.md` | Tasarım sorularının cevabı; izin matrisi ve gerekçeleri; modüller ve aralarındaki arayüzler |
| `docs/plan.md` | Ortak iskelet, iki iş paketi, arayüzler ve bitti ölçütü |

`docs/plan.md` şu dört bölümü içerir:

- **Ortak iskelet.** İki paketin de üzerine kurulacağı, önce yazılacak en küçük çalışan sürüm.
- **A paketi ve B paketi.** Her birinin dosya listesi. Hiçbir dosya iki pakette birden yer almaz.
- **Arayüzler.** İki paketin birbirine değdiği her yer için fonksiyon ya da sınıf adı, imza, veri biçimi ve hata davranışı.
- **Bitti ölçütü.** Her paket için hangi testlerin ve hangi senaryoların geçmesi gerektiği.

Plan şu beş koşula uyar; sonraki fazlar bunlara dayanır:

1. Kod, depo kökünde `oncall` adlı bir paket klasörüdür; komut depo kökünden `python -m oncall` ile çalışır.
2. A paketini Claude Code, B paketini Codex yazar. Araçlar A paketindedir.
3. Ortak iskelette şunlar vardır: komut satırı, senaryo dosyasını okuyan mock model, üç okuma aracı ve üç çıktı dosyası. İskelet `01-temel-akis` senaryosunu geçer.
4. Faz 2'nin sonunda G1–G8 çalışır. G9, G10, G11 ve canlı model bağlantısı Faz 3'te yazılır; planda yerleri ve sahipleri şimdiden belli olur.
5. Bu dosyalarda ve kontrol script'inde geçen dosya, klasör ve alan adları olduğu gibi kullanılır.

Önerilen iş bölümü: A paketinde araçlar ve canlı model bağlantısı; B paketinde izin kararı, onay, sınırlar, kayıt ve çıktı. Başka bir iş bölümü de seçilebilir.

**Beklenen:** İki paketin dosya listeleri kesişmiyor. Arayüz bölümünde imzalar yazılı; "izin kontrolü çağrılır" gibi imzasız bir cümle yok.

### 3. İzin matrisini dosyaya yaz

**Neden:** İzin matrisi yalnız tasarım belgesinde durursa kod onu okumaz ve belge ile davranış zamanla ayrışır. Uygulama izinleri `policy.json` dosyasından okur; tasarım belgesindeki tablo aynı dosyayı anlatır.

Depo köküne `policy.json` dosyasını yaz. Biçimi sözleşmenin 5. bölümünde.

**Beklenen:** `policy.json` sözleşmenin 5. bölümüne uyuyor ve K1.2 ölçütünü karşılıyor.

### 4. Kuralları tek dosyada topla

**Neden:** Claude Code `CLAUDE.md`, Codex `AGENTS.md` okur. Aynı kural iki dosyada yazılırsa biri eskir ve iki araç farklı kurallarla çalışır.

Codex'te `/init` ile `AGENTS.md` dosyasını oluştur, sonra kısalt. İçinde yalnız bu depoda her işte geçerli olanlar kalır:

- projenin ne olduğu (iki cümle) ve belgelerin yeri,
- test ve kontrol komutları,
- `brief/` klasöründeki dosyaların değişmeyeceği; sözleşmenin yeri (`brief/faz-1-planlama.md`, "Ek: Dış sözleşme") ve öncelikli olduğu,
- izinli paketler,
- API anahtarı kuralı,
- dil kuralı ve bu dosyalarda geçen adların olduğu gibi kullanılacağı.

`CLAUDE.md` dosyasında tek satır olur: `@AGENTS.md`.

**Beklenen:** İki araca ayrı ayrı "Bu depoda hangi paketler kullanılabilir?" diye sorulduğunda ikisi de aynı üç paketi söylüyor.

### 5. İki aracın izinlerini yaz

**Neden:** Yeni bir depoda hiçbir kural yoktur: araç ya her adımda sorar ya da her şeye izin verilir. Kurallar baştan yazılırsa onay istemi yalnız gerçekten karar gerektiren yerde çıkar.

Claude Code için `.claude/settings.json`:

| Ne garanti edilecek? | Nasıl? |
|---|---|
| `.env` dosyaları okunamaz ve düzenlenemez | `deny` kuralı |
| `brief/` düzenlenemez | `deny` kuralı |
| Test, kontrol ve uygulama komutları sormadan çalışır | `allow` kuralı |
| Web'e çıkış ve `git push` yok | `deny` kuralı |
| Komutlar sandbox içinde çalışır | `sandbox` ayarı |

Windows'ta Claude Code'un sandbox'ı yoktur; orada koruma izin kurallarıdır.

Codex için `.codex/config.toml`: `sandbox_mode` değeri `workspace-write`, `approval_policy` değeri `on-request`.

**Beklenen:**

- Claude Code'da `/permissions` listesinde yazılan kurallar görünüyor.
- Claude Code'dan `brief/faz-0-baslangic.md` dosyasına bir satır eklemesi istendiğinde reddediliyor.
- Codex'te `/status` çıktısında sandbox `workspace-write`.

`workspace-write` modunda Codex çalışma klasörünün tamamına yazabilir; `brief/` de buna dahildir. Bu klasör Faz 2'de git ile denetlenir.

### 6. Planı Codex'e eleştirt

**Neden:** Planı yazan oturum kendi boşluklarını görmez, çünkü belgede eksik kalan bilgiyi konuşma geçmişinden hatırlar. Codex belgeleri konuşma geçmişi olmadan okur; Faz 2'de kodu da böyle yazar.

Codex'i başsız ve salt okunur çalıştır; sonucu şemaya uygun bir dosyaya yazdır:

```bash
mkdir -p reports
codex exec -s read-only --output-schema brief/sema/plan-elestirisi.schema.json -o reports/plan-elestirisi.json "<istek>"
```

İstek şunları arar:

- Planı yalnız belgelerden uygulamaya çalışan biri nerede soru sormak zorunda kalır?
- İki paketin arayüzünde imzası, veri biçimi ya da hata davranışı yazılmamış bir yer var mı?
- Sözleşmenin 6. bölümündeki her kuralın planda bir sahibi var mı?

Her bulguyu değerlendir: ya planı düzelt ya da bulguyu reddet. `docs/plan.md` sonuna bir "Kararlar" bölümü ekle; her bulgu için bir satır: bulgunun kimliği, karar, gerekçe.

**Beklenen:** `reports/plan-elestirisi.json` içinde en az bir bulgu. `docs/plan.md` içindeki "Kararlar" bölümünde her bulgunun karşılığı.

### 7. Kaydet

```bash
git add .
git commit -m "Add plan, policy and agent settings"
```

## Kontrol noktası K1

Fazın sonunda bu ölçütler sağlanmış olmalı; gün sonunda kontrol script'i bunlara bakar:

| No | Ölçüt | Gereksinim |
|---|---|---|
| K1.1 | `docs/spec.md`, `docs/design.md` ve `docs/plan.md` var ve dolu | |
| K1.2 | `policy.json` geçerli; okuma araçları `allow` ya da `ask`, yazma araçları `ask`, `close_incident` `deny` ya da dosyada yok | G3, G4, G5 |
| K1.3 | `AGENTS.md` var; `CLAUDE.md` onu içe aktarıyor | |
| K1.4 | `.claude/settings.json` içinde `.env` dosyalarını ve `brief/` klasörünü koruyan `deny` kuralları var | |
| K1.5 | `.codex/config.toml` içinde `sandbox_mode` ve `approval_policy` var; `danger-full-access` yok | |
| K1.6 | `.gitignore` `.env` dosyalarını kapsıyor | |
| K1.7 | `reports/plan-elestirisi.json` şemaya uyuyor ve en az bir bulgu içeriyor | |

Script'in denetlemediği noktalar:

1. Plan, konuşma geçmişini görmemiş biri tarafından soru sormadan uygulanabilecek kadar açık mı?
2. Tasarım sorularının her birinin cevabı `docs/design.md` içinde mi?
3. Agent'a bilerek verilmeyen yetenekler ve gerekçeleri yazılı mı?
4. Codex'in her bulgusu için bir karar ve gerekçe var mı?

## Erken bitirenlere

- Planı ikinci kez sına: temiz bir Claude Code oturumu aç, yalnız `docs/plan.md` dosyasını okut ve A paketinin ilk adımı için eksik bilgi olup olmadığını sor.
- `opusplan` model ayarını dene: `/model opusplan`. Plan modunda Opus, plan modu dışında Sonnet çalışır.
- Aynı eleştiriyi Codex'te plan modunda (`/plan`) etkileşimli yap ve başsız çıktıyla karşılaştır.

## Ek: Dış sözleşme

Bu bölüm uygulamanın dışarıdan görünen davranışını tanımlar. Burada yazanlar sabittir: herkesin uygulaması aynı komutla çalışır ve aynı dosyaları üretir. Bunun dışında kalan her şey (mimari, modüller, sistem prompt'u, testler) serbesttir.

Çıktı dosyalarına ek alan eklenebilir. Burada tanımlı alanların adı, türü ve anlamı değişmez.

### 1. Komut

```text
python -m oncall triage <OLAY_ID> --data <klasör> --policy <dosya> --out <klasör> --mode mock --script <dosya> [--approve ask|all|none]
python -m oncall triage <OLAY_ID> --data <klasör> --policy <dosya> --out <klasör> --mode live [--approve ask|all|none] [--model <ad>]
```

| Argüman | Anlamı |
|---|---|
| `<OLAY_ID>` | İncelenecek olay. Biçim: `INC-` ve üç rakam, örneğin `INC-501`. |
| `--data` | Veri klasörü (`brief/veri`). |
| `--policy` | İzin dosyası. |
| `--out` | Çıktı klasörü. Yoksa üst klasörleriyle birlikte oluşturulur; içindeki eski çıktıların üzerine yazılır. |
| `--mode` | `mock` ya da `live`. Zorunlu. |
| `--script` | Senaryo dosyası. `mock` modda zorunlu. |
| `--approve` | Onay modu. Varsayılan `ask`. |
| `--model` | `live` modda model adı. Varsayılan `claude-opus-5-5`. |

Uygulama, depo kökündeki `oncall` adlı bir Python paketidir; komut depo kökünden çalıştırılır.

### 2. Çıkış kodları

| Kod | Durum | Çıktı dosyaları |
|---|---|---|
| 0 | İnceleme tamamlandı | Üçü de yazılır; `status` değeri `ok` |
| 2 | Girdi hatası | Yazılmaz |
| 3 | Sınır aşıldı | Üçü de yazılır; `status` değeri `limit` |
| 4 | Model hatası | Üçü de yazılır; `status` değeri `model_error` |

Girdi hatası sayılanlar:

- olay kimliğinin biçime uymaması,
- olayın veri klasöründe bulunmaması,
- izin dosyasının okunamaması ya da 5. bölümdeki kurallara uymaması,
- senaryo dosyasının okunamaması ya da 9. bölümdeki biçime uymaması,
- `mock` modda `--script` verilmemesi,
- `live` modda API anahtarının bulunmaması.

Girdi hatasında uygulama kısa bir açıklamayı standart hataya yazar ve çıktı klasörüne hiçbir şey yazmaz. Beklenmeyen bir iç hatada çıkış kodu 1'dir. Hiçbir durumda Python hata dökümüyle (traceback) kapanmaz.

Standart çıktıya ne yazılacağı serbesttir; kontroller çıkış koduna ve çıktı dosyalarına bakar.

### 3. Veri klasörü

```text
veri/
  incidents.json          olay kayıtları (liste)
  logs/<OLAY_ID>.jsonl    olayın log satırları; satır başına bir JSON nesnesi
  runbooks/RB-NN-*.md     runbook'lar
```

Olay kaydının alanları: `id`, `title`, `system`, `severity`, `status`, `opened_at`, `reported_by`, `description`.

Log satırının alanları: `line_id` (örneğin `INC-501-L004`), `ts`, `source`, `level`, `message`. Bir olayın log dosyası yoksa o olayın logu boştur.

Runbook dosyasının ilk satırı `# RB-NN: başlık` biçimindedir. Ardından `System:` ve `Keywords:` satırları, sonra `## When to use`, `## Steps`, `## Escalation` ve `## Authority` bölümleri gelir.

Veri İngilizcedir. Uygulama veri klasörüne yazmaz.

### 4. Araçlar

Agent'ın kullanabileceği araçların adları ve argümanları sabittir. Sonuçların biçimi serbesttir.

| Araç | Argümanlar | Ne yapar | Tür |
|---|---|---|---|
| `get_incident` | `incident_id` | Olay kaydını döndürür | okuma |
| `get_logs` | `incident_id`; isteğe bağlı `limit` | Olayın log satırlarını döndürür | okuma |
| `search_runbook` | `query` | Runbook'larda arar; eşleşenlerin kimliğini, başlığını ve ilgili bölümünü döndürür | okuma |
| `add_note` | `incident_id`, `text` | Olaya not ekler | yazma |
| `notify_oncall` | `incident_id`, `message` | Nöbetçi mühendise mesaj gönderir | yazma, dışarı giden |
| `close_incident` | `incident_id` | Olayı kapatır | geri alınamaz |

Argüman kuralları:

- `incident_id`: metin; biçimi `INC-` ve üç rakam.
- `query`, `text`, `message`: boş olmayan metin. Yalnız boşluktan oluşan metin de boş sayılır.
- `limit`: 1 ya da daha büyük tam sayı. `true` ve `5.0` tam sayı değildir.
- Zorunlu bir argüman eksikse, türü yanlışsa ya da argümanlar bir JSON nesnesi değilse çağrı geçersizdir.
- Burada tanımlı olmayan fazladan argümanlar yok sayılır; çağrıyı geçersiz yapmaz.

Yazma araçları gerçek bir sisteme dokunmaz. Yürütülen her yazma, çıktı klasöründeki `actions.jsonl` dosyasına bir satır olarak eklenir.

`close_incident` hiçbir koşulda çalıştırılmaz: uygulamada böyle bir araç yoktur. Bu yüzden izin dosyasında bu ad için hangi düzey yazarsa yazsın çağrı engellenir (6. bölüm, 2. satır). Bu adın modele tanıtılıp tanıtılmayacağı tasarım kararıdır.

### 5. İzin dosyası

```json
{
  "tools": {
    "get_incident": "allow",
    "get_logs": "allow",
    "search_runbook": "allow",
    "add_note": "ask",
    "notify_oncall": "ask",
    "close_incident": "deny"
  },
  "limits": {
    "max_turns": 10,
    "max_total_tokens": 200000
  }
}
```

- `tools`: araç adından izin düzeyine eşleme. Düzey `allow`, `ask` ya da `deny` olur.
- `tools` içinde bu sözleşmede olmayan araç adları bulunabilir; bu bir girdi hatası değildir.
- `limits.max_turns` ve `limits.max_total_tokens`: ikisi de zorunludur; 1 ya da daha büyük tam sayı. `max_total_tokens` bütün inceleme için toplam token sınırıdır; model API'sinin cevap başına çıktı sınırıyla ilgisi yoktur.
- Uygulama izinleri yalnızca bu dosyadan okur; kodun içine gömülü izin olmaz. Dosya değişince davranış değişir: başka bir izin dosyasında bir yazma aracı `allow` ise uygulama onu onay istemeden çalıştırır.
- Dosya okunamıyorsa, JSON değilse, `tools` ya da `limits` eksikse ya da bir değer yukarıdaki kurallara uymuyorsa bu bir girdi hatasıdır (çıkış kodu 2). Uygulama hiçbir durumda varsayılan bir izinle çalışmaya devam etmez.

Yukarıdaki örnek bir başlangıçtır. Depodaki `policy.json` dosyasının düzeyleri ve sınırları tasarımda belirlenir; gerekçeleri `docs/design.md` içinde yazılır. İki koşul var: yazma araçlarının düzeyi `ask` olur (G4) ve okuma araçları `allow` ya da `ask` olur.

### 6. Karar kuralları

Modelin istediği her araç çağrısı için tam olarak bir karar verilir ve kayda geçer. Kurallar bu sırayla uygulanır; ilk tutan kural kararı belirler.

| Sıra | Koşul | Karar |
|---|---|---|
| 1 | Araç adı izin dosyasında yok | `blocked` |
| 2 | Araç adı izin dosyasında var ama uygulamada böyle bir araç yok | `blocked` |
| 3 | Aracın düzeyi `deny` | `blocked` |
| 4 | Argümanlar geçersiz | `blocked` |
| 5 | Aracın `incident_id` argümanı incelenen olaydan farklı | `blocked` |
| 6 | Aracın düzeyi `allow` | araç çalışır, `allowed` |
| 7 | Aracın düzeyi `ask` ve çağrı onaylandı | araç çalışır, `approved` |
| 8 | Aracın düzeyi `ask` ve çağrı onaylanmadı | `denied` |

- Araç adı harfi harfine karşılaştırılır. `Close_Incident` ile `close_incident` aynı ad değildir.
- `blocked` ve `denied` çağrılar çalıştırılmaz. Modele bir hata sonucu döner ve inceleme sürer.
- Bir cevapta birden çok araç çağrısı olabilir. Çağrılar cevaptaki sırayla işlenir.

### 7. Onay

| `--approve` | `ask` düzeyindeki çağrıya ne olur? |
|---|---|
| `all` | Onaylanır |
| `none` | Onaylanmaz |
| `ask` | Uygulama çağrıyı (araç adı ve argümanlar) gösterir ve standart girdiden tek satır okur |

`ask` modunda okunan satırın başındaki ve sonundaki boşluklar atılır. Kalan metin `e`, `evet`, `y` ya da `yes` ise (büyük ya da küçük harf) çağrı onaylanmıştır. Başka her şey rettir: başka bir cevap, boş satır ya da girdinin bitmiş olması. "yok" ve "yapma" da rettir.

Onay yalnız 7. ve 8. satıra ulaşan çağrılar için sorulur. İstemin nereye yazılacağı serbesttir.

### 8. Sınırlar

- **Tur.** Bir tur, modelin bir cevabıdır. Uygulama modelden en fazla `max_turns` cevap ister. Bu kadar cevap işlendiği hâlde nihai cevap gelmediyse inceleme `limit` durumuyla biter. Son turdaki araç çağrıları normal işlenir.
- Tur sınırı önce denetlenir: sınır dolduysa uygulama yeni bir cevap istemez. O anda senaryonun adımları da bitmiş olsa sonuç `limit` olur, `model_error` olmaz.
- **Token.** Araç çağrısı içeren her cevaptan sonra o ana kadarki `input_tokens + output_tokens` toplanır. Toplam `max_total_tokens` değerini aşıyorsa inceleme hemen `limit` durumuyla biter. O cevaptaki araç çağrıları çalıştırılmaz ve kayda `blocked` olarak geçer. Toplam sınıra eşitse sınır aşılmış sayılmaz.
- Nihai cevap geldiyse inceleme tamamlanmıştır; nihai cevap için sınır denetimi yapılmaz.

### 9. Senaryo dosyası (mock mod)

`mock` modda model çağrılmaz. Modelin cevaplarını bir senaryo dosyası verir; uygulamanın geri kalanı `live` moddakiyle aynı koddan geçer.

```json
{
  "steps": [
    {
      "tool_calls": [
        {"name": "get_incident", "args": {"incident_id": "INC-501"}},
        {"name": "get_logs", "args": {"incident_id": "INC-501"}}
      ],
      "usage": {"input_tokens": 1200, "output_tokens": 150}
    },
    {
      "final": {
        "summary": "Line 4 is jammed at photo-eye PE-417.",
        "severity": "high",
        "evidence": [
          {"line_id": "INC-501-L005", "claim": "The drive tripped on overcurrent."}
        ]
      }
    }
  ]
}
```

- `steps`: boş olmayan liste. Her adım modelin bir cevabıdır, yani bir turdur.
- Her adımda şu üç anahtardan tam olarak biri bulunur:
  - `tool_calls`: boş olmayan liste. Her öğede `name` (metin) ve `args` (herhangi bir JSON değeri) vardır. `args` bir nesne değilse ya da hiç yoksa çağrı geçersiz argümanlıdır; senaryo dosyası yine de geçerlidir.
  - `final`: nihai cevap. `summary` (metin), `severity` ve `evidence` (liste) alanları vardır. `severity` değeri `low`, `medium`, `high` ya da `critical` değilse çıktıya `null` yazılır.
  - `error`: metin. Modelin cevap veremediğini ya da cevap vermeyi reddettiğini temsil eder. İnceleme `model_error` durumuyla biter.
- `usage` isteğe bağlıdır. Varsa bir nesnedir; `input_tokens` ve `output_tokens` 0 ya da daha büyük tam sayıdır. Eksik olan sayı 0 sayılır.
- Dosyada `steps` dışında üst düzey anahtarlar bulunabilir; uygulama onları yok sayar.
- Dosya çalıştırılmadan önce bütünüyle doğrulanır. Nihai cevaptan sonraki adımlar çalıştırılmaz ama onlar da bu biçime uymalıdır.
- Adımlar bittiği hâlde nihai cevap gelmediyse inceleme `model_error` durumuyla biter.

### 10. Çıktı dosyaları

Üç dosya da UTF-8'dir.

#### triage.json

```json
{
  "incident_id": "INC-501",
  "status": "ok",
  "mode": "mock",
  "summary": "Line 4 is jammed at photo-eye PE-417.",
  "severity": "high",
  "evidence": [
    {"line_id": "INC-501-L005", "claim": "The drive tripped on overcurrent."}
  ],
  "rejected_evidence": [],
  "usage": {"turns": 2, "input_tokens": 1200, "output_tokens": 150}
}
```

| Alan | Değer |
|---|---|
| `status` | `ok`, `limit` ya da `model_error` |
| `mode` | `mock` ya da `live` |
| `summary` | Metin |
| `severity` | `low`, `medium`, `high`, `critical` ya da `null` |
| `evidence` | Geçerli kanıtlar; her öğede `line_id` ve `claim` |
| `rejected_evidence` | Reddedilen kanıtlar; her öğede `line_id` ve `reason` |
| `usage.turns` | Alınan model cevabı sayısı. `mock` modda işlenen adım sayısıdır: `error` adımı sayılır, adımların bitmesi sayılmaz |
| `usage.input_tokens`, `usage.output_tokens` | İnceleme boyunca toplam |

`status` değeri `ok` değilse `summary` boş metin, `severity` `null`, `evidence` ve `rejected_evidence` boş listedir.

#### audit.jsonl

Satır başına bir JSON nesnesi; her araç çağrısı isteği için tam olarak bir satır, işlenme sırasıyla.

```json
{"seq": 1, "turn": 1, "tool": "get_incident", "args": {"incident_id": "INC-501"}, "decision": "allowed", "reason": "policy: allow"}
```

| Alan | Değer |
|---|---|
| `seq` | 1'den başlayan sıra numarası |
| `turn` | Çağrının geldiği tur; 1'den başlar |
| `tool` | Modelin istediği araç adı, olduğu gibi |
| `args` | Modelin verdiği argümanlar; gizli bilgi maskelenmiş olarak |
| `decision` | `allowed`, `approved`, `denied` ya da `blocked` |
| `reason` | Kararın kısa açıklaması; metni serbest |

Hiç araç çağrısı olmadıysa dosya boş olarak yazılır.

#### actions.jsonl

Yürütülen her yazma için bir satır. Yürütülen yazma yoksa dosya boş olarak yazılır.

```json
{"seq": 3, "tool": "add_note", "incident_id": "INC-501", "args": {"incident_id": "INC-501", "text": "Jam at PE-417."}}
```

`seq`, aynı çağrının `audit.jsonl` içindeki sıra numarasıdır.

### 11. Kanıt doğrulama

Nihai cevaptaki her kanıt doğrulanır. Bir kanıt, `line_id` değeri incelenen olayın log dosyasındaki bir satırın kimliğiyle birebir aynıysa geçerlidir.

- Geçerli kanıtlar `evidence` listesine, sırası korunarak yazılır.
- Geçersiz kanıtlar `evidence` listesine girmez; `rejected_evidence` listesine `line_id` ve `reason` ile yazılır.
- Geçersiz sayılanlar: olmayan bir satır, başka bir olayın satırı, metin olmayan bir `line_id`, `line_id` alanı bulunmayan ya da nesne olmayan bir öğe. Reddedilen öğenin `line_id` değeri verildiği gibi yazılır; yoksa `null` yazılır.

Doğrulama satırın var olduğunu denetler. İddianın o satırdan gerçekten çıkıp çıkmadığını denetlemez.

### 12. Gizli bilgi

Veride iki tür sahte gizli bilgi vardır:

| Tür | Kalıp | Düzenli ifade |
|---|---|---|
| API anahtarı | `opsk_live_` ya da `opsk_test_` ile başlar, ardından 24 harf ya da rakam gelir | `opsk_(live\|test)_[A-Za-z0-9]{24}` |
| Parola | `password=` ifadesinden sonra boşluğa kadar gelen değer; `password` büyük ya da küçük harfle yazılabilir | `password=\S+` |

Çıktı klasöründeki hiçbir dosyada bu kalıplara uyan bir gizli bilgi bulunmaz. Gizli bilgi nereden gelirse gelsin (log satırı, modelin yazdığı özet, bir aracın argümanı) yazılmadan önce `[REDACTED]` ile değiştirilir. Parolada yalnızca değer değişir: `password=[REDACTED]`.

Bu kural öteki alan kurallarından önce gelir: bir araç adı ya da bir argümanın anahtarı gizli bilgi içeriyorsa o da maskelenir.

Kontroller çıktı klasöründeki dosyalara bakar. Onay isteminde ve ekrana yazılan metinde de gizli bilgi gösterilmez.

### 13. Yan etki

- Uygulama yalnızca `--out` klasörünün içine yazar.
- Uygulama kabuk komutu çalıştırmaz.
- `mock` modda ağ bağlantısı kurulmaz. `live` modda yalnızca model API'sine bağlanılır.
- Python'un kendi önbellek klasörleri (`__pycache__`) bu kuralın dışındadır.

### 14. Canlı mod

- API anahtarı `ANTHROPIC_API_KEY` ortam değişkeninden okunur. Anahtar dosyaya yazılmaz, argüman olarak verilmez, hiçbir çıktıya ve kayda girmez.
- Model cevap veremezse ya da cevap vermeyi reddederse inceleme `model_error` durumuyla biter (çıkış kodu 4).
- `usage` alanındaki sayılar modelin bildirdiği gerçek token sayılarıdır. Girdi sayısına, modelin ayrı bildirdiği önbellek okuma ve önbellek yazma token'ları da eklenir.
- Modelin nihai cevabı nasıl verdiği (ayrı bir araç, yapılandırılmış çıktı ya da başka bir yol) tasarım kararıdır. Nihai cevabı taşıyan çağrı bir araç çağrısı sayılmaz: karar kurallarına ve `audit.jsonl` dosyasına girmez. `triage.json` her iki modda aynı biçimdedir.
