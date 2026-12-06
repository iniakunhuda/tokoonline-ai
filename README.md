# TokoHuda — WebMCP Demo Store

Toko online demo untuk menunjukkan **WebMCP** (`document.modelContext`): website mendaftarkan tool-nya sendiri sehingga AI agent (Claude) bisa berbelanja langsung di halaman.

- **UI**: sama persis dengan versi PHP (grid produk, cart drawer, toast, log aktivitas) + halaman [checkout.html](checkout.html).
- **Cart**: tersimpan di `localStorage` — tidak butuh server session.
- **Produk**: 23 item hardcoded di array `PRODUCTS` (Rp299rb–1,8jt): earbuds, speaker, powerbank, charger, kabel, mouse, keyboard, mikrofon, webcam, smartwatch, storage, router.

## WebMCP Tools

4 tool yang didaftarkan via `document.modelContext.registerTool()`:

| Tool | Deskripsi |
|------|-----------|
| `list_products` | Katalog lengkap (id, name, brand, category, price, in_stock, desc) |
| `filter_products` | Filter by `category`, `max_price`, dan/atau `in_stock` — sekaligus update grid |
| `add_to_cart` | Tambah produk by `product_id` + `qty` ke cart (localStorage) |
| `checkout` | Validasi cart lalu redirect browser ke halaman checkout |

## Running Lokal

```bash
npx serve .                    # → http://localhost:3000
# atau, tanpa install apa-apa:
python3 -m http.server 8000    # → http://localhost:8000/index.html
```

Membuka `index.html` langsung via `file://` juga biasanya jalan (script-nya inline), tapi untuk localStorage & ekstensi WebMCP lebih terjamin lewat `http://localhost`.

## Deploy ke Vercel

```bash
vercel          # framework: Other, tanpa build settings
```

Atau push repo ini ke GitHub lalu import di [vercel.com/new](https://vercel.com/new).

## Jalur 1 — Beli via Claude di Browser (WebMCP)

> Agent belanja, manusia yang bayar.

1. Install ekstensi Chrome [**WebMCP - Model Context Tools**](https://chromewebstore.google.com/detail/webmcp-model-context-tool/gbpdfapgefenggkahomfgkhfehlcenpd).
2. Buka URL toko (lokal via `npx serve` / `python3 -m http.server`, atau hasil deploy Vercel).
3. Saat halaman load, ekstensi menangkap registrasi 3 tool di atas.
4. Buka Claude, lalu percakapan biasa — contoh prompt:
   - *"Cari headphone yang harganya di bawah Rp 2 juta yang ready stock"*
   - → Claude memanggil `filter_products(category: "headphones", max_price: 2000000, in_stock: true)`
   - *"Beli 2 unit powerbank Anker"* → Claude memanggil `add_to_cart(product_id: 8, qty: 2)`
   - *"Sudah, checkout dong"* → Claude memanggil `checkout` → browser redirect ke halaman checkout
5. Grid, badge **✓ In Cart**, cart drawer, dan **⚡ WebMCP Log** di bawah halaman ter-update secara live setiap kali tool dipanggil.
6. Di halaman checkout: isi data pengiriman, pilih metode bayar (transfer/QRIS/COD), klik **Buat Pesanan** → muncul order ID (demo: tidak ada pembayaran sungguhan). Tombol **Checkout →** di drawer menuju halaman yang sama.

Catatan: `list_products` / `filter_products` / `add_to_cart` muncul di Claude karena halaman yang mendaftarkannya — tidak ada konfigurasi MCP di sisi Claude.

## Jalur 2 — Claude Desktop / Claude Code Langsung (Remote MCP Server)

> Agent mengendalikan server langsung, tanpa browser.

Claude Desktop & Claude Code **tidak** membaca `navigator.modelContext` di browser. Untuk jalur ini website perlu expose **remote MCP server** (MCP Streamable HTTP, misal endpoint `/api/mcp` di Vercel), lalu didaftarkan ke Claude:

```json
{
  "mcpServers": {
    "tokohuda": {
      "url": "https://<your-app>.vercel.app/api/mcp"
    }
  }
}
```

Konsekuensi arsitektur: cart harus pindah dari `localStorage` ke server → **baru DB dibutuhkan**. Rekomendasi simpel untuk Vercel:

- **Turso** (SQLite-compatible, serverless-friendly, free tier)

Tool-nya sama (`list_products`, `filter_products`, `add_to_cart` + tambahan `checkout`), hanya eksekusinya jadi server-side ( tulis ke DB ).

> Jalur 2 **belum diimplementasikan** di repo ini — jalur 1 sudah cukup untuk demo belanja via WebMCP.
