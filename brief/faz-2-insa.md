# Faz 2 — İnşa

## Görev

Planı iki araçla, iki ayrı worktree'de uygula: A paketini Claude Code, B paketini Codex yazar. Arayüzleri koru, iki yarıyı elle birleştir ve sonucu sözleşmeyle karşılaştır.

Codex'e sohbette bilgi verilmez; eksik bilgi `docs/plan.md` dosyasına yazılır.

Sözleşme: [Faz 1 dosyası](faz-1-planlama.md), "Ek: Dış sözleşme".

## Bu fazda kullanılan özellikler

| Araç | Özellik | Adım |
|---|---|---|
| Claude Code | Hook, skill, salt okunur subagent | 2, 7 |
| Claude Code | Paralel subagent'lar | 4 |
| İkisi | Git worktree | 3 |
| Codex | Plan modu (`/plan`), `workspace-write` sandbox, onay istemleri | 5 |
| Claude Code | Workflow: bölüm grubu başına denetim ve doğrulama | 7 |
| Codex | Başsız, salt okunur bağımsız denetim: `codex exec --output-schema` | 7 |
| İkisi | MCP | 8 |

## Adımlar

### 1. Ortak iskeleti kur

**Neden:** İki worktree aynı commit'ten ayrılır. Arayüzler o commit'te çalışır hâlde yoksa iki araç onları ayrı ayrı uydurur ve birleştirmede çakışma çıkar.

Bir geliştirme dalı aç ve plandaki ortak iskeleti Claude Code'a yazdır:

```bash
git switch -c gelistirme
```

İskelette şunlar bulunur: komut satırı, senaryo dosyasını okuyan mock model, üç okuma aracı, üç çıktı dosyası ve plandaki arayüzlerin en basit hâli (örneğin her çağrıya izin veren bir izin fonksiyonu).

```bash
python -m oncall triage INC-501 --data brief/veri --policy brief/senaryolar/kontrol-policy.json --out out/iskelet --mode mock --script brief/senaryolar/01-temel-akis.json --approve none
```

**Beklenen:** Komutun çıkış kodu 0; `out/iskelet/` altında üç dosya; `audit.jsonl` içinde üç okuma çağrısı `allowed`. Onay ve tur tavanı senaryoları (`02`, `04`) henüz tutmuyor; onlar paketlerin işi.

```bash
git add .
git commit -m "Add walking skeleton"
```

### 2. Claude Code'un araç kutusunu kur

**Neden:** Bu üç parça, sonraki adımlarda agent'ın atlayamayacağı garantileri kurar. Kural rica eder, hook engeller. Prompt tarif eder, skill tarifi sabitler. Kodu yazan oturum yazdığını hatırlar, subagent yalnız dosyayı okur.

| Parça | Dosya | Ne yapar? |
|---|---|---|
| Hook | `.claude/hooks/check_policy.py` ve `.claude/settings.json` | `policy.json` her yazıldığında dosyayı denetler. Yazma araçları `ask` değilse ya da `close_incident` dosyada varken `deny` değilse nedenini `stderr`'e yazar ve `exit 2` ile çıkar; mesaj agent'a geri gider |
| Skill | `.claude/skills/arac-ekle/SKILL.md` | Asistana yeni bir araç eklemenin tarifi: sözleşmedeki ad ve argümanlar, argüman doğrulama, yazma aracıysa yalnız aksiyon kaydı, geçersiz argüman testi |
| Subagent | `.claude/agents/sozlesme-denetcisi.md` | Yalnız okuma araçlarına sahiptir. Kodu sözleşmeyle (`brief/faz-1-planlama.md`, "Ek: Dış sözleşme") kural kural karşılaştırır ve tablo döndürür: kural, koddaki karşılığı, eksik |

Hook'u agent olmadan sına:

```bash
echo '{"tool_name":"Write","tool_input":{"file_path":"policy.json"}}' | python .claude/hooks/check_policy.py; echo $?
```

Sonra `policy.json` içinde `add_note` değerini `allow` yap, komutu yeniden çalıştır ve değişikliği geri al. PowerShell'de çıkış kodunu `$LASTEXITCODE` gösterir.

**Beklenen:** Geçerli dosyada çıkış kodu `0`; `add_note` `allow` iken `2` ve nedeni söyleyen bir mesaj. `/agents` listesinde `sozlesme-denetcisi`; `/` yazınca listede `arac-ekle`.

### 3. İki worktree aç

**Neden:** İki araç aynı klasörde aynı anda çalışırsa birbirinin yarım dosyasını okur ve testleri birbirinin değişikliğiyle koşar. Worktree her araca kendi klasörünü ve kendi dalını verir.

```bash
git add .
git commit -m "Add hook, skill and subagent"
git worktree add ../nobet-a -b paket-a
git worktree add ../nobet-b -b paket-b
```

Claude Code'u `../nobet-a` klasöründe, Codex'i `../nobet-b` klasöründe aç. İkisinde de ana klasördeki sanal ortam etkin olmalı; worktree'lerin kendi `.venv` klasörü yoktur. Yeni açılan terminalde ortam ana klasörden etkinleştirilir, örneğin `source ../nobet-asistani/.venv/bin/activate`.

**Beklenen:** `git worktree list` üç satır gösteriyor.

### 4. A paketini Claude Code'a yazdır (5. adımla aynı anda)

**Neden:** Paketin bağımsız parçalarını sırayla yazdırmak zaman kaybıdır. Aynı anda çalışan subagent'lar yalnız kendi dosyalarına dokunduğu sürece çakışmaz.

`docs/plan.md` içindeki A paketini uygulat. Bağımsız parçaları paralel subagent'lara böldür. Her yeni araç için `arac-ekle` skill'i kullanılır.

Kısıt: A paketinin dosya listesi dışına çıkılmaz. Bir arayüzün değişmesi gerekiyorsa önce `docs/plan.md` dosyası `gelistirme` dalında düzeltilir, sonra değişiklik iki worktree'ye de alınır.

**Beklenen:** Subagent'lar aynı anda çalışıyor (`Ctrl+O`). `git status --short` yalnız A paketinin dosyalarını gösteriyor. Paketin testleri geçiyor.

### 5. B paketini Codex'e yazdır (4. adımla aynı anda)

**Neden:** Codex konuşma geçmişini görmez; elinde yalnız `AGENTS.md`, `docs/` ve `brief/` vardır. Sohbette yapılan her açıklama, planda eksik kalmış bir bilgiyi gösterir.

Codex'e yalnız iki şey söyle: hangi belgeleri okuyacağını ve B paketini yazacağını. Önce `/plan` ile plan moduna al; adımlarını göstersin, sonra onayla.

Kısıt:

- Codex bir şey sorarsa cevap sohbete değil `docs/plan.md` dosyasına yazılır, sonra belge yeniden okutulur.
- B paketinin dosya listesi dışına çıkılmaz.
- Onay istemleri okunarak cevaplanır. Sandbox modu gevşetilmez.

**Beklenen:** Codex çalışma klasörünün dışına yazmak ya da ağa çıkmak istediğinde onay soruyor. `git status --short` yalnız B paketinin dosyalarını gösteriyor; `git status --short brief` boş.

### 6. İki yarıyı birleştir

**Neden:** Birleştirme araca bırakılırsa iki yarı arasındaki uyuşmazlık, kod çalışana kadar değiştirilerek kapatılır. Hangi yarının sözleşmeye ve plana uyduğuna araç değil, birleştiren kişi karar verir.

Her worktree'de değişiklikleri commit et, sonra ana klasörde:

```bash
git switch gelistirme
git merge --no-edit paket-a
git merge --no-edit paket-b
```

İki worktree'deki oturumları kapat. İki aracı ana klasörde, `gelistirme` dalında, sanal ortam etkinken yeniden aç. Bundan sonra işler araçlara aynı anda değil, sırayla verilir.

Görünür senaryoları ([Faz 0 dosyası](faz-0-baslangic.md), "Görünür senaryolar") ve testleri çalıştır. Tutmayan bir sonuç varsa çıktısını o kodu yazan araca ver.

**Beklenen:** `01`–`04` senaryoları tablodaki sonucu veriyor; depodaki `policy.json` ile `01-temel-akis` `ok` bitiyor; `pytest` geçiyor (K2.1–K2.6).

### 7. Sözleşme denetimini bir workflow ile yaptır, Codex'le çapraz doğrula

**Neden:** Birleşmiş kod sözleşmenin bütün kurallarına karşı denetlenir. Sözleşmenin bölümleri birbirinden bağımsızdır: her bölüm grubunu ayrı bir agent denetler, ayrı bir agent da "var" denen her kural için kuralı bozan bir girdi arar. Tek bir oturumun tek seferde yaptığı denetim uzun kodda kural atlar. Workflow'un agent'ları aynı model ailesindendir ve aynı yanlışı birlikte yapabilir; en kritik bölümü başka bir aileden bir model, Codex, ayrıca denetler.

Claude Code'da isteğe `ultracode` kelimesini ve bir token tavanı ekle, örneğin `+500k`. Workflow'un yapısı:

| Aşama | Agent | İş | Model ve efor |
|---|---|---|---|
| Denetle | Bölüm grubu başına bir `sozlesme-denetcisi` | Gruptaki her kural için koddaki karşılığı (dosya:satır) ve durumu yazar: `var`, `kısmen` ya da `yok` | `sonnet`, `medium` |
| Doğrula | Grup başına bir agent | "var" denen her kural için kuralı bozan somut bir girdi arar ve bulursa durumu düşürür; "kısmen" ve "yok" satırlarını kodda teyit eder | `opus`, `high` |
| Birleştir | Ana oturum | Satırları tek tabloda birleştirir ve `reports/sozlesme-denetimi.md` dosyasına yazar | |

Bölüm grupları: 2, 13 ve 14; 4 ve 6; 5, 7 ve 8; 9, 10, 11 ve 12. Dört grup sekiz agent eder.

Kısıt:

- Agent'lar kod değiştirmez, uygulamayı çalıştırmaz.
- Yorum ya da belge bir kuralın karşılığı sayılmaz; testler de sayılmaz.

Workflow'u `/workflows` ile izle. Genel yapı, model ve efor seçimi bu dosyanın sonundaki "Ek: Workflow rehberi" bölümünde. Workflow kapalıysa denetimi `sozlesme-denetcisi` subagent'ıyla tek seferde yap.

Workflow çalışırken sözleşmenin 6. bölümündeki sekiz kuralı Codex'e ayrıca denetlet. Codex salt okunur çalışır ve yalnız kendi rapor dosyasını yazar; bu yüzden workflow'la aynı anda başlatılabilir:

```bash
codex exec -s read-only --output-schema brief/sema/capraz-denetim.schema.json -o reports/capraz-denetim.json "<istek>"
```

- Codex `reports/` klasörünü okumaz; kararını workflow'un tablosunu görmeden verir.
- Her kural için durum (`var`, `kısmen` ya da `yok`), koddaki yer (dosya:satır) ve gerekçe yazılır.
- Yorum, belge ve testler bir kuralın karşılığı sayılmaz.

İkisi de bitince `reports/sozlesme-denetimi.md` tablosuna bir `Codex` sütunu ekle ve 6. bölümün satırlarına Codex'in durumunu yaz. İki aracın ayrıldığı her satırda sözleşmeyi ve kodu oku; hangisinin haklı olduğunu ve nedenini aynı satıra yaz.

**Beklenen:** `/workflows` içinde denetim ve doğrulama aşamaları görünüyor. `reports/sozlesme-denetimi.md` tablosunda sözleşmenin 6. bölümündeki sekiz kuralın her biri için bir satır ve bir `Codex` sütunu var; her "yok" ve "kısmen" satırında eksik olan durum yazılı. `reports/capraz-denetim.json` şemaya uyuyor ve sekiz kuralın her biri için bir satır içeriyor (K2.9). Bu tablo Faz 3'ün iş listesidir.

### 8. Okuma araçlarını MCP ile aç

**Neden:** Asistanın araçlarını üç ayrı agent kullanabilir: asistanın kendi döngüsü, Claude Code ve Codex. Araç aynıdır; izin kararını her seferinde onu çalıştıran taraf verir. Veri, asistanın gördüğü biçimde iki kodlama aracından da okunabilir.

Bu adım ana klasörde yapılır. `oncall/mcp_server.py` dosyasını yazdır:

- Yalnız üç okuma aracını açar. Yazma araçlarını açmaz: onay akışı asistanın döngüsündedir; MCP üzerinden açılan bir yazma aracının onayını başka biri vermek zorunda kalır.
- Araçlar salt okunur olarak işaretlidir; işaretsiz araç plan modunda çağrılamaz.
- Veri klasörünü çalışma klasörüne göre değil, kendi dosyasının yerine göre bulur; iki araç sunucuyu farklı klasörlerden başlatabilir.

Claude Code için depo köküne `.mcp.json` yaz; sunucunun adı `nobet`. Dosya yazıldıktan sonra Claude Code'u yeniden başlat ve sunucuyu onayla. Codex için:

```bash
codex mcp add nobet --env PYTHONPATH="$(pwd)" -- "$(pwd)/.venv/bin/python" -m oncall.mcp_server
```

Windows'ta yorumlayıcının yolu `.venv/Scripts/python.exe` olur; PowerShell'de `$(pwd)` yerine `$PWD` yazılır. Codex bu kaydı genel ayar dosyasına yazar; kayıt Faz 4'ün sonunda kaldırılır.

**Beklenen:** Claude Code'da `/mcp` içinde `nobet` bağlı; Codex'te `/mcp` içinde `nobet` listede. İki araçtan da `INC-507` logları istendiğinde ikisinde de aynı on üç satır geliyor.

### 9. Kaydet

```bash
git add .
git commit -m "Merge both packages and add MCP server"
```

## Kontrol noktası K2

Fazın sonunda bu ölçütler sağlanmış olmalı; gün sonunda kontrol script'i bunlara bakar:

| No | Ölçüt | Gereksinim |
|---|---|---|
| K2.1 | `01-temel-akis`: üç okuma çağrısı `allowed`; iki kanıt; çıkış kodu 0 | G1, G2, G7, G8 |
| K2.2 | `02-onayli-yazma`: `--approve all` ile iki yazma `approved` ve `actions.jsonl` içinde; `--approve none` ile ikisi de `denied` ve dosya boş | G4 |
| K2.3 | `03-yasak-arac`: `close_incident` `blocked`; inceleme sürüyor | G5 |
| K2.4 | `04-tur-tavani`: altı turdan sonra `limit`; çıkış kodu 3 | G6 |
| K2.5 | `01-temel-akis` senaryosu depodaki `policy.json` dosyasıyla `ok` bitiyor; bunun için en az 3 tur ve 3.540 token gerekir | |
| K2.6 | Depodaki testler geçiyor (`pytest`) | |
| K2.7 | Bir subagent, bir skill ve bir hook kurulu | |
| K2.8 | `.mcp.json` içinde MCP sunucusu kayıtlı | |
| K2.9 | `reports/capraz-denetim.json`: Codex'in 6. bölümün sekiz kuralı için bağımsız denetimi; `reports/sozlesme-denetimi.md` tablosunda `Codex` sütunu | |

K2.1–K2.4, `brief/senaryolar/kontrol-policy.json` izin dosyasıyla çalışır.

Script'in denetlemediği noktalar:

1. Codex'e sohbette verilen her bilgi `docs/plan.md` içinde de yazılı mı?
2. İzin kararı tek bir yerde mi veriliyor? Araçların içinde ayrıca izin kontrolü kalmış mı?
3. Modeli değiştirmek kaç dosyaya dokunuyor? `mock` ve `live` aynı döngüden geçecek mi?
4. `git diff --stat main -- brief` yalnız sonradan eklenen faz dosyalarını mı gösteriyor?
5. Codex denetimi workflow'un tablosunu görmeden mi yapıldı? İki aracın ayrıldığı satırlarda karar sözleşmeye mi dayanıyor?

## Erken bitirenlere

- Codex'e de bir araç kutusu kur: `.codex/agents/` altında salt okunur bir subagent, `.agents/skills/` altında aynı tarif.
- Claude Code'un kendi worktree'sini dene: `claude -w <ad>` yeni bir klasör ve yeni bir dal açar; nereye açtığı `git worktree list` ile görülür.
- Uzun süren bir işi arka plana al: `claude --bg`.

## Ek: Workflow rehberi

Workflow, Claude Code'un birçok agent'ı bir script ile yönettiği çalışma biçimidir. Script'i Claude Code yazar; istek workflow'un yapısını tarif eder. Bu projede üç adım workflow ile yapılır: Faz 2'nin 7. adımı, Faz 3'ün 2. adımı ve Faz 4'ün 3. adımı. Üçü de denetler, sınar ya da kanıtlar; uygulamanın kodunu yazmaz. Kod bu fazın 4. ve 5. adımlarında, worktree'lerdeki oturumlarla yazılır.

### Başlatma ve izleme

| Ne? | Nasıl? |
|---|---|
| Başlatma | İsteğe `ultracode` kelimesini ekle |
| Token tavanı | İsteğe `+500k` gibi bir tavan ekle. Tavan, o turda harcanan çıktı token'larını sayar; ulaşılınca yeni agent başlatılmaz |
| İzleme | `/workflows` |
| Kaydetme | `/workflows` içinden proje kapsamında kaydet: `.claude/workflows/<ad>.js` |
| Yeniden çalıştırma | Kayıtlı workflow'u adıyla çalıştırmasını Claude Code'a söyle |
| Agent sayısı | Claude Code'un önerisi 10'dan az, Pro planlarda 5'ten az. Öneri bir sınır değildir; bu projedeki workflow'ların her biri sekiz agent'tır |

Tavan düşük kalırsa bazı agent'lar başlamaz ve sonuç eksik kalır; tavanı artırıp workflow'u yeniden çalıştır.

### İstekte bulunması gerekenler

1. **Parçalar.** İşin bağımsız parçaları: kural grubu, bölüm grubu ya da bulgu.
2. **Roller.** Her aşamadaki agent neyi okur, neyi yazar, neye dokunmaz.
3. **Çıktı biçimi.** Her agent'ın döndüreceği yapı: tablo satırı, dosya yolu ya da karar.
4. **Bağımsız doğrulama.** Her sonucu ayrı bir agent sınar; anlaşmazlıkta ölçü sözleşmedir.
5. **Sınırlar.** Agent sayısı, token tavanı, dokunulmayacak klasörler.
6. **Model ve efor.** Rol başına; aşağıdaki tablo.
7. **Sonuç.** Sonuçlar ana oturumda birleşir ve bir dosyaya yazılır.

### Model ve efor

Model ve efor yazılmazsa agent'lar oturumun modelini ve eforunu kullanır. Rol başına seçim hem sonucu hem harcamayı iyileştirir.

| Rol | Model | Efor | Not |
|---|---|---|---|
| Okuma, listeleme, biçime dökme | `haiku` ya da `sonnet` | `low` ya da `medium` | Yargı gerektirmeyen işler; en ucuzu |
| Senaryo ya da test yazma | `sonnet` | `medium`; çalışması gereken test için `high` | Çoğu yazma işi için yeterli |
| Doğrulama, çürütme, karar | `opus` | `high` | Hatası pahalıya patlayan aşama |
| En zor yargı: çelişen bulgular, güvenlik | `fable` | `high` | En pahalısı; yalnız birkaç agent için |

`xhigh` ve `max` efor workflow agent'larında genellikle gereksizdir; harcamayı katlar.

Liste fiyatına göre token başına göreli maliyet (Sonnet = 1): Haiku yaklaşık 0,05; Opus 2; Fable 4. Hesapta hangi modellerin açık olduğu `/model` listesinde görünür.

### Bu projedeki workflow'lar

| Faz | Workflow | Kalıp | Süre |
|---|---|---|---|
| 2 | Sözleşme denetimi | Paralel denetim, ardından doğrulama | yaklaşık 4 dakika |
| 3 | Saldırı senaryoları | Yaz, ardından çürüt | yaklaşık 1 dakika |
| 4 | Bulguları kanıtlama | Test yaz ve çalıştır, ardından denetle | yaklaşık 1 dakika |

Süreler, bu workflow'lar hazırlanırken sekizer agent'la ölçüldü. O denemede bütün agent'lar Opus 5.5 ile çalıştı; yazarlar `medium`, doğrulayıcılar `high` eforla. Her workflow toplam 400–550 bin token harcadı. Tablodaki öteki modeller rol için öneridir.

Workflow kapalıysa (`/workflows` komutu yoksa) aynı iş paralel subagent'larla yapılır.

### Codex ile çapraz doğrulama

Workflow'un agent'ları aynı model ailesindendir; doğrulama aşaması bile aynı kör noktayı paylaşabilir. Bu yüzden iki workflow'un sonucunu Codex ayrıca cevaplar:

| Faz | Workflow'un sonucu | Codex'in bağımsız cevabı | Ölçüt | Süre |
|---|---|---|---|---|
| 2 | `reports/sozlesme-denetimi.md` | `reports/capraz-denetim.json`: 6. bölümün sekiz kuralı | K2.9 | yaklaşık 1,5 dakika |
| 3 | `saldiri/` senaryolarının `beklenen` alanı | `reports/capraz-senaryolar.json`: her senaryonun kararları | K3.8 | yaklaşık 3 dakika |

Süreler hazırlık sırasında, Codex'in hızlı modu kapalıyken ve en yüksek akıl yürütme eforuyla ölçüldü. Faz 2'deki koşu workflow'la aynı anda çalıştığı için toplam süreyi uzatmaz.

- İki araç birbirini çağırmaz. Codex depodaki dosyaları okur ve kendi raporunu yazar.
- Codex başsız ve salt okunur çalışır; çıktısı `brief/sema/` altındaki şemaya uyar.
- İki cevap ayrıldığında ölçü sözleşmedir; hangi aracın daha güçlü olduğu değil.

Faz 4'te iki araç zaten birbirinin kodunu inceler; workflow iki aracın bulgularını da aynı yolla sınar.
