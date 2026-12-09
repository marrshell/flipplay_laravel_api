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

## 4. Cara & Tempat Pengujian Lengkap di Postman (Siap Copy-Paste)

### A. Persiapan Server & Cara Masuk ke Postman

1. **Nyalakan MySQL** (Laragon / XAMPP) dan pastikan database `flipplay_db` aktif.
2. **Jalankan server API Laravel** di terminal pada folder root proyek:
   ```bash
   php artisan serve
   ```
   Biarkan terminal tetap terbuka. Server API aktif di **`http://127.0.0.1:8000`**.
3. **Buka aplikasi Postman**, lalu pilih salah satu dari 2 cara:
   - **Cara Otomatis (Paling Cepat)**: Klik **Import** → pilih file `FlipPlay_Modul5.postman_collection.json` di root proyek → semua request, URL, body, dan script penyimpan token otomatis tersedia.
   - **Cara Manual (Copy-Paste satu per satu)**: Klik **New → HTTP** di Postman, lalu ikuti langkah-langkah berurutan di bawah ini (tinggal copy-paste URL, Header, dan Body JSON-nya).

> **Header wajib pada semua request**:
> - Key: `Accept` | Value: `application/json`
> *(Untuk request ber-body JSON, tambahkan Key: `Content-Type` | Value: `application/json`, atau pilih **Body → raw → JSON** di Postman).*

---

### B. Langkah 1 — Uji Public Route, Validasi, & Register (`user`)

#### 1. Register Akun `user` (Sukses — `201 Created`)
Sekaligus membuktikan field `"role": "creator"` yang dikirim user akan **diabaikan** dan tetap menjadi `"user"`.
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/register
  ```
- **Authorization**: `No Auth`
- **Headers**:
  ```text
  Accept: application/json
  Content-Type: application/json
  ```
- **Body → `raw` → `JSON`** *(copy-paste)*:
  ```json
  {
      "name": "User Demo FlipPlay",
      "email": "userdemo@flipplay.test",
      "password": "password123",
      "role": "creator"
  }
  ```
- **Expected Response (`201 Created`)**:
  ```json
  {
      "message": "User registered successfully.",
      "user": {
          "id": 2,
          "name": "User Demo FlipPlay",
          "email": "userdemo@flipplay.test",
          "role": "user"
      }
  }
  ```

#### 2. Register Akun (Gagal Validasi — `422 Unprocessable Content`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/register
  ```
- **Authorization**: `No Auth`
- **Body → `raw` → `JSON`** *(copy-paste)*:
  ```json
  {
      "name": "",
      "email": "bukan-email",
      "password": "123"
  }
  ```
- **Expected Response (`422 Unprocessable Content`)**: JSON berisi pesan error validasi pada `name`, `email`, dan `password`.

#### 3. Akses Public Route Katalog Media Tanpa Token (Sukses — `200 OK`)
- **Method**: `GET`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/media
  ```
- **Authorization**: `No Auth`
- **Headers**: `Accept: application/json`
- **Expected Response (`200 OK`)**: Daftar media tampil tanpa login. (Untuk detail 1 media: `GET http://127.0.0.1:8000/api/media/1`).

#### 4. Akses Protected Route Tanpa Token (Gagal — `401 Unauthorized`)
Uji endpoint `/api/auth/me` dan `/api/creator-studio/media` **tanpa token**:
- **Uji 1 — Method**: `GET`
  ```text
  http://127.0.0.1:8000/api/auth/me
  ```
- **Uji 2 — Method**: `GET`
  ```text
  http://127.0.0.1:8000/api/creator-studio/media
  ```
- **Authorization**: `No Auth`
- **Headers**: `Accept: application/json`
- **Expected Response (`401 Unauthorized`)**:
  ```json
  {
      "message": "Unauthenticated."
  }
  ```

---

### C. Langkah 2 — Uji Login, RBAC Role `user`, Koleksi, & Logout Token Blacklist

#### 5. Login Gagal — Password Salah (`401 Unauthorized`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/login
  ```
- **Authorization**: `No Auth`
- **Body → `raw` → `JSON`** *(copy-paste)*:
  ```json
  {
      "email": "userdemo@flipplay.test",
      "password": "passwordsalah"
  }
  ```
- **Expected Response (`401 Unauthorized`)**:
  ```json
  {
      "message": "Invalid email or password."
  }
  ```

#### 6. Login sebagai `user` (Sukses — `200 OK`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/login
  ```
- **Authorization**: `No Auth`
- **Body → `raw` → `JSON`** *(copy-paste)*:
  ```json
  {
      "email": "userdemo@flipplay.test",
      "password": "password123"
  }
  ```
- **Expected Response (`200 OK`)**: Mengembalikan `token` JWT. **Salin nilai `token`** dari respons ini (selanjutnya disebut `<USER_TOKEN>`), dan catat nilai `user.id` (misal `2`).

#### 7. Cek Profil `/me` sebagai `user` (Sukses — `200 OK`)
- **Method**: `GET`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/me
  ```
- **Authorization → Auth Type**: `Bearer Token` → paste `<USER_TOKEN>`
- **Headers**: `Accept: application/json`
- **Expected Response (`200 OK`)**: Profil `userdemo@flipplay.test` dengan `"role": "user"`.

#### 8. Role `user` Mengakses Creator Studio (Gagal — `403 Forbidden`)
Uji semua operasi Creator Studio memakai `<USER_TOKEN>`:
- **Uji List Creator Studio — Method**: `GET`
  ```text
  http://127.0.0.1:8000/api/creator-studio/media
  ```
  *(Authorization: `Bearer Token` = `<USER_TOKEN>`)*
- **Uji Create Creator Studio — Method**: `POST`
  ```text
  http://127.0.0.1:8000/api/creator-studio/media
  ```
  *(Authorization: `Bearer Token` = `<USER_TOKEN>`)*, **Body → `raw` → `JSON`**:
  ```json
  {
      "title": "Konten Ilegal User",
      "type": "movie",
      "creator": "User Demo",
      "year": 2026
  }
  ```
- **Uji Update / Delete Creator Studio** (`PATCH` atau `DELETE` ke `http://127.0.0.1:8000/api/creator-studio/media/1` dengan `<USER_TOKEN>`).
- **Expected Response untuk semuanya (`403 Forbidden`)**:
  ```json
  {
      "message": "Forbidden. You do not have permission to access this resource."
  }
  ```

#### 9. Logout `user` & Uji Token yang Sudah Logout (Sukses `200` lalu Gagal `401`)
1. **Jalankan Logout**:
   - **Method**: `POST`
   - **URL** *(copy-paste ke kolom URL Postman)*:
     ```text
     http://127.0.0.1:8000/api/auth/logout
     ```
   - **Authorization → Auth Type**: `Bearer Token` → paste `<USER_TOKEN>`
   - **Expected Response (`200 OK`)**:
     ```json
     {
         "message": "Successfully logged out."
     }
     ```
2. **Panggil ulang `/api/auth/me` memakai `<USER_TOKEN>` yang sama**:
   - **Method**: `GET`
   - **URL** *(copy-paste ke kolom URL Postman)*:
     ```text
     http://127.0.0.1:8000/api/auth/me
     ```
   - **Authorization → Auth Type**: `Bearer Token` → `<USER_TOKEN>` (yang baru di-logout)
   - **Expected Response (`401 Unauthorized`)**:
     ```json
     {
         "message": "Unauthenticated."
     }
     ```
   *(Membuktikan token yang sudah di-logout masuk blacklist dan tidak dapat digunakan lagi.)*

---

### D. Langkah 3 — Uji Role `creator` (Seeder), Creator Studio CRUD, & File Upload

#### 10. Login sebagai `creator` dari Seeder (Sukses — `200 OK`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/login
  ```
- **Authorization**: `No Auth`
- **Body → `raw` → `JSON`** *(copy-paste)*:
  ```json
  {
      "email": "creator@flipplay.test",
      "password": "password123"
  }
  ```
- **Expected Response (`200 OK`)**: Mengembalikan `user` dengan `"role": "creator"` dan `token` JWT. **Salin nilai `token`** ini (selanjutnya disebut `<CREATOR_TOKEN>`).

#### 11. Creator Studio — Tambah Konten + Upload Thumbnail Valid (Sukses — `201 Created`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/creator-studio/media
  ```
- **Authorization → Auth Type**: `Bearer Token` → paste `<CREATOR_TOKEN>`
- **Headers**: `Accept: application/json` *(jangan set `Content-Type` manual; biarkan Postman otomatis mengatur `multipart/form-data`)*
- **Body → pilih `form-data`** *(copy-paste key & value berikut)*:

| Key | Type | Value |
| :--- | :--- | :--- |
| `title` | `Text` | `FlipPlay Original Series` |
| `type` | `Text` | `series` |
| `creator` | `Text` | `Creator FlipPlay` |
| `year` | `Text` | `2026` |
| `duration` | `Text` | `45` |
| `thumbnail` | `File` | *(klik **Select Files**, pilih gambar `.jpg` / `.jpeg` / `.png` / `.webp` ukuran ≤ 10 MB)* |

- **Expected Response (`201 Created`)**:
  ```json
  {
      "data": {
          "id": 1,
          "title": "FlipPlay Original Series",
          "type": "series",
          "creator": "Creator FlipPlay",
          "year": 2026,
          "duration": 45,
          "thumbnail": "thumbnails/abc123xyz.jpg",
          "thumbnail_url": "http://127.0.0.1:8000/storage/thumbnails/abc123xyz.jpg",
          "created_at": "...",
          "updated_at": "..."
      }
  }
  ```
- **Verifikasi URL Publik & Penyimpanan Lokal**:
  1. **Copy nilai `thumbnail_url`** dari response Postman (`http://127.0.0.1:8000/storage/thumbnails/...`) lalu buka di **Browser** → gambar harus tampil langsung.
  2. Cek folder lokal `storage/app/public/thumbnails/` → file gambar tersimpan di sana.
  3. Catat nilai `data.id` dari response (pada contoh di bawah digunakan ID `1`; sesuaikan angkanya jika ID media di database Anda berbeda).

#### 12. Creator Studio — Upload File Tidak Valid (Gagal — `422 Unprocessable Content`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/creator-studio/media
  ```
- **Authorization → Auth Type**: `Bearer Token` → `<CREATOR_TOKEN>`
- **Body → `form-data`**:

| Key | Type | Value |
| :--- | :--- | :--- |
| `title` | `Text` | `Konten File Invalid` |
| `type` | `Text` | `movie` |
| `creator` | `Text` | `Creator FlipPlay` |
| `year` | `Text` | `2026` |
| `thumbnail` | `File` | *(pilih file selain gambar, misal `.pdf` atau `.txt`, atau gambar > 10 MB)* |

- **Expected Response (`422 Unprocessable Content`)**:
  ```json
  {
      "message": "Thumbnail harus berupa file gambar. (and 1 more error)",
      "errors": {
          "thumbnail": [
              "Thumbnail harus berupa file gambar.",
              "Format thumbnail harus jpg, jpeg, png, atau webp."
          ]
      }
  }
  ```

#### 13. Creator Studio — List & Detail Konten (Sukses — `200 OK`)
- **List semua konten di Creator Studio — Method**: `GET`
  ```text
  http://127.0.0.1:8000/api/creator-studio/media
  ```
  *(Authorization: `Bearer Token` = `<CREATOR_TOKEN>`)*
- **Detail 1 konten di Creator Studio — Method**: `GET` *(sesuaikan angka `1` dengan `id` media yang dibuat)*
  ```text
  http://127.0.0.1:8000/api/creator-studio/media/1
  ```
  *(Authorization: `Bearer Token` = `<CREATOR_TOKEN>`)*
- **Expected Response (`200 OK`)**: Menampilkan daftar/detail konten lengkap dengan `thumbnail` dan `thumbnail_url`.

#### 14. Creator Studio — Update Konten & Ganti Thumbnail (Sukses — `200 OK`)
- **Opsi A — Update teks saja (JSON)**:
  - **Method**: `PATCH`
  - **URL** *(sesuaikan angka `1` dengan `id` media)*:
    ```text
    http://127.0.0.1:8000/api/creator-studio/media/1
    ```
  - **Authorization → Auth Type**: `Bearer Token` → `<CREATOR_TOKEN>`
  - **Body → `raw` → `JSON`** *(copy-paste)*:
    ```json
    {
        "title": "FlipPlay Original Series (Edited)",
        "duration": 50
    }
    ```
- **Opsi B — Update teks sekaligus ganti file `thumbnail` (`form-data`)**:
  - **Method**: `POST`
  - **URL** *(sesuaikan angka `1` dengan `id` media)*:
    ```text
    http://127.0.0.1:8000/api/creator-studio/media/1
    ```
  - **Authorization → Auth Type**: `Bearer Token` → `<CREATOR_TOKEN>`
  - **Body → `form-data`**:

| Key | Type | Value |
| :--- | :--- | :--- |
| `_method` | `Text` | `PATCH` |
| `title` | `Text` | `FlipPlay Original Series Season 2` |
| `duration` | `Text` | `55` |
| `thumbnail` | `File` | *(pilih file gambar baru `.png`/`.jpg`)* |

  - **Expected Response (`200 OK`)**: Data terupdate, `thumbnail_url` berubah ke file baru, dan file gambar lama di `storage/app/public/thumbnails/` otomatis terhapus.

#### 15. Uji Koleksi User (`GET` / `POST` / `DELETE` — Protected `auth:api`)
*(Gunakan `<CREATOR_TOKEN>` atau `<USER_TOKEN>` sebelum logout; pada contoh URL di bawah digunakan ID user `2` dan ID media `1` — sesuaikan angkanya dengan `id` di database Anda).*
- **Tambah media ke koleksi user — Method**: `POST`
  ```text
  http://127.0.0.1:8000/api/users/2/collection
  ```
  **Body → `raw` → `JSON`**:
  ```json
  {
      "media_id": 1
  }
  ```
- **Lihat koleksi user — Method**: `GET`
  ```text
  http://127.0.0.1:8000/api/users/2/collection
  ```
- **Hapus media dari koleksi user — Method**: `DELETE`
  ```text
  http://127.0.0.1:8000/api/users/2/collection/1
  ```

#### 16. Creator Studio — Hapus Konten & File Thumbnail (Sukses — `200 OK`)
- **Method**: `DELETE`
- **URL** *(copy-paste ke kolom URL Postman, sesuaikan angka `1` dengan `id` media)*:
  ```text
  http://127.0.0.1:8000/api/creator-studio/media/1
  ```
- **Authorization → Auth Type**: `Bearer Token` → `<CREATOR_TOKEN>`
- **Expected Response (`200 OK`)**:
  ```json
  {
      "message": "Media berhasil dihapus"
  }
  ```
  *(Data di tabel `media` terhapus dan file gambar di `storage/app/public/thumbnails/` ikut terhapus.)*

#### 17. Logout `creator` (Sukses — `200 OK`)
- **Method**: `POST`
- **URL** *(copy-paste ke kolom URL Postman)*:
  ```text
  http://127.0.0.1:8000/api/auth/logout
  ```
- **Authorization → Auth Type**: `Bearer Token` → `<CREATOR_TOKEN>`
- **Expected Response (`200 OK`)**:
  ```json
  {
      "message": "Successfully logged out."
  }
  ```

---

## 5. Pengujian Otomatis (PHPUnit)

Selain pengujian manual via Postman, seluruh alur Modul 5 juga dapat diverifikasi lewat automated test pada [tests/Feature/FlipPlayModul5Test.php](file:///D:/UNIVERSITAS%20MUHAMMADIYAH%20MALANG/SEMESTER%205/PEMROGRAMAN%20WEB/TUGAS%20MODUL/MODUL%205/DEMO/TUGAS_MODUL_PRATIKUM_PEMROGRAMAN_WEB/tests/Feature/FlipPlayModul5Test.php):

```bash
php -d extension=pdo_sqlite vendor\phpunit\phpunit\phpunit
```

Test mencakup 10 test case (66 assertions) meliputi registrasi default role `user`, login/me/logout blacklist JWT, pemisahan public vs protected route (`401`), pembatasan role `user` pada Creator Studio (`403`), `CreatorSeeder`, CRUD Creator Studio dengan upload/replace/delete file thumbnail, validasi tipe & ukuran file (`422`), serta proteksi endpoint koleksi user.
