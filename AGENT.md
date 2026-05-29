# AGENT.md — Panduan AI Agent
## Website Antrian Rumah Sakit

> File ini adalah panduan wajib bagi AI agent sebelum menulis satu baris kode pun.
> Baca seluruh dokumen ini terlebih dahulu. Jangan berasumsi. Jangan improvisasi di luar batasan yang telah ditetapkan.

---

## 1. Konteks Proyek

Kamu sedang membangun **Website Antrian Rumah Sakit** — sistem manajemen antrian berbasis web untuk tiga jenis pengguna:
- **Pasien** — ambil nomor antrian, pantau status
- **Petugas Loket** — panggil dan kelola antrian aktif
- **Admin** — kelola poli, pengguna, dan laporan

Referensi lengkap ada di `PRD_Website_Antrian_Rumah_Sakit.md`. Pahami PRD sebelum mengimplementasikan fitur apapun.

Arsitektur yang digunakan adalah **fullstack Laravel** — blade/Livewire untuk frontend, Laravel sebagai backend API dan server-side rendering.

---

## 2. Stack Teknologi yang Wajib Digunakan

Jangan mengganti stack tanpa persetujuan eksplisit dari user.

### Backend (Laravel)
- **Framework:** Laravel 11+
- **PHP:** 8.2+
- **ORM:** Eloquent (bawaan Laravel)
- **Database:** MySQL 8+ / PostgreSQL 15+
- **Cache & Real-time State:** Redis (via `predis/predis` atau ekstensi phpredis)
- **Auth:** Laravel Sanctum (API token untuk SPA / mobile)
- **Real-time:** Laravel Reverb (WebSocket server bawaan Laravel) + Laravel Echo
- **Validasi:** Form Request classes (bukan inline `$request->validate()` kecuali untuk kasus sangat sederhana)
- **Queue:** Laravel Queue dengan driver Redis (untuk job async seperti notifikasi)
- **Rate Limiting:** Laravel built-in `RateLimiter` facade

### Frontend
- **Pendekatan:** Blade + **Livewire 3** untuk halaman interaktif (loket, admin, status antrian)
- **Styling:** Tailwind CSS
- **Komponen UI:** Flux UI (untuk Livewire) — atau shadcn manual jika perlu komponen khusus
- **Real-time (client):** Laravel Echo + Pusher JS (terhubung ke Laravel Reverb)
- **JavaScript ringan:** Alpine.js (sudah bundled dengan Livewire stack)
- **Build tool:** Vite (bawaan Laravel)

### Tooling
- **Package Manager PHP:** Composer
- **Package Manager JS:** npm
- **Linter PHP:** Laravel Pint (`./vendor/bin/pint`)
- **Testing:** PHPUnit / Pest (unit & feature tests)
- **Env:** `.env` di root Laravel

---

## 3. Struktur Direktori

Ikuti struktur standar Laravel. Jangan membuat folder di luar konvensi Laravel tanpa alasan yang jelas.

```
/                                   # Root Laravel project
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AntrianController.php       # Publik — ambil & cek antrian
│   │   │   ├── LoketController.php         # Petugas — panggil & kelola antrian
│   │   │   ├── Admin/
│   │   │   │   ├── PoliController.php
│   │   │   │   ├── PenggunaController.php
│   │   │   │   └── LaporanController.php
│   │   │   └── Auth/
│   │   │       └── LoginController.php
│   │   ├── Requests/               # Form Request untuk validasi
│   │   │   ├── AmbilAntrianRequest.php
│   │   │   ├── Admin/
│   │   │   │   ├── StorePoliRequest.php
│   │   │   │   └── StorePenggunaRequest.php
│   │   └── Middleware/
│   │       ├── RoleMiddleware.php          # Cek role: admin, petugas, dokter
│   │       └── CheckPoliAktif.php
│   ├── Models/
│   │   ├── Poli.php
│   │   ├── Antrian.php
│   │   ├── User.php                        # Pengguna (petugas & admin)
│   │   └── Sesi.php
│   ├── Services/
│   │   ├── AntrianService.php              # Business logic antrian (termasuk Redis lock)
│   │   ├── SesiService.php                 # Kelola sesi harian per poli
│   │   └── LaporanService.php
│   ├── Events/
│   │   ├── AntrianDipanggil.php            # Broadcast event ke Reverb
│   │   └── AntrianUpdate.php
│   ├── Livewire/
│   │   ├── Publik/
│   │   │   ├── PilihPoli.php               # Halaman utama — pilih poli
│   │   │   ├── AmbilAntrian.php            # Form ambil antrian
│   │   │   └── StatusAntrian.php           # Cek status personal
│   │   ├── Loket/
│   │   │   └── DashboardLoket.php          # Kelola antrian aktif
│   │   ├── Display/
│   │   │   └── LayarAntrian.php            # Layar TV ruang tunggu
│   │   └── Admin/
│   │       ├── ManajemenPoli.php
│   │       ├── ManajemenPengguna.php
│   │       └── LaporanStatistik.php
│   └── Policies/                           # Authorization policies jika dibutuhkan
│
├── database/
│   ├── migrations/                         # Satu file per tabel
│   ├── seeders/
│   │   ├── DatabaseSeeder.php
│   │   └── PoliSeeder.php                  # Data poli awal (IGD, Umum, dll)
│   └── factories/
│
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── app.blade.php               # Layout utama (publik)
│   │   │   ├── loket.blade.php             # Layout petugas
│   │   │   ├── admin.blade.php             # Layout admin
│   │   │   └── display.blade.php           # Layout layar TV (fullscreen, tanpa nav)
│   │   ├── publik/
│   │   │   ├── index.blade.php             # Halaman utama
│   │   │   └── status.blade.php            # Halaman status antrian
│   │   ├── loket/
│   │   │   └── dashboard.blade.php
│   │   ├── display/
│   │   │   └── index.blade.php             # Layar TV
│   │   ├── admin/
│   │   │   ├── poli/
│   │   │   ├── pengguna/
│   │   │   └── laporan/
│   │   └── auth/
│   │       └── login.blade.php
│   ├── js/
│   │   ├── app.js                          # Entry point Vite (import Echo di sini)
│   │   └── echo.js                         # Laravel Echo setup
│   └── css/
│       └── app.css                         # Tailwind directives
│
├── routes/
│   ├── web.php                             # Semua route (publik, loket, admin)
│   └── channels.php                        # Broadcasting channel authorization
│
└── config/
    ├── broadcasting.php                    # Konfigurasi Reverb
    └── queue.php
```

---

## 4. Schema Database (Laravel Migrations)

Buat satu migration per tabel. Urutan pembuatan harus sesuai dengan dependensi foreign key.

### Tabel `polis`
```php
Schema::create('polis', function (Blueprint $table) {
    $table->id();
    $table->string('nama');
    $table->string('kode')->unique();       // e.g. "POL-UMM", "POL-IGD"
    $table->enum('status', ['aktif', 'nonaktif'])->default('aktif');
    $table->time('jam_buka');               // format "HH:mm:ss"
    $table->time('jam_tutup');
    $table->integer('kapasitas_harian')->default(100);
    $table->timestamps();
});
```

### Tabel `users` (Pengguna — petugas & admin)
```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('nama');
    $table->string('email')->unique();
    $table->string('password');
    $table->enum('role', ['admin', 'petugas', 'dokter'])->default('petugas');
    $table->foreignId('poli_id')->nullable()->constrained('polis')->nullOnDelete();
    $table->boolean('aktif')->default(true);
    $table->rememberToken();
    $table->timestamps();
});
```

### Tabel `sesis`
```php
Schema::create('sesis', function (Blueprint $table) {
    $table->id();
    $table->foreignId('poli_id')->constrained('polis')->cascadeOnDelete();
    $table->date('tanggal');
    $table->integer('nomor_terakhir')->default(0);
    $table->enum('status', ['aktif', 'selesai'])->default('aktif');
    $table->timestamps();

    $table->unique(['poli_id', 'tanggal']);
});
```

### Tabel `antrians`
```php
Schema::create('antrians', function (Blueprint $table) {
    $table->id();
    $table->foreignId('poli_id')->constrained('polis');
    $table->foreignId('sesi_id')->constrained('sesis');
    $table->integer('nomor');
    $table->string('kode_unik')->unique();  // format: "POL-UMM-001-20260529"
    $table->enum('status', [
        'menunggu', 'dipanggil', 'dilayani', 'selesai', 'dilewati', 'dibatalkan'
    ])->default('menunggu');
    $table->string('nama_pasien')->nullable();
    $table->string('no_hp')->nullable();
    $table->timestamp('waktu_ambil')->useCurrent();
    $table->timestamp('waktu_panggil')->nullable();
    $table->timestamp('waktu_selesai')->nullable();
    $table->timestamps();

    $table->index(['poli_id', 'status']);
    $table->index('kode_unik');
});
```

---

## 5. Aturan Implementasi

### 5.1 Controllers — Harus Tipis
Controller hanya boleh: validasi input (via Form Request), panggil service, return response/view.

```php
// ✅ BENAR
public function ambil(AmbilAntrianRequest $request): JsonResponse
{
    $antrian = $this->antrianService->ambil($request->validated());
    return response()->json(['success' => true, 'data' => $antrian]);
}

// ❌ SALAH — business logic di controller
public function ambil(Request $request): JsonResponse
{
    $sesi = Sesi::where('poli_id', $request->poli_id)
                ->whereDate('tanggal', today())->first();
    $nomor = $sesi->nomor_terakhir + 1;
    // ... dst — ini seharusnya di Service
}
```

### 5.2 Penomoran Antrian — Wajib Pakai Redis Atomic Lock
Untuk mencegah race condition (dua pasien mendapat nomor antrian yang sama), gunakan Redis lock bawaan Laravel.

```php
// Di AntrianService::ambil()
use Illuminate\Support\Facades\Cache;

public function ambil(array $data): Antrian
{
    $lockKey = "lock:sesi:{$data['poli_id']}:" . today()->format('Y-m-d');

    return Cache::lock($lockKey, 5)->block(3, function () use ($data) {
        $sesi = $this->sesiService->getAtauBuatSesiHariIni($data['poli_id']);

        $nomorBaru = $sesi->nomor_terakhir + 1;
        $sesi->increment('nomor_terakhir');

        return Antrian::create([
            'poli_id'    => $data['poli_id'],
            'sesi_id'    => $sesi->id,
            'nomor'      => $nomorBaru,
            'kode_unik'  => $this->generateKodeUnik($data['poli_id'], $nomorBaru),
            'nama_pasien'=> $data['nama_pasien'] ?? null,
            'no_hp'      => $data['no_hp'] ?? null,
        ]);
    });
}
```

### 5.3 Real-time — Broadcasting Events
Gunakan Laravel Broadcasting dengan Reverb. Semua broadcast event harus `implement ShouldBroadcast`.

**Naming channel yang wajib diikuti:**
```
Channel publik  : antrian.{poliId}          → untuk pasien & layar display
Channel private : loket.{poliId}            → hanya petugas (private channel)
```

**Naming event yang wajib diikuti:**
| Event Class | broadcastAs() | Payload |
|---|---|---|
| `AntrianUpdate` | `antrian.update` | `poliId, nomorDipanggil, antrianBerikutnya[]` |
| `AntrianDipanggil` | `antrian.dipanggil` | `kodeUnik, nomor, poliNama` |

```php
// Contoh Event
class AntrianDipanggil implements ShouldBroadcast
{
    public function broadcastOn(): array
    {
        return [
            new Channel("antrian.{$this->antrian->poli_id}"),
            new PrivateChannel("loket.{$this->antrian->poli_id}"),
        ];
    }

    public function broadcastAs(): string
    {
        return 'antrian.dipanggil';
    }
}
```

**Di frontend (Livewire + Echo):**
```javascript
// resources/js/echo.js
window.Echo.channel(`antrian.${poliId}`)
    .listen('.antrian.dipanggil', (data) => {
        // update UI atau trigger Livewire event
    });
```

### 5.4 Error Handling
Gunakan Laravel Exception Handler terpusat. Buat custom exception untuk domain error.

```php
// app/Exceptions/AntrianException.php
class AntrianException extends \Exception
{
    public function render($request): JsonResponse
    {
        return response()->json([
            'success' => false,
            'error' => ['code' => 'ANTRIAN_ERROR', 'message' => $this->getMessage()]
        ], $this->getCode() ?: 400);
    }
}

// Contoh penggunaan di service:
throw new AntrianException('Poli tidak tersedia saat ini.', 422);
```

### 5.5 Autentikasi & Otorisasi
- Pasien: tidak perlu login, endpoint publik tidak dilindungi middleware
- Petugas & Admin: gunakan `auth:sanctum` + custom `role` middleware
- Token Sanctum expire: 8 jam (sesuai shift kerja), set di `config/sanctum.php`
- Pengecekan role: gunakan middleware `role:admin` atau `role:petugas,admin`

```php
// Contoh definisi route (routes/web.php)
Route::middleware(['auth:sanctum', 'role:petugas,admin'])
    ->prefix('loket')
    ->group(function () {
        Route::get('/', [LoketController::class, 'index']);
        Route::post('/panggil', [LoketController::class, 'panggil']);
        Route::post('/selesai', [LoketController::class, 'selesai']);
    });

Route::middleware(['auth:sanctum', 'role:admin'])
    ->prefix('admin')
    ->group(function () {
        // ...
    });
```

### 5.6 Rate Limiting
Daftarkan rate limiter di `app/Providers/AppServiceProvider.php`:

```php
RateLimiter::for('ambil-antrian', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip())->response(function () {
        return response()->json([
            'success' => false,
            'error' => ['code' => 'TOO_MANY_REQUESTS', 'message' => 'Terlalu banyak permintaan.']
        ], 429);
    });
});
```

Terapkan di route: `Route::middleware('throttle:ambil-antrian')`

### 5.7 Livewire Components
- Setiap Livewire component hanya boleh handle **satu domain concern**
- Gunakan `$wire.dispatch()` untuk komunikasi antar komponen
- Untuk update real-time dari broadcast: gunakan `#[On('echo:antrian.{poliId},.antrian.update')]`
- Jangan query database langsung di `render()` — gunakan computed properties atau cached properties

```php
// ✅ BENAR
#[Computed]
public function antrianAktif(): Collection
{
    return Antrian::where('poli_id', $this->poliId)
                  ->where('status', 'menunggu')
                  ->orderBy('nomor')
                  ->get();
}

// ❌ SALAH — query di render()
public function render(): View
{
    $antrian = Antrian::where(...)->get(); // Dieksekusi setiap re-render
    return view('livewire.loket.dashboard', compact('antrian'));
}
```

---

## 6. Aturan Frontend (Blade & Livewire)

### 6.1 Layout
- Setiap "area" punya layout Blade tersendiri (lihat struktur direktori)
- Layout `display.blade.php` harus fullscreen, tanpa navigasi, tanpa padding berlebihan
- Semua layout meng-include Alpine.js dan Livewire scripts via `@livewireScripts`

### 6.2 Halaman Display (Layar TV)
- Background gelap (`bg-gray-900`), teks terang
- Nomor antrian: font minimum `text-8xl` + `font-bold`
- Update via Laravel Echo — jangan gunakan polling/reload
- URL: `/display/{poliId}` — tidak perlu auth

### 6.3 Styling
- Gunakan Tailwind utility classes, jangan tulis CSS custom kecuali benar-benar perlu
- Semua warna, spacing, dan breakpoint mengacu pada Tailwind config default
- Responsive: mobile-first (`sm:`, `md:`, `lg:`)

---

## 7. Yang Tidak Boleh Dilakukan

- ❌ Jangan install package Composer/npm baru tanpa disebutkan dalam dokumen ini
- ❌ Jangan simpan password dalam bentuk plain text — selalu gunakan `bcrypt()` atau `Hash::make()`
- ❌ Jangan tulis validasi inline di controller — gunakan Form Request class
- ❌ Jangan hardcode nilai konfigurasi — gunakan `config()` atau `.env`
- ❌ Jangan buat logika penomoran antrian tanpa Redis lock (`Cache::lock()`)
- ❌ Jangan tulis query Eloquent langsung di Blade view atau Livewire `render()`
- ❌ Jangan gunakan `DB::statement()` raw kecuali migration
- ❌ Jangan buat migration baru untuk mengubah tabel yang sudah ada — buat migration alter terpisah
- ❌ Jangan implementasikan fitur yang ada di bagian "Out of Scope" PRD
- ❌ Jangan expose field `password`, `remember_token`, atau data sensitif di API response — gunakan API Resource
- ❌ Jangan jalankan broadcast langsung di controller — dispatch event dari Service

---

## 8. Checklist Sebelum Submit Kode

Sebelum menganggap sebuah task selesai, verifikasi hal berikut:

- [ ] Validasi input menggunakan Form Request class
- [ ] Business logic ada di Service, bukan di Controller
- [ ] Redis lock digunakan untuk penomoran antrian
- [ ] Broadcast event menggunakan class yang implement `ShouldBroadcast`
- [ ] Response API menggunakan API Resource (bukan `$model->toArray()`)
- [ ] Tidak ada credential / secret yang hardcoded
- [ ] Migration dapat di-rollback (`down()` method diisi dengan benar)
- [ ] Komponen Livewire responsif (mobile + desktop)
- [ ] Route baru sudah diberi nama (`->name('...')`)
- [ ] Pest/PHPUnit test ditambahkan untuk service baru (minimal happy path)

---

## 9. Environment Variables (`.env`)

```dotenv
APP_NAME="Antrian RS"
APP_ENV=local
APP_KEY=                        # generate dengan: php artisan key:generate
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=antrian_rs
DB_USERNAME=root
DB_PASSWORD=

CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
BROADCAST_CONNECTION=reverb

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

REVERB_APP_ID=antrian-rs
REVERB_APP_KEY=                 # generate bebas
REVERB_APP_SECRET=              # generate bebas
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"

SANCTUM_STATEFUL_DOMAINS=localhost:3000,localhost:8000
```

---

## 10. Perintah Artisan yang Sering Digunakan

```bash
# Jalankan semua service (dev)
php artisan serve                          # Laravel dev server
php artisan reverb:start                   # WebSocket server
php artisan queue:work                     # Queue worker

# Database
php artisan migrate                        # Jalankan migration
php artisan migrate:rollback               # Rollback migration terakhir
php artisan db:seed                        # Jalankan semua seeder
php artisan db:seed --class=PoliSeeder     # Seeder spesifik

# Generate file
php artisan make:model Poli -mf            # Model + migration + factory
php artisan make:livewire Loket/Dashboard  # Livewire component
php artisan make:request AmbilAntrianRequest
php artisan make:event AntrianDipanggil
php artisan make:job ResetAntrianHarian

# Reset antrian manual (admin)
php artisan antrian:reset {poli_id?}       # Buat command Artisan untuk ini

# Testing
php artisan test                           # Jalankan semua test
php artisan test --filter AntrianServiceTest
```

---

## 11. Urutan Implementasi yang Direkomendasikan

Implementasikan dalam urutan ini untuk menghindari blocker:

1. **Setup Laravel** — install dependencies, konfigurasi `.env`, setup database
2. **Migrations & Models** — buat semua tabel sesuai schema, definisi relasi Eloquent
3. **Seeder** — seed data poli awal dan akun admin default
4. **Auth** — login/logout dengan Sanctum, middleware role
5. **Core antrian backend** — `AntrianService` dengan Redis lock, `SesiService`
6. **Routes & Controllers publik** — ambil antrian, cek status, batalkan
7. **Livewire publik** — halaman utama (pilih poli + ambil nomor), halaman status
8. **Broadcasting** — setup Reverb, buat event `AntrianDipanggil` & `AntrianUpdate`
9. **Halaman display** — layar TV (`LayarAntrian` Livewire + Echo listener)
10. **Dashboard loket** — `DashboardLoket` Livewire — panggil, selesai, lewati
11. **Admin panel** — CRUD poli & pengguna, reset antrian harian
12. **Laporan** — statistik harian, export CSV
13. **Testing & QA** — feature tests, load test sederhana

---

*Jika ada ambiguitas dalam requirement, tanyakan ke user sebelum mengimplementasikan. Lebih baik bertanya daripada membangun fitur yang salah.*
