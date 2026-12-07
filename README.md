# Teman Layar X Sekai Drama

[![License](https://img.shields.io/github/license/lordivan11/temenlayarxsekaidrama)](https://github.com/lordivan11/temenlayarxsekaidrama/blob/main/LICENSE)
[![Repository](https://img.shields.io/badge/GitHub-Teman%20Layar%20X%20Sekai%20Drama-blue?logo=github)](https://github.com/lordivan11/temenlayarxsekaidrama)

![Preview](public/preview.png)

**Teman Layar X Sekai Drama** adalah platform streaming drama pendek (vertical drama) modern yang menghadirkan berbagai konten dari beberapa platform populer. Dibangun menggunakan teknologi web terkini untuk memberikan performa maksimal dan pengalaman pengguna yang nyaman.

## Persyaratan Sistem

Sebelum memulai, pastikan komputer Anda sudah terinstal:

- [Node.js](https://nodejs.org/) (Versi 18 LTS atau 20 LTS disarankan)
- Git (Opsional)

## Panduan Instalasi (Localhost)

Ikuti langkah-langkah berikut untuk menjalankan project ini di komputer Anda.

### 1. Clone Repository

Buka terminal, lalu jalankan:

```bash
git clone https://github.com/lordivan11/temenlayarxsekaidrama.git
```

Masuk ke folder project:

```bash
cd temenlayarxsekaidrama
```

### 2. Install Dependencies

```bash
npm install
```

Atau gunakan Yarn atau pnpm:

```bash
yarn install
# atau
pnpm install
```

### 3. Konfigurasi Environment Variable

Salin file `.env.example` menjadi `.env`, kemudian sesuaikan konfigurasi environment sesuai kebutuhan project.

### 4. Jalankan Development Server

```bash
npm run dev
```

Buka browser dan kunjungi:

http://localhost:3000

## Script Perintah

| Command         | Fungsi                         |
| --------------- | ------------------------------ |
| `npm run dev`   | Menjalankan server development |
| `npm run build` | Membuat build production       |
| `npm run start` | Menjalankan build production   |
| `npm run lint`  | Memeriksa gaya penulisan kode  |

## Struktur Folder

```text
src/
├── app/                    # Halaman & Routing (Next.js App Router)
│   ├── (auth)/             # Route Group untuk fitur Login/Register
│   ├── (main)/             # Route Group untuk konten utama (Home, Search)
│   ├── api/                # API Routes untuk integrasi backend
│   ├── drama/              # Halaman detail & Video player
│   └── layout.tsx          # Root layout aplikasi
├── components/             # Reusable UI Components
│   ├── ui/                 # Base components (Shadcn UI)
│   ├── player/              # Komponen khusus video player
│   ├── cards/               # Komponen card drama/koleksi
│   └── layouts/             # Navbar, Sidebar, Footer
├── hooks/                   # Custom React Hooks
├── lib/                     # Helper functions & konfigurasi library
├── services/                # Logic fetching data & business logic
├── types/                   # TypeScript interfaces & types definitions
└── styles/                  # Global CSS & Tailwind configuration
```

## Kustomisasi

### Menghapus Popup Donasi QRIS

Jika ingin menghapus popup donasi yang muncul di halaman detail, Anda dapat memberikan komentar pada pemanggilan komponen `QrisDonationPopup` di dalam file `src/app/detail/layout.tsx`.

Ubah pemanggilan:

```tsx
<QrisDonationPopup />
```

Menjadi komentar:

```tsx
{
  /* <QrisDonationPopup /> */
}
```

---

**Teman Layar X Sekai Drama** — Teman menonton drama favorit Anda.
