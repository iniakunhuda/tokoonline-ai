# TUTORIAL — Jadikan TokoHuda Toko WebMCP

> **Konsep**: *Agent belanja, manusia yang bayar.* Website mendaftarkan tool-nya sendiri via **WebMCP** (`document.modelContext`), sehingga AI agent bisa mencari produk, memasukkan ke keranjang, dan checkout langsung di halaman — tanpa API/selenium/screen-scraping.

Branch `main` ini adalah **toko biasa** (STEP A–F sudah jadi: produk, cart, render, toast, log). Yang hilang satu bagian: **STEP G — registrasi 4 tool WebMCP**. Di tutorial ini kita menambahkannya satu per satu.

Hasil akhirnya ada di branch [`webmcp`](https://github.com/iniakunhuda/tokoonline-ai/tree/webmcp) — gunakan sebagai cheat sheet kalau tersesat.

---

## Prasyarat

- **Google Chrome**
- **Akun Google** (untuk AI Studio)
- Editor teks apa pun (VS Code, dll.)

## Step 0 — Jalankan tokonya

```bash
git clone https://github.com/iniakunhuda/tokoonline-ai.git
cd tokoonline-ai
git checkout main            # pastikan di branch main

npx serve .                  # → http://localhost:3000
# atau tanpa install apa-apa:
python3 -m http.server 8000  # → http://localhost:8000/index.html
```

Buka di Chrome. Coba manual: klik `+` di salah satu produk, buka 🛒 Keranjang, klik **Checkout →**. Kalau semua jalan, kamu siap.

> **Kenapa harus `http://localhost`?** localStorage & ekstensi WebMCP lebih terjamin lewat http — jangan pakai `file://`.

## Step 1 — Register Google AI Studio

1. Buka [**aistudio.google.com**](https://aistudio.google.com).
2. **Sign in dengan akun Google** kamu (register otomatis kalau belum pernah).
3. Kalau diminta ketentuan layanan, setujui. Selesai — kamu sudah punya akses chat Gemini.

## Step 2 — Install ekstensi WebMCP

1. Buka Chrome Web Store: [**WebMCP - Model Context Tools**](https://chromewebstore.google.com/detail/webmcp-model-context-tool/gbpdfapgefenggkahomfgkhfehlcenpd).
2. Klik **Add to Chrome** → **Add extension**.
3. Pin extension-nya (menu 🧩 → pin) biar gampang diakses.

## Step 3 — Cek `document.modelContext`

Dengan tab toko (`http://localhost:3000`) terbuka, buka **DevTools (F12) → Console**, jalankan:

```js
document.modelContext
```

Kalau ekstensi aktif, objek `modelContext` ada di situ. Dari titik ini setiap `registerTool()` yang kita panggil akan langsung terlihat oleh AI agent di tab yang sama.

---

## Step 4 — Tool 1: `list_products`

Buka `index.html`, cari komentar **`STEP G`** (sebelum `STEP H - Init`). Tambahkan blok ini:

```js
if (!('modelContext' in document)) {
  console.warn('WebMCP not available — document.modelContext not found');
} else {

  // ── Tool 1: list_products ───────────────────────────────────
  document.modelContext.registerTool({
    name: 'list_products',
    description: 'Mengembalikan katalog produk lengkap dalam bentuk array JSON: id, name, brand, category, price, in_stock, dan desc.',
    inputSchema: {
      type: 'object',
      properties: {}
    },
    execute: async () => {
      mcpLog('list_products', `→ returned ${PRODUCTS.length} products`);
      return {
        type: 'text',
        text: JSON.stringify({ success: true, products: PRODUCTS })
      };
    }
  });

}
```

Anatomi satu tool WebMCP:

| Bagian | Fungsi |
|---|---|
| `name` | Nama tool yang dipanggil agent |
| `description` | **Dibaca agent untuk memutuskan kapan pakai tool ini** — tulis jelas |
| `inputSchema` | JSON Schema parameter yang boleh dikirim agent |
| `execute` | Fungsi yang jalan saat agent memanggil. Wajib return `{ type: 'text', text: '…' }` |

**Test**: reload halaman, buka chat di AI Studio (tab yang sama / sesuai arahan ekstensi), coba prompt:

> *"Toko ini jual apa aja?"*

Agent akan memanggil `list_products` → baris baru muncul di panel **⚡ WebMCP Log** di bawah halaman.

## Step 5 — Tool 2: `filter_products`

Masih di dalam blok `else { … }` (sebelum kurung penutup), tambahkan:

```js
  // ── Tool 2: filter_products ─────────────────────────────────
  document.modelContext.registerTool({
    name: 'filter_products',
    description: 'Filter products by category, maximum price, and/or stock availability. Updates the visible product grid.',
    inputSchema: {
      type: 'object',
      properties: {
        category: {
          type: 'string',
          enum: ['earbuds', 'speaker', 'powerbank', 'charger', 'kabel', 'mouse', 'keyboard', 'mikrofon', 'webcam', 'smartwatch', 'storage', 'router'],
          description: 'Kategori produk untuk difilter.'
        },
        max_price: {
          type: 'number',
          description: 'Harga maksimum dalam Rupiah (inclusive).'
        },
        in_stock: {
          type: 'boolean',
          description: 'Jika true, hanya produk yang tersedia.'
        }
      }
    },
    execute: async ({ category, max_price, in_stock } = {}) => {
      const result = PRODUCTS.filter(p =>
        (!category  || p.category === category) &&
        (!max_price || p.price    <= max_price) &&
        (in_stock   === undefined || p.in_stock === in_stock)
      );
      mcpLog('filter_products',
        ` cat=${category||'*'} price≤${max_price||'*'} stock=${in_stock??'*'} → ${result.length} results`);
      renderGrid(result);
      return {
        type: 'text',
        text: JSON.stringify({ success: true, count: result.length, products: result })
      };
    }
  });
```

Perhatikan: `execute` tidak hanya mengembalikan data — dia juga `renderGrid(result)`, jadi **grid di layar ikut berubah** saat agent memfilter. Itu trik demo yang bagus: manusia melihat apa yang agent pikirkan.

**Test**:

> *"Cari headphone yang harganya di bawah Rp 2 juta yang ready stock"*

→ Agent memanggil `filter_products(category: "earbuds", max_price: 2000000, in_stock: true)`, grid menyaring sendiri.

## Step 6 — Tool 3: `add_to_cart`

```js
  // ── Tool 3: add_to_cart ─────────────────────────────────────
  document.modelContext.registerTool({
    name: 'add_to_cart',
    description: 'Menambahkan produk ke keranjang berdasarkan product_id. Keranjang tersimpan di localStorage.',
    inputSchema: {
      type: 'object',
      required: ['product_id'],
      properties: {
        product_id: {
          type: 'integer',
          description: 'ID produk yang akan ditambahkan (dari list_products atau filter_products).'
        },
        qty: {
          type: 'integer',
          description: 'Jumlah yang ditambahkan. Default 1.',
          minimum: 1,
          maximum: 99
        }
      }
    },
    execute: async ({ product_id, qty = 1 } = {}) => {
      mcpLog('add_to_cart', ` product_id=${product_id} qty=${qty}`);
      const result = window.addToCart(product_id, qty);
      return {
        type: 'text',
        text: JSON.stringify(result)
      };
    }
  });
```

Catatan: `add_to_cart` **tidak menulis logika cart sendiri** — dia memanggil `window.addToCart()` (STEP D), fungsi yang sama dipakai tombol `+` di UI. Satu sumber kebenaran, dua pintu masuk (manusia klik, agent panggil tool). Validasi stok & produk-not-found sudah ditangani di sana.

**Test**:

> *"Beli 2 unit powerbank Anker"*

→ `add_to_cart(product_id: 8, qty: 2)` → badge **✓ In Cart** muncul, cart drawer & counter ter-update live.

## Step 7 — Tool 4: `checkout`

```js
  // ── Tool 4: checkout ─────────────────────────────────────────
  document.modelContext.registerTool({
    name: 'checkout',
    description: 'Selesaikan pembelian: validasi cart lalu redirect browser ke halaman checkout.',
    inputSchema: {
      type: 'object',
      properties: {}
    },
    execute: async () => {
      mcpLog('checkout', '→ redirect ke halaman checkout');
      const ok = window.goToCheckout();
      return {
        type: 'text',
        text: JSON.stringify(ok
          ? { success: true, message: 'Redirect ke halaman checkout' }
          : { success: false, error: 'Keranjang kosong, tidak ada yang bisa di-checkout' })
      };
    }
  });

  console.log('%c⚡ TokoHuda WebMCP Store', 'font-size:14px;color:#6c47ff;font-weight:bold');
  console.log('4 tool terdaftar via document.modelContext');
}
```

`checkout` sengaja **tidak melakukan pembayaran** — dia cuma redirect ke `checkout.html` tempat manusia mengisi alamat & memilih pembayaran. Inilah batas keamanan demo: *agent belanja, manusia yang bayar.*

**Test**:

> *"Sudah, checkout dong"*

→ Browser redirect ke halaman checkout → isi data → **Buat Pesanan** → order ID muncul (demo, tanpa pembayaran sungguhan).

---

## Step 8 — Full demo flow

Satu percakapan berantai untuk presentasi:

1. *"Cari headphone yang harganya di bawah Rp 2 juta yang ready stock"*
2. *"Yang kedua keren, beli 2"*
3. *"Sudah, checkout dong"*

Setiap langkah memunculkan panggilan tool di **⚡ WebMCP Log**, grid & cart ikut berubah — audiens melihat agent bekerja secara live.

## Deploy (opsional)

```bash
vercel          # framework: Other, tanpa build settings
```

Atau push ke GitHub lalu import di [vercel.com/new](https://vercel.com/new). WebMCP tetap jalan karena semuanya client-side.

## Troubleshooting

| Gejala | Solusi |
|---|---|
| `document.modelContext` → `undefined` | Pastikan ekstensi terpasang & aktif di tab, lalu reload halaman |
| Tool tidak muncul di chat AI | Reload halaman toko setelah setiap edit `index.html`; cek console untuk `registerTool` error |
| Cart hilang saat ganti port | Cart per-origin di localStorage — `localhost:3000` ≠ `localhost:8000` |
| Buka via `file://` macet | Pakai `npx serve` / `python3 -m http.server` |
