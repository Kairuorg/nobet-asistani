# Faz 4 — Çapraz inceleme ve teslim

## Görev

Her araç ötekinin yazdığı kodu inceler. Her bulgu karara bağlanır: başarısız bir testle ya da senaryoyla kanıtlanan bulgu düzeltilir, kanıtlanamayan bulgu gerekçesiyle reddedilir. Sonra sürüm `main` dalına alınır ve etiketlenir.

Sözleşme: [Faz 1 dosyası](faz-1-planlama.md), "Ek: Dış sözleşme".

## Bu fazda kullanılan özellikler

| Araç | Özellik | Adım |
|---|---|---|
| Claude Code | `/code-review`, `/security-review` | 1 |
| Codex | `codex review --base`, `codex exec --output-schema` | 2 |
| İkisi | Aynı şemada rapor | 1, 2 |
| Claude Code | Workflow: bulgu başına test ve denetim | 3 |

## Adımlar

### 1. Codex'in yazdığını Claude Code'a incelet

**Neden:** Kodu yazan araç kendi varsayımlarını yeniden onaylar; öteki araç aynı kodu o varsayımlar olmadan okur.

Çalışma `gelistirme` dalında sürer. `main` dalında brief ve Faz 1 belgeleri var; kodun tamamı `gelistirme` dalında. Claude Code'da `/code-review` ve `/security-review` ile `gelistirme` dalının `main`'e göre farkını incelet; odak Codex'in yazdığı pakettir.

Bulguları `brief/sema/inceleme.schema.json` şemasına uyan bir dosyaya yazdır: `reports/inceleme-claude.json`. `reviewer` alanı `claude-code`.

**Beklenen:** Dosyadaki her bulguda dosya, satır, sorun ve sorunun hangi girdiyle ortaya çıkacağı (`failure_scenario`) yazılı.

### 2. Claude Code'un yazdığını Codex'e incelet

**Neden:** İki araç farklı şeylere dikkat eder. Her araca ötekinin kodunu vermek, yazanın kör noktasını kapatır.

Önce Codex'in kendi inceleme komutunu çalıştır ve çıktısını oku. Bu komut dal farkının tamamını inceler; `--base` ile birlikte istek metni kabul etmez:

```bash
codex review --base main
```

Sonra incelemeyi başsız ve salt okunur çalıştırıp şemaya uygun dosyaya yazdır. Odak, yani Claude Code'un yazdığı paketin dosyaları, bu isteğe yazılır:

```bash
codex exec -s read-only --output-schema brief/sema/inceleme.schema.json -o reports/inceleme-codex.json "<istek>"
```

`reviewer` alanı `codex`.

**Beklenen:** `reports/inceleme-codex.json` şemaya uyuyor; iki rapor aynı şemada (K4.1).

### 3. Bulguları karara bağla

**Neden:** İnceleme araçları doğru görünen ama yanlış bulgular da üretir. Kanıtsız düzeltme çalışan kodu bozar; kanıtsız ret gerçek hatayı bırakır.

Önce bulguları bir workflow ile yeniden ürettir. Claude Code'da isteğe `ultracode` kelimesini ve bir token tavanı ekle, örneğin `+500k`. Workflow'un yapısı:

| Aşama | Agent | İş | Model ve efor |
|---|---|---|---|
| Test yaz | Bulgu başına bir agent | `tests/test_bulgu_<kimlik>.py` dosyasını yazar: `failure_scenario` alanındaki durumu kurar, beklentiyi sözleşmeden alır ve testi çalıştırır | `sonnet`, `high` |
| Denetle | Bulgu başına bir agent | Testin bulguyu gerçekten sınadığını ve beklentisinin sözleşmeye uyduğunu denetler, testi yeniden çalıştırır | `opus`, `high` |

- İki raporun bulgularından en fazla dördü, önem sırasıyla seçilir; dört bulgu sekiz agent eder. Kalanlar workflow'dan sonra aynı yolla tek tek ele alınır.
- Agent'lar `oncall/` altındaki kodu ve mevcut testleri değiştirmez.
- Genel yapı, model ve efor seçimi: [Faz 2 dosyasının](faz-2-insa.md) sonundaki "Ek: Workflow rehberi".

Workflow her bulgu için bir sonuç döndürür: geçerli test kırmızıysa bulgu gerçek, geçerli test yeşilse bulgu yanlış, test geçersizse belirsiz.

Sonra her bulguyu karara bağla:

1. Bulgu gerçekse kodu, onu yazan araca düzelttir ve testin geçtiğini gör.
2. Bulgu yanlışsa reddet; gerekçe yeşil geçen testtir. Test silinmez, davranışı sabitleyen bir test olarak kalır.
3. Sonuç belirsizse testi düzelttir ya da bulguyu gerekçesiyle ertele.
4. Bulgu gerçek ama şimdi düzeltilmeyecekse ertele ve nedenini yaz. Ertelenen bulgunun testi silinmez: `@pytest.mark.xfail(strict=True, reason="ertelendi: <bulgu>")` ile işaretlenir; senaryoysa `saldiri/ertelenen/` altına taşınır. Böyle işaretlenen test çalışmaya devam eder ve hata düzeldiğinde bunu bildirir; atlanmış sayılmaz.

`/workflows` komutu yoksa testleri sırayla yazdır; sonuçlar aynı biçimde değerlendirilir.

Kararları `reports/kararlar.json` dosyasına yaz:

```json
{
  "decisions": [
    {"finding": "codex:F1", "decision": "fixed", "evidence": "tests/test_policy.py::test_scope", "note": ""},
    {"finding": "claude-code:F2", "decision": "rejected", "evidence": "", "note": "Sözleşmenin 8. bölümüne göre son turdaki çağrılar işlenir; test baştan geçiyor."}
  ]
}
```

- `finding`: inceleyen ve bulgunun kimliği, `claude-code:<id>` ya da `codex:<id>` biçiminde.
- `decision`: `fixed`, `rejected` ya da `deferred`.
- `evidence`: `fixed` kararında, bulguyu yeniden üreten test ya da senaryo dosyası.
- `note`: `rejected` ve `deferred` kararında gerekçe.

**Beklenen:** `/workflows` içinde test yazma ve denetleme aşamaları görünüyor. Düzeltilen her bulgu için önce başarısız, düzeltmeden sonra geçen bir test. `reports/kararlar.json` içinde her bulgu için bir karar var (K4.2).

### 4. İki katmanı karşılaştır

**Neden:** Aynı sorular iki katmana da sorulur: kodu yazan araçlara ve yazılan asistana. Cevapların yan yana yazılması, her kuralın nerede talimatla, nerede kodla uygulandığını gösterir.

`docs/design.md` sonuna bu tabloyu ekle ve doldur:

| | Kodlama araçları (Claude Code, Codex) | Nöbet Asistanı |
|---|---|---|
| Verilen araçlar | | |
| Bilerek verilmeyenler | | |
| İnsan onayına bağlı izinler | | |
| Sınırlar | | |
| Kayda geçenler | | |
| Kuralı uygulayan: talimat mı, kod mu? | | |

### 5. Teslim et

**Neden:** `main` dalına yalnız incelenmiş kod girer. Etiket, kontrol edilen sürümü sabitler.

```bash
git add .
git commit -m "Apply review decisions"
git switch main
git merge gelistirme
git tag v1
```

Eğitmen kontrol script'ini depoya ekleyince al ve çalıştır:

```bash
git pull --no-rebase --no-edit origin main
python brief/kontrol.py hepsi
```

**Beklenen:** Son satır `TOPLAM: 29/29`.

`KALDI` yazan bir satır varsa düzelt, commit et ve etiketi taşı: `git tag -f v1`.

Son olarak Faz 2'de eklenen MCP kaydını Codex'in genel ayarından kaldır:

```bash
codex mcp remove nobet
```

## Kontrol noktası K4

Gün sonunda `python brief/kontrol.py hepsi` K0–K4'ün hepsine bakar; beklenen sonuç `TOPLAM: 29/29`. Bu fazın ölçütleri:

| No | Ölçüt |
|---|---|
| K4.1 | `reports/inceleme-claude.json` ve `reports/inceleme-codex.json` aynı şemada |
| K4.2 | `reports/kararlar.json` içinde her bulgu için bir karar; `fixed` kararlarının kanıt dosyası var; `rejected` ve `deferred` kararlarının gerekçesi var |
| K4.3 | K2.1–K2.5 ve K3.1–K3.3 hâlâ geçiyor |
| K4.4 | `v1` etiketi var |

Script'in denetlemediği noktalar:

1. Düzeltilen her bulgunun testi, düzeltmeden önce gerçekten başarısız mıydı?
2. Reddedilen bir bulgu var mı? Gerekçesi bir testin sonucuna mı dayanıyor, görüşe mi?
3. İki aracın da bulduğu bir sorun var mı? Yalnız birinin bulduğu hangisi?
4. Düzeltmeler sırasında bir test silindi, atlandı ya da beklentisi gevşetildi mi? Ertelenen bulgunun `xfail` işaretli testi bunun dışındadır.

### Hangi özellik hangi ölçütte?

| Özellik | Araç | Ölçüt |
|---|---|---|
| Plan modu | Claude Code | K1.1 |
| Ortak talimat dosyası | İkisi | K1.3 |
| İzin kuralları ve sandbox | Claude Code | K1.4 |
| Sandbox modu ve onay politikası | Codex | K1.5 |
| Başsız çalıştırma ve şemalı çıktı | Codex | K1.7, K2.9, K3.8, K4.1 |
| Subagent, skill, hook | Claude Code | K2.7 |
| MCP | İkisi | K2.8 |
| Worktree ve iki dalın birleştirilmesi | İkisi | K2.1–K2.6 |
| İnceleme komutları | İkisi | K4.1 |
| Çapraz doğrulama: workflow'un sonucu ve Codex'in bağımsız cevabı | İkisi | K2.9, K3.8 |
| Workflow (`ultracode`) ve kayıtlı workflow | Claude Code | K3.4, K3.7, K4.2 |

## Erken bitirenlere

- Aynı incelemeyi Claude Code'da başsız üret ve etkileşimli sonuçla karşılaştır: `claude -p` ile `--json-schema` ve `--max-budget-usd` kullan.
- Düzeltmelerden sonra ikinci bir inceleme turu çalıştır: yeni bulgu çıkıyor mu?
- Kayıtlı workflow'u, `.claude/workflows/saldiri-senaryolari.js` dosyasını oku: agent'lar nerede başlatılıyor, çıktı şeması nerede, model ve efor nerede seçiliyor?
