# Technical Assessment – Solution Analyst
### Aplikasi Pinjaman Online PT. XYZ

Dokumen ini berisi rancangan saya untuk aplikasi pinjaman online PT. XYZ. Secara garis besar, aplikasi mobile (Android dan iOS) terhubung ke backend lewat satu API Gateway. Aturan bisnis seperti plafon Rp 12.000.000, tenor maksimal 12 bulan, dan batas satu pinjaman aktif dicek di server, bukan hanya di aplikasi.

> Semua diagram di dokumen ini ditulis dengan [Mermaid](https://mermaid.js.org/) dan otomatis ter-render di GitHub.

## Daftar Isi

- [Ringkasan dan Asumsi](#ringkasan-dan-asumsi)
- [1. High Level Design Architecture](#1-high-level-design-architecture)
- [2. Screen Flow dan ERD](#2-screen-flow-dan-erd)
  - [2.1 Screen Flow](#21-screen-flow)
  - [2.2 Entity Relationship Diagram](#22-entity-relationship-diagram)
- [3. Detail Design API](#3-detail-design-api)
  - [3.1 Konvensi Umum](#31-konvensi-umum)
  - [3.2 Daftar Endpoint](#32-daftar-endpoint)
  - [3.3 Sequence Diagram: Pengajuan Pinjaman](#33-sequence-diagram-pengajuan-pinjaman)
  - [3.4 Sequence Diagram: Login Biometrik](#34-sequence-diagram-login-biometrik)
  - [3.5 Flowchart Validasi Pengajuan](#35-flowchart-validasi-pengajuan)
  - [3.6 Contoh Request dan Response](#36-contoh-request-dan-response)
  - [3.7 Kode Error](#37-kode-error)
- [4. Detail Design Screen Behavior](#4-detail-design-screen-behavior)

---

## Ringkasan dan Asumsi

Pemetaan user story ke komponen sistem:

| No | User story | Komponen yang menangani |
| --- | --- | --- |
| US-01 | Registrasi dengan data diri, email, nomor telepon, foto selfie dan KTP | Auth Service, User/KYC Service, Object Storage, eKYC provider |
| US-02 | Login dengan password atau biometrik | Auth Service + Keystore/Keychain perangkat |
| US-03 | Melihat sisa hutang dan tagihan per bulan | Loan Service (jadwal cicilan) |
| US-04 | Pinjam maksimal Rp 12.000.000, tenor maksimal 1 tahun | Loan Service (validasi produk) |
| US-05 | Pengajuan diproses dengan hasil diterima atau ditolak | Credit Scoring Service |
| US-06 | Notifikasi email dan SMS jika pinjaman diterima | Notification Service + Message Broker |
| US-07 | Tidak bisa meminjam jika masih ada pinjaman berjalan | Loan Service (aturan satu pinjaman aktif) |

Ada beberapa hal yang tidak disebutkan di soal, jadi saya pakai asumsi berikut:

- Aplikasi dibuat cross-platform (Flutter atau React Native) supaya Android dan iOS cukup satu codebase.
- Data biometrik tidak pernah dikirim ke server. Sidik jari atau Face ID hanya dipakai untuk membuka private key di HP, lalu server cukup memverifikasi signature-nya.
- Verifikasi KTP dan wajah memakai vendor eKYC yang sudah terhubung ke Dukcapil, tidak dibangun sendiri.
- Keputusan diterima atau ditolak dibuat otomatis oleh Credit Scoring Service. Kalau skornya di ambang batas, pengajuan bisa diteruskan ke tim review manual lewat back-office.
- Bunga, biaya admin dan pilihan tenor disimpan sebagai konfigurasi produk, jadi bisa diubah tanpa rilis aplikasi baru.
- Pencairan dan pembayaran cicilan lewat payment gateway (transfer bank dan Virtual Account).
- Yang saya anggap "pinjaman berjalan" adalah status `SUBMITTED`, `IN_REVIEW`, `APPROVED`, `DISBURSED` dan `ACTIVE`. User baru bisa mengajukan lagi kalau pinjaman sebelumnya `REJECTED`, `CANCELLED` atau `PAID_OFF`.
- Foto KTP dan data pribadi termasuk data sensitif (UU PDP), jadi disimpan terenkripsi dan setiap aksesnya dicatat.

---

## 1. High Level Design Architecture

Saya membagi arsitekturnya menjadi lima layer seperti diagram di bawah. Aplikasi mobile hanya berkomunikasi dengan API Gateway, lalu request diteruskan ke service yang sesuai. Proses yang tidak perlu ditunggu user, seperti scoring dan pengiriman notifikasi, dijalankan secara asinkron lewat message broker.

```mermaid
flowchart TB
    subgraph CLIENT["Client"]
        APP["Mobile App<br/>Android dan iOS"]
        BO["Back-office Web<br/>review manual, CS, admin"]
    end

    subgraph EDGE["Edge"]
        GW["API Gateway + WAF<br/>TLS, validasi JWT, rate limit, routing"]
    end

    subgraph SVC["Application Services"]
        AUTH["Auth Service<br/>register, login, OTP, biometrik"]
        KYC["User/KYC Service<br/>profil, KTP, selfie, eKYC"]
        LOAN["Loan Service<br/>pengajuan, cicilan, sisa hutang"]
        SCORE["Credit Scoring Service<br/>rule engine + skor"]
        PAY["Payment Service<br/>pencairan, Virtual Account"]
        NOTIF["Notification Service<br/>email, SMS, push"]
    end

    subgraph DATA["Data"]
        PG[("PostgreSQL<br/>database per service")]
        REDIS[("Redis<br/>OTP, sesi, cache")]
        OBJ[("Object Storage<br/>foto KTP dan selfie")]
        MQ{{"Message Broker<br/>Kafka / RabbitMQ"}}
    end

    subgraph EXT["Pihak Ketiga"]
        EKYC["eKYC Provider<br/>Dukcapil, liveness"]
        PGW["Payment Gateway<br/>transfer bank, VA"]
        SMS["Email / SMS Gateway"]
        PUSH["FCM / APNs"]
    end

    APP -->|HTTPS + JWT| GW
    BO -->|HTTPS + SSO| GW
    GW --> AUTH
    GW --> KYC
    GW --> LOAN
    GW --> PAY

    AUTH --> PG
    AUTH --> REDIS
    KYC --> PG
    KYC --> OBJ
    KYC --> EKYC
    LOAN --> PG
    PAY --> PG
    PAY --> PGW

    LOAN <-->|loan events| MQ
    SCORE <-->|loan.submitted / loan.assessed| MQ
    PAY -->|payment.received| MQ
    MQ -->|loan.approved / loan.rejected| NOTIF
    NOTIF --> SMS
    NOTIF --> PUSH
```

Penjelasan tiap komponen:

| Komponen | Tanggung jawab | Teknologi usulan |
| --- | --- | --- |
| Mobile App | UI, kamera KTP/selfie, simpan token di Keystore/Keychain, login biometrik | Flutter atau React Native |
| Back-office Web | Review manual pengajuan di ambang batas, CS, konfigurasi produk | React + SSO internal |
| API Gateway + WAF | Terminasi TLS, validasi JWT, rate limiting (misalnya OTP dan login), routing | Kong / AWS API Gateway |
| Auth Service | Registrasi akun, OTP, login password (bcrypt/argon2), registrasi kunci biometrik, terbit access + refresh token | Java Spring Boot / Go |
| User/KYC Service | Data diri, upload KTP/selfie (pre-signed URL), panggil eKYC, status KYC | Java Spring Boot / Go |
| Loan Service | Simulasi, pengajuan, aturan plafon/tenor/satu pinjaman aktif, jadwal cicilan, sisa hutang | Java Spring Boot / Go |
| Credit Scoring Service | Rule engine (umur, KYC, riwayat) + skor, hasilnya `APPROVED` atau `REJECTED` | Python / Drools |
| Payment Service | Pencairan ke rekening user, pembuatan Virtual Account, callback pembayaran | Java Spring Boot / Go |
| Notification Service | Konsumsi event `loan.approved`, `loan.rejected`, dll., lalu kirim email, SMS, push | Node.js / Go |
| PostgreSQL, Redis, Object Storage, Broker | Data transaksi, OTP/sesi, file KTP terenkripsi, event antar service | Managed service di cloud |

Beberapa hal non-fungsional yang juga saya perhatikan:

- Keamanan: semua koneksi memakai TLS, access token (JWT) berumur pendek sekitar 15 menit, dan refresh token bisa dicabut. Foto KTP dienkripsi, aplikasi memakai certificate pinning, dan akses ke data pribadi masuk audit log.
- Supaya user tidak bisa punya dua pinjaman sekaligus (misalnya karena tombol ditekan dua kali), selain dicek di kode, aturannya juga dijaga dengan unique partial index di database dan `Idempotency-Key`.
- Service dibuat stateless dan dijalankan di container (Kubernetes), jadi masing-masing bisa di-scale sesuai beban.
- Untuk monitoring: logging terpusat, metrics, dan tracing dengan correlation id dari gateway sampai ke service.

---

## 2. Screen Flow dan ERD

### 2.1 Screen Flow

Ada tiga alur utama di aplikasi: registrasi (S02–S07), login sampai Home (S08–S11), dan pengajuan pinjaman (S12–S16). Semua menu utama dibuka dari Home (S09), termasuk Notifikasi dan Profil di bottom navigation. Dua menu itu tidak saya gambar supaya diagramnya tidak terlalu ramai.

```mermaid
flowchart TD
    S01["S01 Splash"] -->|user baru| S02["S02 Onboarding"]
    S01 -->|sudah terdaftar| S08["S08 Login / biometrik"]

    subgraph REG["Registrasi"]
        S02 --> S03["S03 Isi data diri"]
        S03 --> S04["S04 Verifikasi OTP"]
        S04 --> S05["S05 Foto KTP"]
        S05 --> S06["S06 Selfie + liveness"]
        S06 --> S07["S07 Password dan biometrik"]
    end

    subgraph HOME["Login dan Home"]
        S08 --> S09["S09 Home: sisa hutang dan tagihan"]
        S09 --> S10["S10 Jadwal cicilan"]
        S10 --> S11["S11 Bayar via VA"]
    end

    S07 --> S09

    subgraph APPLY["Pengajuan Pinjaman"]
        S12["S12 Form pinjaman"] --> V{"Lolos validasi?"}
        V -->|tidak, tampilkan error| S12
        V -->|ya| S13["S13 Konfirmasi pinjaman"]
        S13 --> S14["S14 Status: diproses"]
        S14 --> R{"Hasil scoring?"}
        R -->|diterima| S15["S15 Diterima"]
        R -->|ditolak| S16["S16 Ditolak"]
    end

    S09 -->|Ajukan| S12
    S15 --> S09
    S16 --> S09
```

Di Splash, aplikasi cek dulu apakah ada token tersimpan. Kalau ada dan biometrik aktif, user langsung diminta sidik jari atau Face ID. Kalau tidak, user diarahkan ke Login atau Onboarding. Aturan satu pinjaman dicek di dua tempat: tombol Ajukan di Home dinonaktifkan, dan server tetap menolak kalau ada pengajuan kedua.

### 2.2 Entity Relationship Diagram

Tabel utamanya adalah `users` dan `loans`. Satu pinjaman punya satu hasil credit assessment, beberapa baris cicilan, dan beberapa pembayaran.

```mermaid
erDiagram
    USERS ||--o{ USER_DOCUMENTS : "upload"
    USERS ||--o{ USER_DEVICES : "login dari"
    USERS ||--o{ BANK_ACCOUNTS : "punya"
    USERS ||--o{ LOANS : "mengajukan"
    USERS ||--o{ NOTIFICATIONS : "menerima"
    LOAN_PRODUCTS ||--o{ LOANS : "mengatur"
    BANK_ACCOUNTS ||--o{ LOANS : "tujuan pencairan"
    LOANS ||--o| CREDIT_ASSESSMENTS : "dinilai"
    LOANS ||--o{ LOAN_INSTALLMENTS : "dicicil"
    LOANS ||--o{ PAYMENTS : "dibayar"
    LOAN_INSTALLMENTS ||--o{ PAYMENTS : "dilunasi"
    LOANS |o--o{ NOTIFICATIONS : "memicu"

    USERS {
        uuid id PK
        string full_name
        string nik UK "terenkripsi"
        date birth_date
        string address
        string email UK
        string phone UK
        string password_hash
        string kyc_status "PENDING, VERIFIED, REJECTED"
        string status
        timestamp created_at
        timestamp updated_at
    }

    USER_DOCUMENTS {
        uuid id PK
        uuid user_id FK
        string doc_type "KTP, SELFIE"
        string file_key "key di object storage"
        jsonb ocr_data
        string verification_status
        timestamp verified_at
    }

    USER_DEVICES {
        uuid id PK
        uuid user_id FK
        string device_id
        string platform
        string biometric_public_key
        boolean biometric_enabled
        string push_token
        timestamp last_login_at
    }

    BANK_ACCOUNTS {
        uuid id PK
        uuid user_id FK
        string bank_code
        string account_number "terenkripsi"
        string account_holder_name
        boolean is_verified
    }

    LOAN_PRODUCTS {
        uuid id PK
        string name
        bigint min_amount
        bigint max_amount "12000000"
        int min_tenor
        int max_tenor "12"
        decimal interest_rate_monthly
        bigint admin_fee
        boolean is_active
    }

    LOANS {
        uuid id PK
        string loan_no UK
        uuid user_id FK
        uuid product_id FK
        uuid bank_account_id FK
        bigint amount
        int tenor_month
        decimal interest_rate
        bigint admin_fee
        bigint total_repayment
        bigint outstanding_amount
        string status
        string reject_reason
        string idempotency_key UK
        timestamp submitted_at
        timestamp decided_at
        timestamp disbursed_at
        timestamp paid_off_at
    }

    LOAN_INSTALLMENTS {
        uuid id PK
        uuid loan_id FK
        int installment_no
        date due_date
        bigint principal_amount
        bigint interest_amount
        bigint amount_due
        bigint amount_paid
        string status "UNPAID, PAID, OVERDUE"
        timestamp paid_at
    }

    PAYMENTS {
        uuid id PK
        uuid loan_id FK
        uuid installment_id FK
        string va_number
        bigint amount
        string status
        string gateway_ref UK
        timestamp paid_at
    }

    CREDIT_ASSESSMENTS {
        uuid id PK
        uuid loan_id FK "unik"
        int score
        string result "APPROVED, REJECTED"
        string reason_codes
        string model_version
        timestamp assessed_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        uuid loan_id FK "nullable"
        string channel "EMAIL, SMS, PUSH"
        string template_code
        string status
        timestamp sent_at
    }
```

Aturan yang dijaga di level database:

- Satu pinjaman berjalan per user:
  ```sql
  CREATE UNIQUE INDEX uq_active_loan ON loans (user_id)
  WHERE status IN ('SUBMITTED', 'IN_REVIEW', 'APPROVED', 'DISBURSED', 'ACTIVE');
  ```
- Constraint `amount <= 12000000` dan `tenor_month BETWEEN 1 AND 12` di tabel `loans`, selain validasi dari `loan_products`.
- Sisa hutang = `loans.outstanding_amount`, diperbarui setiap ada pembayaran. Nilainya sama dengan total `amount_due - amount_paid` dari cicilan yang belum lunas.

Siklus status pinjaman:

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : user mengajukan
    SUBMITTED --> IN_REVIEW : scoring berjalan
    SUBMITTED --> CANCELLED : user membatalkan
    IN_REVIEW --> APPROVED
    IN_REVIEW --> REJECTED
    APPROVED --> DISBURSED : dana dicairkan
    APPROVED --> CANCELLED : user membatalkan sebelum cair
    DISBURSED --> ACTIVE : cicilan berjalan
    ACTIVE --> PAID_OFF : semua cicilan lunas
    REJECTED --> [*]
    CANCELLED --> [*]
    PAID_OFF --> [*]
```

---

## 3. Detail Design API

API dibuat dengan gaya REST, format JSON, base URL `https://api.xyz.co.id/v1`, dan autentikasinya memakai JWT Bearer. Request yang menyangkut uang (pengajuan dan pembayaran) wajib mengirim header `Idempotency-Key`. Pengajuan pinjaman langsung dibalas dengan status `SUBMITTED`, sedangkan scoring dan notifikasi diproses di belakang.

### 3.1 Konvensi Umum

- Header: `Authorization: Bearer <access_token>`, `X-Device-Id`, `X-Request-Id` untuk tracing, dan `Idempotency-Key` untuk `POST /loans` dan pembayaran.
- Response sukses: `{ "data": {...}, "meta": {...} }`. Response error: `{ "error": { "code": "LOAN_ACTIVE_EXISTS", "message": "...", "details": [...] } }`.
- Access token berlaku 15 menit, refresh token 30 hari dan terikat ke device.
- Nominal dikirim dalam Rupiah berupa integer, dan waktu dalam format ISO 8601.

### 3.2 Daftar Endpoint

| Method | Endpoint | Fungsi | Auth |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Buat akun: nama, NIK, tanggal lahir, email, nomor HP | Publik |
| `POST` | `/auth/otp/request` | Kirim OTP ke nomor HP/email (rate limit 3x per 10 menit) | Publik |
| `POST` | `/auth/otp/verify` | Verifikasi OTP, terbitkan registration token | Publik |
| `POST` | `/users/me/documents/upload-url` | Minta pre-signed URL untuk upload KTP atau selfie | Registration token |
| `POST` | `/users/me/documents` | Konfirmasi upload, memicu OCR KTP dan face match | Registration token |
| `POST` | `/auth/password` | Set password akun | Registration token |
| `POST` | `/auth/login` | Login dengan email/HP + password | Publik |
| `POST` | `/auth/biometric/register` | Simpan public key biometrik perangkat | JWT |
| `POST` | `/auth/biometric/challenge` | Minta nonce untuk login biometrik | Publik + device id |
| `POST` | `/auth/biometric/login` | Kirim nonce yang ditandatangani private key perangkat | Publik + device id |
| `POST` | `/auth/token/refresh` | Perbarui access token | Refresh token |
| `POST` | `/auth/logout` | Cabut refresh token perangkat | JWT |
| `GET` | `/users/me` | Profil dan status KYC | JWT |
| `POST` | `/users/me/bank-accounts` | Tambah rekening tujuan pencairan | JWT |
| `GET` | `/loans/summary` | Sisa hutang, tagihan bulan ini, jatuh tempo, status pinjaman berjalan, flag `can_apply` | JWT |
| `GET` | `/loans/products` | Plafon, pilihan tenor, bunga dan biaya | JWT |
| `POST` | `/loans/simulate` | Hitung cicilan per bulan dan total bayar | JWT |
| `POST` | `/loans` | Ajukan pinjaman | JWT + Idempotency-Key |
| `GET` | `/loans/{loanId}` | Detail dan status pinjaman | JWT |
| `GET` | `/loans/{loanId}/installments` | Jadwal cicilan | JWT |
| `POST` | `/loans/{loanId}/installments/{no}/payment` | Buat Virtual Account untuk bayar cicilan | JWT + Idempotency-Key |
| `GET` | `/notifications` | Daftar notifikasi user | JWT |
| `POST` | `/webhooks/payment` | Callback pembayaran dari payment gateway | Signature HMAC |
| `POST` | `/webhooks/ekyc` | Callback hasil verifikasi eKYC | Signature HMAC |

### 3.3 Sequence Diagram: Pengajuan Pinjaman

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Mobile App
    participant GW as API Gateway
    participant Loan as Loan Service
    participant MQ as Message Broker
    participant Score as Credit Scoring
    participant Notif as Notification Service

    User->>App: Isi form dan konfirmasi
    App->>GW: POST /loans (Idempotency-Key)
    GW->>GW: Validasi JWT
    GW->>Loan: Forward request + user_id
    Loan->>Loan: Validasi KYC, nominal, tenor, rekening, pinjaman berjalan

    alt Validasi gagal
        Loan-->>App: 4xx, misalnya 409 LOAN_ACTIVE_EXISTS
    else Validasi lolos
        Loan->>Loan: Simpan loan dengan status SUBMITTED
        Loan-->>App: 201 Created (SUBMITTED)
        Loan->>MQ: Publish loan.submitted
        MQ->>Score: Consume loan.submitted
        Score->>Score: Hitung skor dan terapkan rule
        Score->>MQ: Publish loan.assessed (APPROVED / REJECTED)
        MQ->>Loan: Consume loan.assessed
        Loan->>Loan: Update status pinjaman
        Loan->>MQ: Publish loan.approved / loan.rejected
        MQ->>Notif: Consume event
        opt Pinjaman diterima
            Notif->>User: Email + SMS ke kontak terdaftar
        end
        Notif-->>App: Push notification
    end

    App->>GW: GET /loans/{loanId} (polling saat layar status terbuka)
```

Ringkasan langkahnya:

| Langkah | Penjelasan |
| --- | --- |
| 1–4 | Aplikasi mengirim `POST /loans`, gateway memvalidasi JWT lalu meneruskan request beserta `user_id`. |
| 5 | Loan Service memvalidasi KYC, nominal, tenor, rekening dan pinjaman berjalan (detail di [3.5](#35-flowchart-validasi-pengajuan)). Kalau gagal, langsung dibalas error 4xx. |
| 6–7 | Pinjaman disimpan berstatus `SUBMITTED` dan aplikasi menerima `201`. |
| 8–11 | Event `loan.submitted` dikonsumsi Credit Scoring, yang lalu menerbitkan `loan.assessed` berisi `APPROVED` atau `REJECTED` beserta alasannya. |
| 12–14 | Loan Service memperbarui status dan menerbitkan `loan.approved` atau `loan.rejected`. |
| 15–17 | Notification Service mengirim email dan SMS (jika diterima) serta push notification. Aplikasi juga bisa polling `GET /loans/{loanId}`. |

### 3.4 Sequence Diagram: Login Biometrik

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Mobile App
    participant KS as Keystore / Keychain
    participant GW as API Gateway
    participant Auth as Auth Service

    Note over App,Auth: Saat registrasi (S07) aplikasi membuat key pair,<br/>public key dikirim lewat POST /auth/biometric/register

    App->>GW: POST /auth/biometric/challenge (device_id)
    GW->>Auth: Forward
    Auth-->>App: nonce (berlaku 60 detik)
    App->>User: Prompt sidik jari / Face ID
    User->>KS: Verifikasi biometrik di perangkat
    KS-->>App: Private key terbuka, nonce ditandatangani
    App->>GW: POST /auth/biometric/login (device_id, nonce, signature)
    GW->>Auth: Forward
    Auth->>Auth: Verifikasi signature dengan public key tersimpan
    alt Signature valid
        Auth-->>App: 200 access_token + refresh_token
    else Tidak valid / nonce kedaluwarsa
        Auth-->>App: 401 BIOMETRIC_INVALID, arahkan ke login password
    end
```

### 3.5 Flowchart Validasi Pengajuan

```mermaid
flowchart TD
    A(["POST /loans"]) --> B{"KYC sudah VERIFIED?"}
    B -->|tidak| E1["403 KYC_NOT_VERIFIED"]
    B -->|ya| C{"Ada pinjaman berjalan?"}
    C -->|ya| E2["409 LOAN_ACTIVE_EXISTS"]
    C -->|tidak| D{"Nominal antara minimum produk<br/>dan Rp 12.000.000?"}
    D -->|tidak| E3["422 AMOUNT_OUT_OF_RANGE"]
    D -->|ya| T{"Tenor 1 sampai 12 bulan?"}
    T -->|tidak| E4["422 TENOR_OUT_OF_RANGE"]
    T -->|ya| R{"Rekening milik user?"}
    R -->|tidak| E5["422 BANK_ACCOUNT_INVALID"]
    R -->|ya| S["Simpan loan SUBMITTED<br/>+ tulis event ke outbox<br/>dalam satu transaksi"]
    S --> U{"Unique index bentrok?<br/>(request paralel)"}
    U -->|ya| E2
    U -->|tidak| OK(["201 Created"])
```

Event ditulis ke tabel outbox dalam transaksi yang sama (outbox pattern), lalu dikirim ke broker oleh proses terpisah supaya event tidak hilang kalau broker sedang bermasalah.

### 3.6 Contoh Request dan Response

**`POST /loans`**

Request:

```json
{
  "product_id": "PRD-REG-01",
  "amount": 5000000,
  "tenor_month": 6,
  "bank_account_id": "ba_7f3c",
  "purpose": "MODAL_USAHA"
}
```

Response `201 Created`:

```json
{
  "data": {
    "loan_id": "ln_01HZX9",
    "loan_no": "XYZ-2612-000123",
    "status": "SUBMITTED",
    "amount": 5000000,
    "tenor_month": 6,
    "monthly_installment": 0,
    "submitted_at": "2026-12-02T10:15:00Z"
  }
}
```

Response `409 Conflict`:

```json
{
  "error": {
    "code": "LOAN_ACTIVE_EXISTS",
    "message": "Anda masih memiliki pinjaman yang belum lunas."
  }
}
```

**`GET /loans/summary`**

```json
{
  "data": {
    "has_active_loan": true,
    "can_apply": false,
    "active_loan": {
      "loan_id": "ln_01HZX9",
      "status": "ACTIVE",
      "outstanding_amount": 3500000,
      "current_bill": {
        "installment_no": 3,
        "amount_due": 0,
        "due_date": "2027-03-05",
        "status": "UNPAID"
      }
    }
  }
}
```

**`POST /auth/biometric/login`**

Request (nonce dari `/auth/biometric/challenge`, ditandatangani private key di Keystore/Keychain):

```json
{
  "device_id": "dev_a1b2",
  "nonce": "c9f1...",
  "signature": "MEUCIQ..."
}
```

Response `200 OK`:

```json
{
  "data": {
    "access_token": "eyJ...",
    "refresh_token": "rt_...",
    "expires_in": 900
  }
}
```

> Catatan: `monthly_installment` dan `amount_due` nanti diisi sesuai hitungan bunga produk. Angka 0 di contoh ini hanya placeholder.

### 3.7 Kode Error

| HTTP | Kode | Kapan terjadi |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | Field wajib kosong atau format salah |
| 401 | `INVALID_CREDENTIALS` | Password salah (akun dikunci sementara setelah 5x gagal) |
| 401 | `BIOMETRIC_INVALID` | Signature tidak cocok atau nonce kedaluwarsa |
| 403 | `KYC_NOT_VERIFIED` | Mengajukan pinjaman sebelum KYC lolos |
| 409 | `EMAIL_OR_PHONE_EXISTS` | Registrasi dengan email/HP yang sudah terdaftar |
| 409 | `LOAN_ACTIVE_EXISTS` | Masih ada pinjaman berjalan |
| 422 | `AMOUNT_OUT_OF_RANGE` | Nominal di luar batas produk (maks. Rp 12.000.000) |
| 422 | `TENOR_OUT_OF_RANGE` | Tenor di luar 1–12 bulan |
| 422 | `BANK_ACCOUNT_INVALID` | Rekening tidak ditemukan atau bukan milik user |
| 429 | `TOO_MANY_REQUESTS` | Batas OTP atau login terlampaui |

---

## 4. Detail Design Screen Behavior

Berikut detail behavior untuk setiap layar di screen flow. Validasi di aplikasi sifatnya hanya membantu user, keputusan akhirnya tetap di server.

### 4.1 Registrasi (S01–S07)

| Layar | Elemen dan data | Behavior dan validasi | API dan navigasi |
| --- | --- | --- | --- |
| S01 Splash | Logo, loading | Cek root/jailbreak dan versi aplikasi (force update jika usang). Cek token di Keystore/Keychain. | Token + biometrik aktif → prompt biometrik → S09. Token ada tanpa biometrik → S08. Tidak ada token → S02. |
| S02 Onboarding | Carousel info produk, tombol Daftar dan Masuk | Carousel bisa di-skip. | Daftar → S03, Masuk → S08. |
| S03 Isi data diri | Nama lengkap, NIK (16 digit), tanggal lahir, email, nomor HP (+62), checkbox syarat dan kebijakan privasi | Validasi realtime: NIK 16 angka, umur 21–60 tahun (sesuai kebijakan produk), format email, HP 10–13 digit. Tombol Lanjut aktif jika semua valid dan checkbox dicentang. | `POST /auth/register`. 409 → pesan "Email/HP sudah terdaftar" + link Masuk. Sukses → `POST /auth/otp/request` → S04. |
| S04 Verifikasi OTP | 6 kotak OTP, timer 60 detik, Kirim ulang | Auto-read SMS (Android). Kirim ulang aktif setelah timer habis, maks. 3x per 10 menit. Salah 5x → OTP hangus. | `POST /auth/otp/verify` → S05. |
| S05 Foto KTP | Kamera dengan bingkai KTP, panduan, preview, Ulangi | Deteksi tepi dan blur di perangkat, foto gelap/buram ditolak. Gambar dikompres (maks. 1 MB) sebelum upload. | `POST /users/me/documents/upload-url` → upload ke URL → `POST /users/me/documents`. Hasil OCR ditampilkan untuk dikonfirmasi → S06. |
| S06 Selfie + liveness | Kamera depan, bingkai wajah, instruksi (kedip/menoleh) | SDK liveness dari penyedia eKYC, tidak bisa memakai foto dari galeri. Gagal 3x → sarankan coba lagi nanti. | Upload seperti S05 → S07. Face match dengan foto KTP berjalan di server. |
| S07 Password dan biometrik | Password, konfirmasi password, toggle "Aktifkan login biometrik" (muncul jika perangkat mendukung) | Password min. 8 karakter, ada huruf besar, huruf kecil dan angka, dengan indikator kekuatan. Toggle on → prompt biometrik OS untuk membuat key pair. | `POST /auth/password`, lalu `POST /auth/biometric/register` jika toggle aktif → S09 dengan banner "Verifikasi data sedang diproses". |

### 4.2 Login dan Home (S08–S11)

| Layar | Elemen dan data | Behavior dan validasi | API dan navigasi |
| --- | --- | --- | --- |
| S08 Login | Email/HP, password (show/hide), tombol Masuk, tombol ikon biometrik, Lupa password | Tombol biometrik hanya tampil jika sudah didaftarkan di perangkat ini. Gagal biometrik 3x → pindah ke password. Salah password 5x → akun terkunci 30 menit. | Password: `POST /auth/login`. Biometrik: `POST /auth/biometric/challenge` → tanda tangan nonce → `POST /auth/biometric/login` → S09. |
| S09 Home | Kartu sisa hutang, tagihan bulan ini + jatuh tempo, status pinjaman, tombol Ajukan Pinjaman, menu bawah (Home, Pinjaman, Notifikasi, Profil) | Tanpa pinjaman: kartu "Belum ada pinjaman" dan tombol Ajukan aktif. Ada pinjaman berjalan: tombol Ajukan nonaktif + teks "Lunasi pinjaman aktif untuk mengajukan lagi". KYC belum `VERIFIED`: tombol Ajukan nonaktif + status KYC. Pull-to-refresh. | `GET /loans/summary` dan `GET /users/me`. Kartu tagihan → S10. Ajukan → S12. |
| S10 Jadwal cicilan | Daftar cicilan: ke-n, jatuh tempo, nominal, status (Lunas, Belum bayar, Terlambat) | Cicilan terdekat yang belum dibayar disorot. Status Terlambat berwarna merah. | `GET /loans/{loanId}/installments`. Tap Bayar → S11. |
| S11 Bayar via VA | Pilihan bank, nomor VA (tombol salin), nominal, batas waktu bayar, cara bayar | VA dibuat sekali per cicilan dan dipakai ulang selama belum kedaluwarsa. Status berubah otomatis setelah callback. | `POST /loans/{loanId}/installments/{no}/payment`. Status diperbarui lewat push + refresh `GET /loans/summary`. |

### 4.3 Pengajuan Pinjaman (S12–S16)

| Layar | Elemen dan data | Behavior dan validasi | API dan navigasi |
| --- | --- | --- | --- |
| S12 Form pinjaman | Slider + input nominal (kelipatan Rp 100.000, maks. Rp 12.000.000), pilihan tenor (1–12 bulan), rekening tujuan, tujuan pinjaman, ringkasan simulasi (cicilan per bulan, total bayar, biaya) | Nominal di atas 12.000.000 otomatis dibatasi + muncul pesan. Simulasi dihitung ulang setiap nominal/tenor berubah (debounce 500 ms). Tombol Lanjut aktif jika semua terisi. | `GET /loans/products`, `POST /loans/simulate`. Error server (misalnya 409 `LOAN_ACTIVE_EXISTS`) ditampilkan sebagai dialog, user tetap di S12 atau kembali ke S09. Valid → S13. |
| S13 Konfirmasi pinjaman | Ringkasan nominal, tenor, cicilan, total bayar, rekening, checkbox perjanjian pinjaman | Wajib centang perjanjian. Konfirmasi dengan biometrik atau password. Tombol Ajukan dikunci setelah ditekan (cegah double submit). `Idempotency-Key` dibuat sekali per sesi konfirmasi. | `POST /loans` → S14. |
| S14 Status diproses | Ilustrasi, nomor pengajuan, status `SUBMITTED` / `IN_REVIEW`, tombol Kembali ke Home | Polling `GET /loans/{loanId}` tiap 5 detik selama layar terbuka (maks. 2 menit), setelah itu mengandalkan push notification. | `APPROVED` → S15, `REJECTED` → S16. |
| S15 Diterima | Pesan selamat, nominal cair, rekening tujuan, estimasi waktu pencairan, ringkasan cicilan pertama | Info bahwa notifikasi juga dikirim ke email dan nomor HP terdaftar. | Kembali ke S09. Home sekarang menampilkan pinjaman berjalan dan tombol Ajukan nonaktif. |
| S16 Ditolak | Pesan penolakan yang sopan, alasan umum, info kapan bisa mengajukan lagi (sesuai kebijakan) | Detail skor tidak ditampilkan. | Kembali ke S09. Tombol Ajukan aktif kembali sesuai kebijakan. |

### 4.4 Behavior Umum Semua Layar

- Saat mengambil data, tampilkan skeleton loading. Selama request berjalan, tombol jadi disabled dan menampilkan spinner.
- Kalau tidak ada koneksi, muncul banner dengan tombol Coba lagi, dan isian form tidak hilang.
- Access token di-refresh otomatis. Kalau refresh gagal, user diarahkan ke Login. Kalau aplikasi ada di background lebih dari 5 menit, user diminta biometrik atau password lagi.
- Screenshot dan screen recording diblokir di layar KTP, selfie, konfirmasi pinjaman dan pembayaran.
- Push notification bisa di-tap dan langsung membuka layar terkait, misalnya `loan.approved` ke S15 dan pengingat jatuh tempo ke S10.
- Ukuran teks mengikuti setting HP, dan nominal selalu ditampilkan dalam format Rupiah (Rp 5.000.000).
