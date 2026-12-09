# FlipPlay REST API — Modul 5 (JWT, Middleware, RBAC, Creator Studio & File Upload)

Dokumentasi lengkap pengerjaan dan pengujian **Demo Modul 5** mata kuliah **Pemrograman Web (Laboratorium Informatika UMM)**. Proyek ini melanjutkan **API FlipPlay dari Modul 4** dengan menambahkan:

1. **Autentikasi JWT** (`register`, `login`, `logout`, `me`, dan invalidasi/blacklist token saat logout)
2. **Middleware & Proteksi Route** (`auth:api`, pemisahan jelas *public route* dan *protected route* via `route group`)
3. **Otorisasi Berbasis Role / RBAC** (`user` sebagai role default dan `creator` dibuat melalui seeder, plus middleware `role`)
4. **Creator Studio** (operasi CRUD penuh untuk konten media yang hanya dapat diakses oleh role `creator`)
5. **File Upload** (unggah thumbnail gambar ke disk `public`, validasi tipe & ukuran, dan pengembalian URL publik)
6. **Pengujian Postman** (pengujian seluruh endpoint untuk skenario **berhasil** maupun **gagal**)

---

## Daftar Isi

- [1. Struktur File yang Ditambahkan / Diubah](#1-struktur-file-yang-ditambahkan--diubah)
- [2. Langkah-Langkah Pengerjaan & Kode Lengkap](#2-langkah-langkah-pengerjaan--kode-lengkap)
  - [Langkah 1 — Instalasi & Konfigurasi JWT](#langkah-1--instalasi--konfigurasi-jwt)
  - [Langkah 2 — Endpoint Autentikasi JWT](#langkah-2--endpoint-autentikasi-jwt)
  - [Langkah 3 — Otorisasi Berbasis Role (RBAC)](#langkah-3--otorisasi-berbasis-role-rbac)
  - [Langkah 4 — Middleware, Proteksi Route & Creator Studio](#langkah-4--middleware-proteksi-route--creator-studio)
  - [Langkah 5 — File Upload Thumbnail & Public Storage](#langkah-5--file-upload-thumbnail--public-storage)
- [3. Daftar Lengkap Endpoint API](#3-daftar-lengkap-endpoint-api)
- [4. Cara & Tempat Pengujian Lengkap di Postman](#4-cara--tempat-pengujian-lengkap-di-postman)
  - [Persiapan Server & Import Koleksi](#persiapan-server--import-koleksi)
  - [Skenario Pengujian 1: Autentikasi JWT & Public vs Protected Route](#skenario-pengujian-1-autentikasi-jwt--public-vs-protected-route)
  - [Skenario Pengujian 2: RBAC (`user` vs `creator`) & Token Blacklist](#skenario-pengujian-2-rbac-user-vs-creator--token-blacklist)
  - [Skenario Pengujian 3: Creator Studio CRUD & File Upload Thumbnail](#skenario-pengujian-3-creator-studio-crud--file-upload-thumbnail)
- [5. Pengujian Otomatis (PHPUnit)](#5-pengujian-otomatis-phpunit)

---

## 1. Struktur File yang Ditambahkan / Diubah

| Status | Letak File | Keterangan |
| :--- | :--- | :--- |
| Diubah | `composer.json` | Menambahkan `php-open-source-saver/jwt-auth` dan `paragonie/sodium_compat_ext_sodium` |
| Baru | `config/jwt.php` | Konfigurasi JWT (TTL, algoritma `HS256`, `blacklist_enabled`) |
| Diubah | `.env` | Menambahkan `JWT_SECRET` (otomatis dari `php artisan jwt:secret`) |
| Diubah | `config/auth.php` | Menambahkan guard `api` dengan driver `jwt` |
| Diubah | `app/Models/User.php` | Implementasi `JWTSubject`, menjaga `role` tidak masuk `$fillable` |
| Baru | `app/Http/Requests/RegisterRequest.php` | Validasi input register |
| Baru | `app/Http/Requests/LoginRequest.php` | Validasi input login |
| Diubah | `app/Http/Controllers/AuthController.php` | Endpoint `register`, `login`, `me`, `logout`, `destroy` |
| Baru | `database/migrations/2026_12_09_145031_add_role_to_users_table.php` | Menambah kolom `role` (default `'user'`) pada tabel `users` |
| Baru | `database/seeders/CreatorSeeder.php` | Membuat akun role `creator` (`creator@flipplay.test`) |
| Diubah | `database/seeders/DatabaseSeeder.php` | Memanggil `CreatorSeeder` |
| Baru | `app/Http/Middleware/CheckRole.php` | Middleware cek role (`401` jika belum login, `403` jika role tidak berhak) |
| Diubah | `bootstrap/app.php` | Mendaftarkan alias middleware `'role'` dan JSON exception rendering untuk `api/*` |
| Diubah | `routes/api.php` | Memisahkan public route, protected route (`auth:api`), dan Creator Studio (`role:creator`) |
| Baru | `database/migrations/2026_12_09_145031_add_thumbnail_to_media_table.php` | Menambah kolom `thumbnail` nullable pada tabel `media` |
| Diubah | `app/Models/Media.php` | Menambah `'thumbnail'` ke `$fillable` |
| Diubah | `app/Http/Requests/StoreMediaRequest.php` | Validasi `thumbnail` (`image`, `mimes:jpg,jpeg,png,webp`, `max:10240`) |
| Diubah | `app/Http/Resources/MediaResource.php` | Mengembalikan field `thumbnail` dan `thumbnail_url` |
| Diubah | `app/Http/Resources/UserResource.php` | Mengembalikan field `role` pada user |
| Diubah | `app/Http/Controllers/MediaController.php` | Menyimpan, mengganti, dan menghapus file thumbnail di disk `public` |
| Baru | `FlipPlay_Modul5.postman_collection.json` | Koleksi Postman siap import untuk semua skenario sukses & gagal |
| Baru | `tests/Feature/FlipPlayModul5Test.php` | Automated feature test PHPUnit untuk seluruh ketentuan Modul 5 |

---

## 2. Langkah-Langkah Pengerjaan & Kode Lengkap

### Langkah 1 — Instalasi & Konfigurasi JWT

1. **Instal package JWT** (jalankan di terminal pada root folder proyek):
   ```bash
   composer require paragonie/sodium_compat_ext_sodium php-open-source-saver/jwt-auth:^2.8
   ```
   *(Catatan: Pada PHP 8.3+ dengan `ext-sodium` aktif, cukup `composer require php-open-source-saver/jwt-auth`. Di PHP 8.2.34, `paragonie/sodium_compat_ext_sodium` memastikan `lcobucci/jwt` berjalan tanpa perlu mengubah `php.ini`.)*

2. **Publish konfigurasi JWT & generate secret key**:
   ```bash
   php artisan vendor:publish --provider="PHPOpenSourceSaver\JWTAuth\Providers\LaravelServiceProvider"
   php artisan jwt:secret
   ```
   Perintah ini membuat file `config/jwt.php` (dengan `blacklist_enabled` bernilai `true` secara default) dan menambahkan `JWT_SECRET=...` ke `.env`.

3. **Tambahkan guard `api` di `config/auth.php`**:
   - **Letak file**: `config/auth.php` (baris 40–50)
   ```php
       'guards' => [
           'web' => [
               'driver' => 'session',
               'provider' => 'users',
           ],

           'api' => [
               'driver' => 'jwt',
               'provider' => 'users',
           ],
       ],
   ```

4. **Implementasikan `JWTSubject` pada Model `User`**:
   - **Letak file**: `app/Models/User.php`
   - Perhatikan bahwa `'role'` **tidak** dimasukkan ke `$fillable` agar tidak bisa diisi lewat request register.
   ```php
   <?php

   namespace App\Models;

   use Database\Factories\UserFactory;
   use Illuminate\Database\Eloquent\Factories\HasFactory;
   use Illuminate\Database\Eloquent\Relations\BelongsToMany;
   use Illuminate\Foundation\Auth\User as Authenticatable;
   use Illuminate\Notifications\Notifiable;
   use PHPOpenSourceSaver\JWTAuth\Contracts\JWTSubject;

   class User extends Authenticatable implements JWTSubject
   {
       /** @use HasFactory<UserFactory> */
       use HasFactory, Notifiable;

       protected $fillable = [
           'name',
           'email',
           'password',
       ];

       protected $hidden = [
           'password',
           'remember_token',
       ];

       protected function casts(): array
       {
           return [
               'email_verified_at' => 'datetime',
               'password' => 'hashed',
           ];
       }

       public function media(): BelongsToMany
       {
           return $this->belongsToMany(Media::class, 'media_user')->withTimestamps();
       }

       public function getJWTIdentifier(): mixed
       {
           return $this->getKey();
       }

       public function getJWTCustomClaims(): array
       {
           return [
               'role' => $this->role ?? 'user',
           ];
       }
   }
   ```

---

### Langkah 2 — Endpoint Autentikasi JWT

1. **Buat FormRequest untuk Register dan Login**:
   ```bash
   php artisan make:request RegisterRequest
   php artisan make:request LoginRequest
   ```
   - **Letak file**: `app/Http/Requests/RegisterRequest.php`
   ```php
   <?php

   namespace App\Http\Requests;

   use Illuminate\Foundation\Http\FormRequest;

   class RegisterRequest extends FormRequest
   {
       public function authorize(): bool
       {
           return true;
       }

       public function rules(): array
       {
           return [
               'name' => ['required', 'string', 'max:255'],
               'email' => ['required', 'email', 'max:255', 'unique:users,email'],
               'password' => ['required', 'string', 'min:6'],
           ];
       }
   }
   ```
   - **Letak file**: `app/Http/Requests/LoginRequest.php`
   ```php
   <?php

   namespace App\Http\Requests;

   use Illuminate\Foundation\Http\FormRequest;

   class LoginRequest extends FormRequest
   {
       public function authorize(): bool
       {
           return true;
       }

       public function rules(): array
       {
           return [
               'email' => ['required', 'email'],
               'password' => ['required', 'string'],
           ];
       }
   }
   ```

2. **Perbarui `AuthController`**:
   - **Letak file**: `app/Http/Controllers/AuthController.php`
   ```php
   <?php

   namespace App\Http\Controllers;

   use App\Http\Requests\LoginRequest;
   use App\Http\Requests\RegisterRequest;
   use App\Models\User;
   use Illuminate\Http\JsonResponse;

   class AuthController extends Controller
   {
       public function register(RegisterRequest $request): JsonResponse
       {
           $user = User::create([
               'name' => $request->name,
               'email' => $request->email,
               'password' => $request->password,
           ]);

           // Refresh so database default role ('user') is present on the model.
           $user->refresh();

           return response()->json([
               'message' => 'User registered successfully.',
               'user' => $user,
           ], 201);
       }

       public function login(LoginRequest $request): JsonResponse
       {
           $credentials = $request->only('email', 'password');
           $token = auth('api')->attempt($credentials);

           if (! $token) {
               return response()->json([
                   'message' => 'Invalid email or password.',
               ], 401);
           }

           return response()->json([
               'message' => 'Login successfully.',
               'user' => auth('api')->user(),
               'token' => $token,
               'token_type' => 'bearer',
               'expires_in' => auth('api')->factory()->getTTL() * 60,
           ], 200);
       }

       public function me(): JsonResponse
       {
           return response()->json([
               'user' => auth('api')->user(),
           ], 200);
       }

       public function logout(): JsonResponse
       {
           auth('api')->logout();

           return response()->json([
               'message' => 'Successfully logged out.',
           ], 200);
       }

       public function destroy(string $user): JsonResponse
       {
           $userModel = User::findOrFail($user);
           $userModel->delete();

           return response()->json([
               'message' => 'User berhasil dihapus.',
           ], 200);
       }
   }
   ```

---

### Langkah 3 — Otorisasi Berbasis Role (RBAC)

1. **Buat Migration penambahan kolom `role`**:
   ```bash
   php artisan make:migration add_role_to_users_table --table=users
   ```
   - **Letak file**: `database/migrations/2026_12_09_145031_add_role_to_users_table.php`
   ```php
   <?php

   use Illuminate\Database\Migrations\Migration;
   use Illuminate\Database\Schema\Blueprint;
   use Illuminate\Support\Facades\Schema;

   return new class extends Migration
   {
       public function up(): void
       {
           Schema::table('users', function (Blueprint $table) {
               $table->string('role')->default('user')->after('password');
           });
       }

       public function down(): void
       {
           Schema::table('users', function (Blueprint $table) {
               $table->dropColumn('role');
           });
       }
   };
   ```

2. **Buat Seeder akun `creator`**:
   ```bash
   php artisan make:seeder CreatorSeeder
   ```
   - **Letak file**: `database/seeders/CreatorSeeder.php`
   ```php
   <?php

   namespace Database\Seeders;

   use App\Models\User;
   use Illuminate\Database\Seeder;

   class CreatorSeeder extends Seeder
   {
       public function run(): void
       {
           $creator = User::firstOrNew([
               'email' => 'creator@flipplay.test',
           ]);

           $creator->name = 'Creator FlipPlay';
           $creator->password = 'password123';
           $creator->role = 'creator';
           $creator->save();
       }
   }
   ```
   - **Letak file**: `database/seeders/DatabaseSeeder.php`
   ```php
   <?php

   namespace Database\Seeders;

   use Illuminate\Database\Console\Seeds\WithoutModelEvents;
   use Illuminate\Database\Seeder;

   class DatabaseSeeder extends Seeder
   {
       use WithoutModelEvents;

       public function run(): void
       {
           $this->call([
               CreatorSeeder::class,
           ]);
       }
   }
   ```

3. **Buat Middleware `CheckRole`**:
   ```bash
   php artisan make:middleware CheckRole
   ```
   - **Letak file**: `app/Http/Middleware/CheckRole.php`
   ```php
   <?php

   namespace App\Http\Middleware;

   use Closure;
   use Illuminate\Http\Request;
   use Symfony\Component\HttpFoundation\Response;

   class CheckRole
   {
       public function handle(Request $request, Closure $next, string ...$roles): Response
       {
           $user = auth('api')->user();

           if (! $user) {
               return response()->json([
                   'message' => 'Unauthenticated.',
               ], 401);
           }

           if (! in_array($user->role, $roles, true)) {
               return response()->json([
                   'message' => 'Forbidden. You do not have permission to access this resource.',
               ], 403);
           }

           return $next($request);
       }
   }
   ```

4. **Daftarkan alias middleware `role` dan JSON exception rendering di `bootstrap/app.php`**:
   - **Letak file**: `bootstrap/app.php`
   ```php
   <?php

   use App\Http\Middleware\CheckRole;
   use Illuminate\Foundation\Application;
   use Illuminate\Foundation\Configuration\Exceptions;
   use Illuminate\Foundation\Configuration\Middleware;
   use Illuminate\Http\Request;

   return Application::configure(basePath: dirname(__DIR__))
       ->withRouting(
           web: __DIR__.'/../routes/web.php',
           api: __DIR__.'/../routes/api.php',
           commands: __DIR__.'/../routes/console.php',
           health: '/up',
       )
       ->withMiddleware(function (Middleware $middleware): void {
           $middleware->alias([
               'role' => CheckRole::class,
           ]);
       })
       ->withExceptions(function (Exceptions $exceptions): void {
           $exceptions->shouldRenderJsonWhen(function (Request $request, Throwable $e): bool {
               return $request->is('api/*') || $request->expectsJson();
           });
       })->create();
   ```

---

### Langkah 4 — Middleware, Proteksi Route & Creator Studio

1. **Pisahkan Public Route, Protected Route (`auth:api`), dan Creator Studio (`role:creator`) di `routes/api.php`**:
   - **Letak file**: `routes/api.php`
   ```php
   <?php

   use App\Http\Controllers\AuthController;
   use App\Http\Controllers\CollectionController;
   use App\Http\Controllers\MediaController;
   use Illuminate\Support\Facades\Route;

   // Public routes
   Route::prefix('auth')->group(function () {
       Route::post('/register', [AuthController::class, 'register']);
       Route::post('/login', [AuthController::class, 'login']);
   });

   Route::apiResource('media', MediaController::class)->only(['index', 'show']);

   // Protected routes (JWT required)
   Route::middleware('auth:api')->group(function () {
       Route::prefix('auth')->group(function () {
           Route::get('/me', [AuthController::class, 'me']);
           Route::post('/logout', [AuthController::class, 'logout']);
       });

       Route::get('/users/{user}/collection', [CollectionController::class, 'index']);
       Route::post('/users/{user}/collection', [CollectionController::class, 'store']);
       Route::delete('/users/{user}/collection/{media}', [CollectionController::class, 'destroy']);

       // Creator-only routes (RBAC)
       Route::middleware('role:creator')->group(function () {
           Route::prefix('creator-studio')->name('creator-studio.')->group(function () {
               Route::apiResource('media', MediaController::class);
           });

           Route::apiResource('media', MediaController::class)->except(['index', 'show']);
           Route::delete('/users/{user}', [AuthController::class, 'destroy']);
       });
   });
   ```

2. **Tampilkan `role` di `UserResource`**:
   - **Letak file**: `app/Http/Resources/UserResource.php`
   ```php
   <?php

   namespace App\Http\Resources;

   use Illuminate\Http\Request;
   use Illuminate\Http\Resources\Json\JsonResource;

   class UserResource extends JsonResource
   {
       public function toArray(Request $request): array
       {
           return [
               'id' => $this->id,
               'name' => $this->name,
               'role' => $this->role,
               'collection' => MediaResource::collection($this->whenLoaded('media')),
           ];
       }
   }
   ```

---

### Langkah 5 — File Upload Thumbnail & Public Storage

1. **Buat symbolic link `public/storage` → `storage/app/public`**:
   ```bash
   php artisan storage:link
   ```

2. **Buat Migration penambahan kolom `thumbnail`**:
   ```bash
   php artisan make:migration add_thumbnail_to_media_table --table=media
   ```
   - **Letak file**: `database/migrations/2026_12_09_145031_add_thumbnail_to_media_table.php`
   ```php
   <?php

   use Illuminate\Database\Migrations\Migration;
   use Illuminate\Database\Schema\Blueprint;
   use Illuminate\Support\Facades\Schema;

   return new class extends Migration
   {
       public function up(): void
       {
           Schema::table('media', function (Blueprint $table) {
               $table->string('thumbnail')->nullable()->after('duration');
           });
       }

       public function down(): void
       {
           Schema::table('media', function (Blueprint $table) {
               $table->dropColumn('thumbnail');
           });
       }
   };
   ```

3. **Jalankan Migration & Seeder ke database**:
   ```bash
   php artisan migrate
   php artisan db:seed --class=CreatorSeeder
   ```

4. **Perbarui Model `Media`**:
   - **Letak file**: `app/Models/Media.php`
   ```php
   protected $fillable = [
       'title',
       'type',
       'creator',
       'year',
       'duration',
       'thumbnail',
   ];
   ```

5. **Tambahkan Validasi Upload pada `StoreMediaRequest`**:
   - **Letak file**: `app/Http/Requests/StoreMediaRequest.php`
   ```php
   <?php

   namespace App\Http\Requests;

   use Illuminate\Foundation\Http\FormRequest;
   use Illuminate\Validation\Rule;

   class StoreMediaRequest extends FormRequest
   {
       public function authorize(): bool
       {
           return true;
       }

       public function rules(): array
       {
           $mediaParam = $this->route('medium') ?? $this->route('media');
           $mediaId = is_object($mediaParam) ? $mediaParam->id : $mediaParam;
           $isPatch = $this->isMethod('PATCH') || $this->isMethod('PUT');

           $titleRule = Rule::unique('media', 'title');
           if ($mediaId) {
               $titleRule = $titleRule->ignore($mediaId);
           }

           return [
               'title' => $isPatch
                   ? ['sometimes', 'required', 'string', 'max:255', $titleRule]
                   : ['required', 'string', 'max:255', $titleRule],
               'type' => $isPatch
                   ? ['sometimes', 'required', 'string', 'max:100']
                   : ['required', 'string', 'max:100'],
               'creator' => $isPatch
                   ? ['sometimes', 'required', 'string', 'max:255']
                   : ['required', 'string', 'max:255'],
               'year' => $isPatch
                   ? ['sometimes', 'required', 'integer', 'min:1900', 'max:2100']
                   : ['required', 'integer', 'min:1900', 'max:2100'],
               'duration' => ['nullable', 'integer', 'min:1'],
               'thumbnail' => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:10240'],
           ];
       }

       public function messages(): array
       {
           return [
               'title.required' => 'Judul media wajib diisi.',
               'title.unique' => 'Judul media sudah ada.',
               'creator.required' => 'Creator/sutradara wajib diisi.',
               'year.required' => 'Tahun rilis wajib diisi.',
               'thumbnail.image' => 'Thumbnail harus berupa file gambar.',
               'thumbnail.mimes' => 'Format thumbnail harus jpg, jpeg, png, atau webp.',
               'thumbnail.max' => 'Ukuran thumbnail maksimal 10 MB.',
           ];
       }
   }
   ```

6. **Kembalikan `thumbnail` dan `thumbnail_url` pada `MediaResource`**:
   - **Letak file**: `app/Http/Resources/MediaResource.php`
   ```php
   <?php

   namespace App\Http\Resources;

   use Illuminate\Http\Request;
   use Illuminate\Http\Resources\Json\JsonResource;

   class MediaResource extends JsonResource
   {
       public function toArray(Request $request): array
       {
           return [
               'id' => $this->id,
               'title' => $this->title,
               'type' => $this->type,
               'creator' => $this->creator,
               'year' => $this->year,
               'duration' => $this->duration,
               'thumbnail' => $this->thumbnail,
               'thumbnail_url' => $this->thumbnail ? url('storage/' . $this->thumbnail) : null,
               'users' => UserResource::collection($this->whenLoaded('users')),
               'created_at' => $this->created_at,
               'updated_at' => $this->updated_at,
           ];
       }
   }
   ```

7. **Simpan, Update, dan Hapus File Thumbnail di `MediaController`**:
   - **Letak file**: `app/Http/Controllers/MediaController.php`
   ```php
   <?php

   namespace App\Http\Controllers;

   use App\Http\Requests\StoreMediaRequest;
   use App\Http\Resources\MediaResource;
   use App\Models\Media;
   use Illuminate\Http\JsonResponse;
   use Illuminate\Http\Request;
   use Illuminate\Http\Resources\Json\AnonymousResourceCollection;
   use Illuminate\Support\Facades\Storage;

   class MediaController extends Controller
   {
       public function index(Request $request): AnonymousResourceCollection
       {
           $query = Media::with('users');

           if ($request->filled('title')) {
               $query->where('title', 'like', '%' . $request->query('title') . '%');
           }

           return MediaResource::collection($query->paginate(10));
       }

       public function store(StoreMediaRequest $request): JsonResponse
       {
           $data = $request->validated();

           if ($request->hasFile('thumbnail')) {
               $data['thumbnail'] = $request->file('thumbnail')->store('thumbnails', 'public');
           }

           $media = Media::create($data);

           return (new MediaResource($media))
               ->response()
               ->setStatusCode(201);
       }

       public function show(string $medium): MediaResource
       {
           $media = Media::with('users')->findOrFail($medium);

           return new MediaResource($media);
       }

       public function update(StoreMediaRequest $request, string $medium): MediaResource
       {
           $media = Media::findOrFail($medium);
           $data = $request->validated();

           if ($request->hasFile('thumbnail')) {
               if ($media->thumbnail) {
                   Storage::disk('public')->delete($media->thumbnail);
               }
               $data['thumbnail'] = $request->file('thumbnail')->store('thumbnails', 'public');
           }

           $media->update($data);
           $media->load('users');

           return new MediaResource($media);
       }

       public function destroy(string $medium): JsonResponse
       {
           $media = Media::findOrFail($medium);

           if ($media->thumbnail) {
               Storage::disk('public')->delete($media->thumbnail);
           }

           $media->delete();

           return response()->json([
               'message' => 'Media berhasil dihapus',
           ], 200);
       }
   }
   ```

---

## 3. Daftar Lengkap Endpoint API

| Method | Endpoint | Akses / Middleware | Keterangan |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | **Public** | Registrasi akun baru (role dipaksa `'user'`) |
| `POST` | `/api/auth/login` | **Public** | Login dan mengembalikan JWT token |
| `GET` | `/api/media` | **Public** | Daftar katalog media (paginasi + filter `title`) |
| `GET` | `/api/media/{medium}` | **Public** | Detail media beserta `thumbnail_url` |
| `GET` | `/api/auth/me` | **Protected** (`auth:api`) | Profil user yang sedang login (`user` & `creator`) |
| `POST` | `/api/auth/logout` | **Protected** (`auth:api`) | Logout & memasukkan token ke blacklist |
| `GET` | `/api/users/{user}/collection` | **Protected** (`auth:api`) | Lihat koleksi media milik user |
| `POST` | `/api/users/{user}/collection` | **Protected** (`auth:api`) | Tambah media ke koleksi user |
| `DELETE` | `/api/users/{user}/collection/{media}` | **Protected** (`auth:api`) | Hapus media dari koleksi user |
| `GET` | `/api/creator-studio/media` | **Creator Only** (`auth:api`, `role:creator`) | List konten di Creator Studio |
| `POST` | `/api/creator-studio/media` | **Creator Only** (`auth:api`, `role:creator`) | Tambah konten + upload thumbnail |
| `GET` | `/api/creator-studio/media/{medium}` | **Creator Only** (`auth:api`, `role:creator`) | Detail konten di Creator Studio |
| `PUT\|PATCH` | `/api/creator-studio/media/{medium}` | **Creator Only** (`auth:api`, `role:creator`) | Update konten + ganti thumbnail |
| `DELETE` | `/api/creator-studio/media/{medium}` | **Creator Only** (`auth:api`, `role:creator`) | Hapus konten + file thumbnail |
| `POST\|PUT\|PATCH\|DELETE` | `/api/media` / `/api/media/{medium}` | **Creator Only** (`auth:api`, `role:creator`) | Proteksi write endpoint Modul 4 |
| `DELETE` | `/api/users/{user}` | **Creator Only** (`auth:api`, `role:creator`) | Hapus user |

---

## 4. Cara & Tempat Pengujian Lengkap di Postman

### Persiapan Server & Import Koleksi

1. **Nyalakan MySQL** (via Laragon / XAMPP) dan pastikan database `flipplay_db` aktif.
2. **Jalankan server API Laravel** di terminal pada direktori root proyek:
   ```bash
   php artisan serve
   ```
   API akan aktif di **`http://127.0.0.1:8000`**.
3. **Buka aplikasi Postman**, klik tombol **Import** di kiri atas, lalu pilih file:
   `FlipPlay_Modul5.postman_collection.json`
4. Setelah ter-import, akan muncul 3 folder pengujian di dalam collection:
   - `01 - Public & Auth Validation`
   - `02 - User Role Flow (RBAC & Token Blacklist)`
   - `03 - Creator Studio Flow (Creator Role + File Upload)`
5. **Pengaturan Header Wajib**: di tab **Headers** tiap request, pastikan `Accept: application/json` aktif agar Laravel selalu mengembalikan respons JSON (`401`, `403`, `422`).
6. **Akun Seeder Creator** (siap dipakai untuk login creator):
   - Email: `creator@flipplay.test`
   - Password: `password123`

---

### Skenario Pengujian 1: Autentikasi JWT & Public vs Protected Route

*(Jalankan di Folder `01 - Public & Auth Validation`)*

| No | Skenario | Method & URL | Pengaturan Postman | Hasil yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Register Sukses (Role Default `user`)** | `POST http://127.0.0.1:8000/api/auth/register` | **Body → raw → JSON**: isi `name`, `email`, `password`, dan coba selipkan `"role": "creator"` | **201 Created** — User terbuat dengan `"role": "user"` (input `"role": "creator"` diabaikan) |
| 2 | **Register Gagal (Validasi)** | `POST http://127.0.0.1:8000/api/auth/register` | **Body → raw → JSON**: kosongkan `name`, format `email` salah, `password` < 6 karakter | **422 Unprocessable Content** — JSON `errors` validasi |
| 3 | **Login Gagal (Kredensial Salah)** | `POST http://127.0.0.1:8000/api/auth/login` | **Body → raw → JSON**: password salah | **401 Unauthorized** — `{"message": "Invalid email or password."}` |
| 4 | **Public Route Tanpa Token** | `GET http://127.0.0.1:8000/api/media` | **Authorization**: `No Auth` | **200 OK** — Katalog media tampil tanpa perlu token |
| 5 | **Protected Route `/me` Tanpa Token** | `GET http://127.0.0.1:8000/api/auth/me` | **Authorization**: `No Auth` | **401 Unauthorized** — `{"message": "Unauthenticated."}` |
| 6 | **Creator Studio Tanpa Token** | `GET http://127.0.0.1:8000/api/creator-studio/media` | **Authorization**: `No Auth` | **401 Unauthorized** — `{"message": "Unauthenticated."}` |

---

### Skenario Pengujian 2: RBAC (`user` vs `creator`) & Token Blacklist

*(Jalankan di Folder `02 - User Role Flow (RBAC & Token Blacklist)`)*

| No | Skenario | Method & URL | Pengaturan Postman | Hasil yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Login sebagai `user`** | `POST http://127.0.0.1:8000/api/auth/login` | **Body → raw → JSON**: `userdemo@flipplay.test` / `password123` | **200 OK** — Mengembalikan `token` JWT (otomatis disimpan ke variabel `{{user_token}}`) |
| 2 | **Cek Profil `/me` sebagai `user`** | `GET http://127.0.0.1:8000/api/auth/me` | **Authorization → Bearer Token**: `{{user_token}}` | **200 OK** — Menampilkan data user dengan `"role": "user"` |
| 3 | **Akses Creator Studio (List) sebagai `user` (Gagal)** | `GET http://127.0.0.1:8000/api/creator-studio/media` | **Authorization → Bearer Token**: `{{user_token}}` | **403 Forbidden** — Ditolak middleware `role:creator` |
| 4 | **Akses Creator Studio (Create) sebagai `user` (Gagal)** | `POST http://127.0.0.1:8000/api/creator-studio/media` | **Authorization → Bearer Token**: `{{user_token}}`, **Body → raw → JSON** | **403 Forbidden** — Ditolak middleware `role:creator` |
| 5 | **Kelola Koleksi sebagai `user` (Sukses)** | `POST` & `GET http://127.0.0.1:8000/api/users/{{user_id}}/collection` | **Authorization → Bearer Token**: `{{user_token}}` | **201 Created** saat tambah, **200 OK** saat lihat koleksi |
| 6 | **Logout `user`** | `POST http://127.0.0.1:8000/api/auth/logout` | **Authorization → Bearer Token**: `{{user_token}}` | **200 OK** — `{"message": "Successfully logged out."}` |
| 7 | **Pakai Token Setelah Logout (Gagal)** | `GET http://127.0.0.1:8000/api/auth/me` | **Authorization → Bearer Token**: `{{user_token}}` (token yang baru di-logout) | **401 Unauthorized** — Token sudah masuk blacklist dan tidak berlaku lagi |

---

### Skenario Pengujian 3: Creator Studio CRUD & File Upload Thumbnail

*(Jalankan di Folder `03 - Creator Studio Flow (Creator Role + File Upload)`)*

| No | Skenario | Method & URL | Pengaturan Postman | Hasil yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Login sebagai `creator` (Seeder)** | `POST http://127.0.0.1:8000/api/auth/login` | **Body → raw → JSON**: `creator@flipplay.test` / `password123` | **200 OK** — Mengembalikan `token` JWT (otomatis tersimpan ke `{{creator_token}}`) |
| 2 | **Create Media + Upload Thumbnail Valid (Sukses)** | `POST http://127.0.0.1:8000/api/creator-studio/media` | **Authorization → Bearer Token**: `{{creator_token}}`<br>**Body → `form-data`**:<br>- `title` (`Text`)<br>- `type` (`Text`)<br>- `creator` (`Text`)<br>- `year` (`Text`)<br>- `duration` (`Text`)<br>- `thumbnail` (`File`, pilih gambar `.jpg`/`.png`/`.webp` ≤ 10 MB) | **201 Created** — Mengembalikan `data.thumbnail` (`thumbnails/...`) dan `data.thumbnail_url` (`http://127.0.0.1:8000/storage/thumbnails/...`) |
| 3 | **Verifikasi URL Publik & File Lokal** | Buka nilai `thumbnail_url` di **Browser** | Copy URL dari respons JSON lalu buka di browser (`http://127.0.0.1:8000/storage/thumbnails/...`) | Gambar tampil di browser & file fisik tersimpan di `storage/app/public/thumbnails/` |
| 4 | **Upload File Tidak Valid (Gagal)** | `POST http://127.0.0.1:8000/api/creator-studio/media` | **Body → `form-data`**: pada `thumbnail` pilih file non-gambar (misal `.pdf` / `.txt`) atau ukuran > 10 MB | **422 Unprocessable Content** — Error validasi pada field `thumbnail` |
| 5 | **List & Detail Creator Studio (Sukses)** | `GET /api/creator-studio/media` & `GET /api/creator-studio/media/{{media_id}}` | **Authorization → Bearer Token**: `{{creator_token}}` | **200 OK** — Data konten tampil lengkap dengan `thumbnail_url` |
| 6 | **Update Media + Ganti Thumbnail (Sukses)** | `POST http://127.0.0.1:8000/api/creator-studio/media/{{media_id}}` | **Authorization → Bearer Token**: `{{creator_token}}`<br>**Body → `form-data`**:<br>- `_method`: `PATCH` (`Text`)<br>- `title`: judul baru (`Text`)<br>- `thumbnail`: file gambar baru (`File`) | **200 OK** — Data & `thumbnail_url` terupdate; file thumbnail lama otomatis terhapus |
| 7 | **Delete Media (Sukses)** | `DELETE http://127.0.0.1:8000/api/creator-studio/media/{{media_id}}` | **Authorization → Bearer Token**: `{{creator_token}}` | **200 OK** — Record terhapus dari database dan file thumbnail ikut terhapus dari storage |
| 8 | **Logout `creator`** | `POST http://127.0.0.1:8000/api/auth/logout` | **Authorization → Bearer Token**: `{{creator_token}}` | **200 OK** — Token creator diblacklist |

> **Catatan penting saat Update dengan Upload File di Postman**:
> Pada PHP/Laravel, request `PATCH` dengan `multipart/form-data` tidak mem-parsing file upload secara native. Karena itu di Postman gunakan method **`POST`** ke `/api/creator-studio/media/{id}` dengan field `form-data` **`_method = PATCH`** (method spoofing). Jika hanya update teks tanpa file, `PATCH` dengan JSON `raw` dapat dipakai langsung.

---

## 5. Pengujian Otomatis (PHPUnit)

Selain pengujian manual via Postman, seluruh alur Modul 5 juga dapat diverifikasi lewat automated test pada [tests/Feature/FlipPlayModul5Test.php](file:///D:/UNIVERSITAS%20MUHAMMADIYAH%20MALANG/SEMESTER%205/PEMROGRAMAN%20WEB/TUGAS%20MODUL/MODUL%205/DEMO/TUGAS_MODUL_PRATIKUM_PEMROGRAMAN_WEB/tests/Feature/FlipPlayModul5Test.php):

```bash
php -d extension=pdo_sqlite vendor\phpunit\phpunit\phpunit
```

Test mencakup 10 test case (66 assertions) meliputi registrasi default role `user`, login/me/logout blacklist JWT, pemisahan public vs protected route (`401`), pembatasan role `user` pada Creator Studio (`403`), `CreatorSeeder`, CRUD Creator Studio dengan upload/replace/delete file thumbnail, validasi tipe & ukuran file (`422`), serta proteksi endpoint koleksi user.
