# Ben Öderim: Proje Planı ve Yönergeler

> Bu doküman, aile bütçe uygulaması **"Ben Öderim"** için yaptığımız ön görüşmenin
> sonucudur. Yeni bir sohbete veya geliştirme oturumuna başlarken bu dosyanın
> tamamını verin. Buradaki kararlar konuşulup **kesinleşmiş** kararlardır.
> "Açık konular" bölümündekiler ise kodlamaya başlamadan önce onaylanmalıdır.

---

## 1. Tek cümlede uygulama

İki kişilik bir hanenin tüm gelirlerini önceden belirlenmiş yüzdelerle sanal
**kasalara** bölen, kimin hangi kasa adına ne harcadığını bir **cari hesapta**
tutan ve çift ne zaman isterse **"Hesaplaşalım!"** diyerek kim kime ne kadar
ödeyecek diye en az ödemeyle sonucu çıkaran bir iOS uygulaması.

Adı, restoranda hesap gelince yaşanan "Ben öderim! Hayır, ben öderim!"
tartışmasından geliyor. Uygulamada da kim öderse cariye öyle yazılıyor.

---

## 2. Kesinleşmiş kararlar

| Konu | Karar |
|---|---|
| Kullanıcılar | 2 kişi (bir çift). İkisi de tüm verileri görür ve girer. |
| Platform | iOS. Dağıtım **TestFlight** ile yapılacak. Apple Developer hesabı var, Mac var. |
| Teknoloji | **Expo (React Native) + TypeScript**. Arka uç **Supabase** (veritabanı, giriş, anlık senkronizasyon). |
| Depo | Ayrı bir GitHub deposu: `ben-oderim` (gizli). |
| Dil / para birimi | Türkçe arayüz, yalnızca TL. |
| Kasalar | Hepsi **sanal**, yani yalnızca uygulamada var. Gerçek banka hesabı karşılığı yok. |
| Kişisel harcama | Sadece **tutar** girilir. Sebep veya kategori sorulmaz (not alanı isteğe bağlı). |
| Kişiler arası para | Gerçek transfer yok. Kişiler birbirine "gönderdiğinde" sadece **cariye yazılır**. |
| Cariyi kapatma | Sabit bir ay sonu yok. Çift **istediği zaman** kapatır. |
| Kasa taşması | Otomatik kural yok. Çift isterse bir kasadan veya kişisel bütçeden diğerine **destek** aktarır. |
| Kasada kalan para | Kapatma sırasında her kasa için çift seçer: **"Ayrıldı"** (sistemden çıkar, caride görünmez) ya da **"Devret"** (sonraki döneme geçer). |
| Düzensiz gelir | İkramiye, ek iş vb. her gelir aynı oranlarla bölünür. |
| Kredi kartı / taksit | Uygulama ilgilenmez. Çift, ödemeyi yaptığı zaman harcama olarak girer. |
| Ekstre içe aktarma | **İlk sürümde yok.** Gerekirse sonra eklenir. |

---

## 3. Kasalar ve varsayılan oranlar

| Kasa | Tür | Varsayılan oran |
|---|---|---|
| Kişisel – Kişi 1 | Kişisel (sahibi Kişi 1) | %10 |
| Kişisel – Kişi 2 | Kişisel (sahibi Kişi 2) | %10 |
| Ev | Ortak | %30 |
| Yatırım | Ortak | %30 |
| Zevk | Ortak (ortak eğlence: tatil, dışarıda yemek vb.) | %10 |
| Birikim (acil durum) | Ortak | %10 |
| **Toplam** | | **%100** |

- Oranlar **Ayarlar** ekranından değiştirilebilir. Toplam her zaman %100 olmak zorundadır (kaydetmeden önce kontrol edilir).
- Oran değişikliği **geçmişi değiştirmez**. Her gelir, girildiği andaki oranlarla bölünür ve bölünmüş tutarlar kayda geçer.
- Kişi adları kurulumda girilir. Bu dokümanda **Kişi 1 / Kişi 2** (kısaca A / B) diye geçiyor.

### Kişisel %10'un mantığı (onaylandı)

**Her gelir iki kişisel kasaya eşit bölünür.** A 60.000 TL kazanırsa 6.000 TL
A'nın kişisel kasasına, 6.000 TL de B'nin kişisel kasasına yazılır. Bu durumda A,
B'nin 6.000 TL'sini elinde tutuyor, yani B'ye borçlu oluyor. Gelirler farklı
olsa bile sonunda iki kişinin kişisel parası eşit olur: **toplam hane gelirinin
%10'u**.

---

## 4. Muhasebe modeli (uygulamanın kalbi)

### 4.1 Temel kavram: pozisyon

Para fiziksel olarak hep kişilerin cebinde (banka hesabında) durur. Kasalar
sanaldır. Bu yüzden tek bir sayıyı tutmak yeterli:

> **C(P, K)** = P kişisinin elinde tuttuğu, K kasasına ait para.
> - Pozitif: P, K kasasına borçlu (kasanın parası P'de duruyor).
> - Negatif: K kasası P'ye borçlu (P kasa adına kendi cebinden fazla harcamış).

Bundan türeyen değerler:

- **Kasa bakiyesi:** `S(K) = C(A, K) + C(B, K)`
- **Kişisel kasalar:** `C(A, Kişisel-A)` A'nın kendi parasıdır. `C(B, Kişisel-A)` ise B'nin A'ya olan borcudur.

### 4.2 Defter yapısı (çift kayıt mantığı)

Her işlem bir **hareket** (entry) ve ona bağlı **satırlar**dan (lines) oluşur.
Her satır şöyledir: `(kişi, kasa, tutar)`. Tutar işaretlidir ve **kuruş
cinsinden tam sayıdır**. Tüm bakiyeler satırların toplamıdır:

```
C(P, K) = SUM(lines.amount) WHERE member = P AND fund = K
```

Hiçbir bakiye ayrı bir alanda saklanmaz, her zaman satırlardan hesaplanır. Böylece
bir hareketi silmek veya düzeltmek her şeyi otomatik olarak doğru hale getirir.

### 4.3 İşlem türleri ve ürettikleri satırlar

| İşlem | Arayüzdeki adı | Ürettiği satırlar |
|---|---|---|
| **Gelir** | "Gelir ekle" | P, X kazandı → her K için `(P, K, +X × oran_K)` |
| **Harcama** | "Harcama ekle" | P, K kasası adına X harcadı → `(P, K, −X)` |
| **Aktarım (destek)** | "Kasadan kasaya destek" | X, K1 kasasından K2 kasasına → `(m, K1, −X)` ve `(m, K2, +X)` |
| **Gönderme** | "Kişiye gönder" | A, B'ye X gönderdi (cari) → `(A, Kaynak, −X)` ve `(A, Kişisel-B, +X)`. Kaynak varsayılan olarak A'nın kişisel kasasıdır, istenirse ortak bir kasa da seçilebilir. |
| **Kapanış** | "Hesaplaşalım!" | Bölüm 5'teki algoritmaya göre üretilir. |

**Aktarımda kimin pozisyonu değişir (m)?**
- Kişisel kasadan destek: sadece kasanın sahibi (örneğin A kendi kişiselinden Ev'e destek verir).
- Ortak kasadan ortak kasaya destek: varsayılan **"ortak / yarı yarıya"**. X/2 A'nın, X/2 B'nin satırlarına yazılır. İstenirse tek bir kişi seçilebilir.
- Önemli not: Aktarım bir kişinin **toplam** pozisyonunu değiştirmez, sadece kasalar arasında kaydırır. Bu yüzden adalet açısından risk taşımaz.

**Diğer kurallar:**
- A, B'nin kişisel kasasından harcama girebilir ("B'nin kişiselinden aldım"). Satır `(A, Kişisel-B, −X)` olur ve A'nın B'ye olan borcunu azaltır. Bu mantıklı, çünkü A, B'nin parasıyla B için harcama yapmış oluyor.
- Kasa bakiyesi **eksiye düşebilir** (taşma). Bu durumda kırmızı gösterilir. Uygulama otomatik bir şey yapmaz, sadece destek önerir.

### 4.4 Yuvarlama kuralları

- Tutarlar **kuruş (tam sayı)** olarak saklanır, asla float kullanılmaz.
- Gelir bölünürken her kasa için `floor(X × oran)` alınır. Artan kuruşlar **Birikim** kasasına eklenir.
- Yarı yarıya bölmelerde tek kalan kuruş **Kişi 1**'e yazılır.
- Oranlar baz puan olarak saklanır (%10 = 1000, toplam = 10000).

---

## 5. Hesaplaşma (cariyi kapatma) algoritması

### 5.1 Kullanıcının verdiği kararlar

"Hesaplaşalım!" ekranında **her kasa** için iki seçim yapılır:

1. **Ne olacak?**
   - **Devret:** Bakiye sonraki döneme geçer.
   - **Ayrıldı:** Bakiye sistemden çıkar (gerçekte yatırıma veya birikime ayrılır). Kişisel kasalarda bu seçeneğin adı **"Sıfırla"**dır: bakiye sahibinde kalır, uygulama takip etmeyi bırakır.
2. **Kim tutacak / kim ayıracak?** (yalnızca ortak kasalar için)
   - **Yarı yarıya** (varsayılan)
   - **Kişi 1** veya **Kişi 2**
   - **Kimdeyse** (pozisyonlar olduğu gibi kalır). Bu seçenek yalnızca iki kişinin pozisyonu da ≥ 0 olduğunda sunulur.

### 5.2 Hedef pozisyonlar

Her kişi P ve kasa K için kapanış sonrası hedef pozisyon `T(P, K)` ve
ayrılacak tutar `R(P, K)` hesaplanır:

| Kasa durumu | T(P, K) | R(P, K) |
|---|---|---|
| Ortak + Devret + Yarı yarıya | S/2 | 0 |
| Ortak + Devret + Kişi X | X için S, diğeri için 0 | 0 |
| Ortak + Devret + Kimdeyse | C(P, K) | 0 |
| Ortak + Ayrıldı + Yarı yarıya | 0 | S/2 |
| Ortak + Ayrıldı + Kişi X | 0 | X için S, diğeri için 0 |
| Ortak + Ayrıldı + Kimdeyse | 0 | C(P, K) |
| Kişisel (sahibi O) + Devret | O için S, diğeri için 0 | 0 |
| Kişisel (sahibi O) + Sıfırla | 0 | O için S, diğeri için 0 |

### 5.3 Tek ödeme

İki kişi olduğu için sonuç **her zaman en fazla tek bir ödemedir**:

```
fazla(A) = Σ_K [ C(A, K) − T(A, K) − R(A, K) ]
fazla(B) = −fazla(A)          // Σ_P C = S = Σ_P (T + R) olduğu için

fazla(A) > 0  →  A, B'ye fazla(A) öder
fazla(A) < 0  →  B, A'ya |fazla(A)| öder
fazla(A) = 0  →  kimse ödeme yapmaz 🎉
```

Ödemeden sonra her kişi `R(P, K)` tutarlarını gerçek hayatta ayırır (yatırım
alır, birikime koyar).

### 5.4 Kapanışın deftere yazılması

Kapanış tek bir veritabanı işlemi (transaction) olarak yapılır:
1. Her (P, K) için `T(P, K) − C(P, K)` farkı kadar bir **kapanış satırı** yazılır. Böylece pozisyonlar hedefe gelir.
2. Kapanış kaydına özet bilgiler eklenir: ödeme yönü ve tutarı, kasa bazında ayrılan tutarlar ve verilen kararlar. Bunlar geçmiş ekranında gösterilir.
3. Mevcut dönem kapatılır (`closed_at`) ve yeni bir dönem açılır.
4. **Kapanmış dönemlerin hareketleri kilitlenir**, düzenlenemez ve silinemez.

### 5.5 Örnek (test senaryosu olarak da kullanılacak)

A 60.000 TL, B 40.000 TL gelir giriyor. A kirayı ödüyor (20.000 TL, Ev kasasından),
B markete gidiyor (8.000 TL, Ev kasasından).

**Pozisyonlar:**

| Kasa | C(A) | C(B) | S |
|---|---|---|---|
| Kişisel-A | 6.000 | 4.000 | 10.000 |
| Kişisel-B | 6.000 | 4.000 | 10.000 |
| Ev | 18.000 − 20.000 = **−2.000** | 12.000 − 8.000 = **4.000** | 2.000 |
| Yatırım | 18.000 | 12.000 | 30.000 |
| Zevk | 6.000 | 4.000 | 10.000 |
| Birikim | 6.000 | 4.000 | 10.000 |

**Senaryo 1: her şey yarı yarıya** (Ev, Zevk ve kişiseller devreder; Yatırım ve Birikim ayrılır):

```
Ev:       −2.000 − 1.000           = −3.000
Yatırım:  18.000 − 15.000 (R)      = +3.000
Zevk:      6.000 − 5.000           = +1.000
Birikim:   6.000 − 5.000 (R)       = +1.000
Kişisel-A: 6.000 − 10.000          = −4.000
Kişisel-B: 6.000 − 0               = +6.000
                              fazla(A) = +4.000  →  A, B'ye 4.000 TL öder
```

Sağlama: A'nın cebinde 60.000 − 20.000 − 4.000 = 36.000 TL kalır. Bunun dağılımı
şöyle: Yatırım için 15.000 + Birikim için 5.000 + Ev'de 1.000 + Zevk'te 5.000 +
kendi kişiseli 10.000 = 36.000 ✓. B'de de aynı şekilde 40.000 − 8.000 + 4.000 =
36.000 TL kalır ✓. İki kişi tamamen eşit.

**Senaryo 2: Yatırım ve Birikim "kimdeyse" ayrılıyor**, diğerleri aynı:

```
Ev −3.000, Yatırım 0, Zevk +1.000, Birikim 0, Kişisel-A −4.000, Kişisel-B +6.000
                              fazla(A) = 0  →  kimse kimseye ödeme yapmaz 🎉
```

(A 18.000 TL'yi, B 12.000 TL'yi yatırıma ayırır.)

> Not: Sohbette "kimse para göndermez" demiştim. O sonuç Senaryo 2'ye karşılık
> geliyor. Varsayılan "yarı yarıya" seçiminde ise sonuç Senaryo 1'deki gibi.

### 5.6 Destek örneği

Ev kasası −3.000 TL'ye düştü ve çift Zevk'ten Ev'e 3.000 TL "ortak" destek
aktarıyor. Üretilen satırlar:

```
(A, Zevk, −1.500)  (A, Ev, +1.500)
(B, Zevk, −1.500)  (B, Ev, +1.500)
```

---

## 6. Teknik mimari

### 6.1 Kullanılacak araçlar

- **Expo**: güncel kararlı SDK sürümü (başlarken kontrol edin). Yönlendirme için **expo-router**.
- **TypeScript**: `strict` modunda.
- **@supabase/supabase-js**: oturum bilgisi `expo-secure-store` ya da AsyncStorage ile saklanır.
- **TanStack Query**: veri çekme ve önbellek. Supabase Realtime'dan gelen değişikliklerde ilgili sorgular yenilenir.
- **Jest**: muhasebe mantığı için birim testleri. **En kritik kısım bu.**
- **EAS Build + EAS Submit**: bulutta iOS derlemesi ve TestFlight'a gönderim.

### 6.2 Mimari ilkeler

1. **Muhasebe mantığı saf TypeScript olarak yazılır** (`src/ledger/`): React veya Supabase'e bağımlı olmaz, tamamen test edilebilir. Gelir bölme, satır üretme, bakiye hesaplama ve hesaplaşma burada bulunur.
2. **Yazma işlemleri atomik olur:** Hareket ve satırları tek bir Postgres fonksiyonu (RPC) ile birlikte yazılır, yarım kayıt oluşmaz. Kapanış da aynı şekilde tek bir RPC'dir.
3. **Para her yerde kuruş cinsinden `bigint` / `number` (tam sayı)** olarak tutulur. Sadece ekranda `Intl.NumberFormat('tr-TR', { style: 'currency', currency: 'TRY' })` ile biçimlendirilir.
4. **Güvenlik Supabase RLS ile sağlanır:** Bir kullanıcı yalnızca üyesi olduğu hanenin verilerini görebilir. Uygulamada **asla `service_role` anahtarı kullanılmaz**, sadece anon/publishable anahtar kullanılır.
5. **Anlık senkronizasyon:** Biri harcama girdiğinde diğerinin ekranı Realtime aboneliği sayesinde güncellenir.

### 6.3 Klasör yapısı (öneri)

```
ben-oderim/
├── app/                      # expo-router ekranları
│   ├── (auth)/giris.tsx
│   ├── (auth)/kayit.tsx
│   ├── kurulum.tsx           # hane oluştur / davet koduyla katıl
│   ├── (tabs)/index.tsx      # Özet
│   ├── (tabs)/hareketler.tsx
│   ├── (tabs)/ayarlar.tsx
│   ├── ekle.tsx              # hızlı ekleme (modal)
│   ├── kasa/[id].tsx
│   ├── hesaplasma.tsx
│   └── gecmis.tsx
├── src/
│   ├── ledger/               # SAF muhasebe mantığı + testler
│   │   ├── types.ts
│   │   ├── money.ts          # kuruş yardımcıları, biçimlendirme
│   │   ├── income.ts         # gelir bölme
│   │   ├── entries.ts        # işlem → satır üretimi
│   │   ├── balances.ts       # pozisyon ve kasa bakiyeleri
│   │   ├── settlement.ts     # hesaplaşma algoritması
│   │   └── __tests__/
│   ├── api/                  # Supabase çağrıları
│   ├── hooks/
│   └── components/
├── supabase/
│   └── migrations/0001_init.sql
├── app.json
├── eas.json
└── .env.example              # EXPO_PUBLIC_SUPABASE_URL, EXPO_PUBLIC_SUPABASE_ANON_KEY
```

### 6.4 Veritabanı şeması (taslak)

```sql
-- Hane
create table households (
  id uuid primary key default gen_random_uuid(),
  name text not null default 'Evimiz',
  invite_code text unique not null,          -- 6 haneli davet kodu
  created_at timestamptz not null default now()
);

-- Üyeler (en fazla 2)
create table members (
  id uuid primary key default gen_random_uuid(),
  household_id uuid not null references households(id) on delete cascade,
  user_id uuid not null unique references auth.users(id) on delete cascade,
  display_name text not null,
  position smallint not null check (position in (1, 2)),   -- Kişi 1 / Kişi 2
  created_at timestamptz not null default now(),
  unique (household_id, position)
);

-- Kasalar
create table funds (
  id uuid primary key default gen_random_uuid(),
  household_id uuid not null references households(id) on delete cascade,
  name text not null,
  kind text not null check (kind in ('shared', 'personal')),
  owner_member_id uuid references members(id),            -- personal ise dolu
  rate_bp int not null check (rate_bp between 0 and 10000), -- %10 = 1000
  is_remainder boolean not null default false,            -- artan kuruşlar (Birikim)
  sort_order int not null default 0,
  archived boolean not null default false,
  check ((kind = 'personal') = (owner_member_id is not null))
);

-- Dönemler (her hesaplaşma bir dönemi kapatır)
create table periods (
  id uuid primary key default gen_random_uuid(),
  household_id uuid not null references households(id) on delete cascade,
  started_at timestamptz not null default now(),
  closed_at timestamptz,
  settlement jsonb          -- kapanış özeti: ödeme, ayrılanlar, kararlar
);

-- Hareketler
create table entries (
  id uuid primary key default gen_random_uuid(),
  household_id uuid not null references households(id) on delete cascade,
  period_id uuid not null references periods(id),
  type text not null check (type in ('income','expense','transfer','send','closing')),
  amount bigint not null check (amount > 0),   -- kuruş, kullanıcının girdiği tutar
  occurred_on date not null default current_date,
  note text,
  created_by uuid not null references members(id),
  created_at timestamptz not null default now()
);

-- Satırlar (tüm bakiyelerin kaynağı)
create table entry_lines (
  id uuid primary key default gen_random_uuid(),
  entry_id uuid not null references entries(id) on delete cascade,
  member_id uuid not null references members(id),
  fund_id uuid not null references funds(id),
  amount bigint not null                       -- kuruş, işaretli
);

-- Pozisyonlar
create view positions as
  select e.household_id, l.member_id, l.fund_id, sum(l.amount) as amount
  from entry_lines l join entries e on e.id = l.entry_id
  group by e.household_id, l.member_id, l.fund_id;
```

**RLS (özet):**
- `is_household_member(hid uuid)` adında bir `security definer` fonksiyon yazılır: `auth.uid()` değerinin `members` tablosunda o haneye kayıtlı olup olmadığını döndürür.
- Tüm tablolarda `select` yetkisi `is_household_member(household_id)` koşuluna bağlanır (`entry_lines` için bu kontrol `entries` tablosu üzerinden yapılır).
- Doğrudan `insert`, `update` ve `delete` kapatılır. Yazma işlemleri yalnızca şu RPC'ler üzerinden yapılır:
  - `create_household(display_name)`: haneyi, üyeyi, varsayılan 6 kasayı ve ilk dönemi oluşturur.
  - `join_household(invite_code, display_name)`: ikinci üyeyi ekler. Hane doluysa hata verir. Katılan kişi için kişisel kasa oluşturur.
  - `create_entry(type, amount, occurred_on, note, lines jsonb)`: satırların türe uygun olup olmadığını kontrol eder (gelirde satırların toplamı = amount, aktarımda satırların toplamı = 0 vb.), dönem açık mı diye bakar ve kaydeder.
  - `update_entry` ve `delete_entry`: yalnızca açık dönemde çalışır.
  - `close_period(decisions jsonb)`: hesaplaşmayı sunucuda yeniden hesaplar ya da istemciden gelen satırları doğrular, sonra tek transaction'da yazar.
  - `update_rates(rates jsonb)`: toplamın 10000 olmasını zorunlu tutar.
- `view` için `security_invoker = true` kullanılır, böylece RLS view'da da geçerli olur.

> Hesaplaşma mantığı hem TypeScript'te (önizleme için) hem de SQL'de (doğrulama
> için) yazılırsa iki uygulamanın aynı sonucu verdiği testle kontrol edilmeli.
> Daha basit bir alternatif: istemci satırları hesaplar, RPC ise sadece
> kapanış sonrası pozisyonların "Devret" kurallarına uyduğunu ve satır
> toplamlarının tutarlı olduğunu doğrular. Bu ikinci yol ilk sürüm için yeterli.

---

## 7. Ekranlar ve kullanıcı akışı

**Temel ilke:** Bir harcamayı girmek **3 dokunuştan** fazla sürmemeli: tutar →
kasa → kaydet.

1. **Giriş / Kayıt:** E-posta ve şifre (Supabase Auth). Apple ile giriş sonra eklenebilir.
2. **Kurulum** (ilk açılışta):
   - "Yeni hane oluştur" seçilirse ad girilir, kişi kendi adını yazar, oranlar gösterilir (varsayılanlar dolu gelir) ve 6 haneli davet kodu üretilir.
   - "Davet koduyla katıl" seçilirse kod ve ad girilir.
3. **Özet** (ana sekme):
   - Her kasa için bir kart: bakiye, bu dönemde eklenen ve harcanan tutar. Eksi bakiye kırmızı gösterilir.
   - **Cari kutusu:** "Şimdi hesaplaşsanız: Ayşe → Mehmet 4.000 ₺" (varsayılan yarı yarıya kurallarıyla canlı önizleme).
   - Büyük bir **＋** butonu ve **"Hesaplaşalım!"** butonu.
4. **Hızlı ekleme** (modal): Üstte sekmeler var: **Harcama / Gelir / Kişiye gönder / Destek**.
   - Tutar alanı açılışta odaklı gelir ve sayısal klavye kullanılır.
   - Kasa seçimi tek dokunuşluk çiplerle yapılır. Son kullanılan kasa varsayılan gelir.
   - "Kim ödedi?" varsayılan olarak giriş yapmış kişidir.
   - Tarih (varsayılan bugün) ve not alanı gizli bir "Daha fazla" bölümünde durur.
   - Kişisel kasa seçildiğinde sadece tutar sorulur.
5. **Hareketler:** Tarihe göre sıralı liste, kişiye ve kasaya göre filtrelenebilir. Bir harekete dokununca düzenlenir, kaydırınca silinir (yalnızca açık dönemde). Her satırda kimin eklediği yazar.
6. **Kasa detayı:** O kasanın hareketleri ve kişi bazında pozisyonları.
7. **Hesaplaşalım!**
   - Her kasa için "Devret / Ayrıldı" ve "Yarı yarıya / Kişi 1 / Kişi 2 / Kimdeyse" seçimleri yapılır.
   - Sonuç canlı olarak güncellenir: **"Mehmet → Ayşe 4.000 ₺"** ve "Yatırım için ayrılacak: Ayşe 15.000 ₺, Mehmet 15.000 ₺".
   - Eksi bakiyeli kasa varsa önce uyarı gösterilir ve destek önerilir.
   - Onaylandıktan sonra konfetili bir özet ekranı gösterilir 🎉.
8. **Geçmiş:** Kapanmış dönemlerin listesi ve her birinin hesaplaşma özeti.
9. **Ayarlar:** Oranlar (toplam %100 olmazsa kaydedilmez), isimler, davet kodu, çıkış.

**Üslup:** Uygulama samimi ve esprili bir dil kullanır.
- Boş ekran: "Henüz kimse bir şey ödemedi 😌"
- Harcama kaydedildiğinde: "Kaydedildi. Bu sefer sen ödedin 💸"
- Hesaplaşma sonucu sıfırsa: "Ödeşmişsiniz! Kimse kimseye borçlu değil 🎉"

---

## 8. Geliştirme adımları (sırasıyla)

1. **Proje iskeleti:** Expo + TypeScript + expo-router + ESLint/Prettier + Jest.
2. **`src/ledger` modülü ve testleri:** gelir bölme, yuvarlama, satır üretimi, bakiyeler, hesaplaşma. **5.5 ve 5.6'daki örnekler test olarak yazılır.** Ayrıca şunlar test edilir: tek kuruşlu bölmeler, eksi bakiyeli kasa, yalnızca bir kişinin geliri olan dönem, "kimdeyse" seçeneğinin eksi pozisyonda sunulmaması.
3. **Supabase migration'ı:** tablolar, view, RLS ve RPC'ler.
4. **Giriş, kurulum ve davet akışı.**
5. **Hızlı ekleme ve Özet ekranı** (Realtime dahil).
6. **Hareketler listesi**, düzenleme ve silme.
7. **Hesaplaşma ekranı ve geçmiş.**
8. **Ayarlar** (oranlar).
9. **Uygulama simgesi, açılış ekranı, cilalama.**
10. **İlk TestFlight sürümü** ve 2-3 hafta gerçek kullanım. Ardından geri bildirimle ikinci tur.

---

## 9. Kurulum ve yayın adımları

### 9.1 Supabase

1. supabase.com'da hesap açın → **New project**. Bölge olarak **Frankfurt (eu-central-1)** seçin, Türkiye'ye en yakın bölge bu.
2. **Project Settings → API** bölümünden **Project URL** ve **anon/publishable key** değerlerini alın. Bunları projedeki `.env` dosyasına yazın:
   ```
   EXPO_PUBLIC_SUPABASE_URL=...
   EXPO_PUBLIC_SUPABASE_ANON_KEY=...
   ```
   `.env` dosyası git'e eklenmez (`.gitignore`'da olmalı). **`service_role` anahtarını hiçbir yere koymayın.**
3. Migration SQL'ini **SQL Editor** üzerinden ya da Supabase CLI ile (`supabase db push`) çalıştırın.
4. **Authentication → Providers → Email:** iki kişi için e-posta onayını kapatmak işi kolaylaştırır. İsterseniz açık bırakabilirsiniz.

### 9.2 Yerelde geliştirme (Mac)

```bash
npm install
npx expo start          # "i" tuşu iOS simülatörünü açar
                        # veya iPhone'daki Expo Go uygulamasıyla QR kodu okutun
npm test                # muhasebe testleri
```

### 9.3 TestFlight

```bash
npm install -g eas-cli
eas login                              # ücretsiz Expo hesabı
eas build:configure
eas build -p ios --profile production  # Apple ID ile giriş ister, sertifikaları EAS halleder
eas submit -p ios --latest             # App Store Connect'e yükler
```

- `app.json` içinde şunlar ayarlanmalı: `"name": "Ben Öderim"`, `"slug": "ben-oderim"`, `"ios.bundleIdentifier": "com.<sizin-adınız>.benoderim"` ve her yüklemede artan `buildNumber` (veya `eas.json` içinde `"autoIncrement": true`).
- Her yüklemede şifreleme sorusuyla uğraşmamak için `"ios.config.usesNonExemptEncryption": false` ekleyin.
- **App Store Connect → Users and Access** bölümünden eşinizi ekibe ekleyin. Ardından **TestFlight → Internal Testing** grubuna ekleyin. Dahili test kullanıcıları için Apple incelemesi gerekmez. Eşiniz TestFlight uygulamasından kurar.
- ⚠️ **Her TestFlight sürümü 90 gün sonra çalışmaz hale gelir.** En geç 80 günde bir yeni sürüm yükleyin: `eas build -p ios --profile production --auto-submit`. Veriler Supabase'de durduğu için sürüm değişse de hiçbir veri kaybolmaz.

---

## 10. İlk sürümün kapsamı dışında kalanlar

Grafikler, ekstre içe aktarma, hatırlatıcılar ve bildirimler, taksit ve kredi
kartı takibi, çoklu para birimi, ikiden fazla kişi, Android. Veri modeli bunların
çoğunu ileride kaldırabilecek şekilde tasarlandı (kasa sayısı sabit değil,
satırlar kişiden bağımsız).

---

## 11. Açık konular (kodlamadan önce onaylanacak)

1. **Hesaplaşmada varsayılan kural "yarı yarıya" olsun mu?** (Bölüm 5) Ortak kasaların parası iki kişiye eşit ait sayılır. Kişisel %10 kararının "havuz" mantığıyla tutarlı olduğu için önerim bu. Alternatif varsayılan "kimdeyse": daha az ödeme gerektirir ama gelirler farklıysa eşitlik bozulur.
2. **Ortak kasalar arası destek varsayılan olarak "yarı yarıya" mı yazılsın?** (Bölüm 4.3) Önerim evet.
3. **Kişiye gönderme** için kaynak sadece göndericinin kişisel kasası mı olsun, yoksa ortak kasalar da seçilebilsin mi? Önerim ikisi de seçilebilsin, varsayılan kişisel olsun.
4. **Gerçek ödeme kaydı:** Dönem ortasında "B'ye gerçekten 5.000 TL gönderdim, borcumdan düşsün" diye bir işlem gerekli mi? Şu an yalnızca hesaplaşmada çözülüyor.
5. **Gelir kaydını kim görür?** Şu an iki kişi de her şeyi görüyor (sohbette onaylandı). Bu doküman da buna göre yazıldı.

---

## 12. Yeni sohbete başlarken kullanılabilecek mesaj

> "Ekteki BEN-ODERIM-PROJE-PLANI.md dosyası, 'Ben Öderim' adlı aile bütçe
> uygulamamızın önceden konuşulup kesinleşmiş planıdır. Lütfen önce tamamını
> oku. 11. bölümdeki açık konular için önerilerini kısaca söyle, ben onaylayayım.
> Sonra 8. bölümdeki sırayla geliştirmeye başla. İlk adım: proje iskeleti ve
> `src/ledger` modülü, 5.5 ile 5.6'daki örneklerin testleriyle birlikte.
> `ben-oderim` deposunda çalışıyoruz."

**Ek ipucu:** Mac'iniz olduğu için geliştirmeyi Mac'inizde Claude Code ile
yapmak en akıcısı olur. Bulut oturumunun ağ kısıtlamaları Supabase sunucusuna
erişimi engelleyebilir. Mac'te ise simülatör, Supabase ve EAS komutlarının hepsi
doğrudan çalışır.
