
<script setup>
import { ref, computed, watch } from 'vue'

// ==========================================
// 1. MENERIMA PRODUK DARI APP.VUE
// ==========================================

const props = defineProps({
    produk: {
        type: Array,
        default: () => []
    }
})

const emit = defineEmits(['transaksi-selesai'])

// ==========================================
// 2. DATA KASIR
// ==========================================

const pencarian = ref('')
const kategoriAktif = ref('Semua')
const keranjang = ref([])
const namaPelanggan = ref('')

// Kategori otomatis mengikuti produk yang ditambahkan
const kategori = computed(() => {
    const daftarKategori = props.produk
        .map(item => item.kategori)
        .filter(Boolean)

    return ['Semua', ...new Set(daftarKategori)]
})

// ==========================================
// 3. PREVIEW GAMBAR PRODUK
// ==========================================

const gambarPreview = ref(null)

function bukaGambar(gambar) {
    if (!gambar) return
    gambarPreview.value = gambar
}

function tutupGambar() {
    gambarPreview.value = null
}

// ==========================================
// 4. FILTER DAN PENCARIAN PRODUK
// ==========================================

const produkTampil = computed(() => {
    return props.produk.filter(item => {
        const namaProduk = (item.nama || '').toLowerCase()
        const kataKunci = pencarian.value.toLowerCase()

        const cocokNama = namaProduk.includes(kataKunci)

        const cocokKategori =
            kategoriAktif.value === 'Semua' ||
            item.kategori === kategoriAktif.value

        return cocokNama && cocokKategori
    })
})

// ==========================================
// 5. PERHITUNGAN KERANJANG
// ==========================================

const totalItem = computed(() =>
    keranjang.value.reduce(
        (total, item) => total + item.jumlah,
        0
    )
)

const subtotal = computed(() =>
    keranjang.value.reduce(
        (total, item) => total + Number(item.harga || 0) * item.jumlah,
        0
    )
)

const pajak = computed(() => subtotal.value * 0)

const totalBayar = computed(() => subtotal.value + pajak.value)

// ==========================================
// 6. FORMAT RUPIAH
// ==========================================

const formatRupiah = angka => {
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0
    }).format(angka || 0)
}

// ==========================================
// 7. TAMBAH PRODUK KE KERANJANG
// ==========================================

function tambahProduk(produkPilihan) {
    if (!produkPilihan || produkPilihan.stok <= 0) {
        alert('Stok produk sedang habis!')
        return
    }

    const ditemukan = keranjang.value.find(
        item => item.id === produkPilihan.id
    )

    if (ditemukan) {
        if (ditemukan.jumlah >= produkPilihan.stok) {
            alert('Jumlah melebihi stok produk!')
            return
        }

        ditemukan.jumlah++
    } else {
        keranjang.value.push({
            ...produkPilihan,
            jumlah: 1
        })
    }
}

// ==========================================
// 8. UBAH JUMLAH PRODUK
// ==========================================

function ubahJumlah(item, perubahan) {
    const jumlahBaru = item.jumlah + perubahan

    if (jumlahBaru <= 0) {
        hapusProduk(item.id)
        return
    }

    const dataProduk = props.produk.find(
        p => p.id === item.id
    )

    if (!dataProduk) {
        alert('Produk tidak ditemukan!')
        return
    }

    if (jumlahBaru > dataProduk.stok) {
        alert('Stok produk tidak mencukupi!')
        return
    }

    item.jumlah = jumlahBaru
}

// ==========================================
// 9. HAPUS PRODUK DARI KERANJANG
// ==========================================

function hapusProduk(id) {
    keranjang.value = keranjang.value.filter(
        item => item.id !== id
    )
}

// ==========================================
// 10. DATA PEMBAYARAN
// ==========================================

const modalPembayaran = ref(false)
const modalStruk = ref(false)

const metodePembayaran = ref('Tunai')
const uangDiterima = ref(0)
const ukuranStruk = ref('58mm')

const qrisImage = ref('')

const transaksiTerakhir = ref(null)

// Menghitung kembalian
const kembalian = computed(() => {
    return Math.max(
        0,
        uangDiterima.value - totalBayar.value
    )
})

// ==========================================
// 11. MEMBUKA MODAL PEMBAYARAN
// ==========================================

function checkout() {
    if (keranjang.value.length === 0) {
        alert('Keranjang masih kosong!')
        return
    }

    metodePembayaran.value = 'Tunai'
    uangDiterima.value = 0
    modalPembayaran.value = true
}

// ==========================================
// 12. NOMOR TRANSAKSI
// ==========================================

function buatNomorTransaksi() {
    return 'TRX-' + Date.now().toString().slice(-8)
}

// ==========================================
// 13. PROSES PEMBAYARAN
// ==========================================

function prosesPembayaran() {
    if (keranjang.value.length === 0) return

    if (
        metodePembayaran.value === 'Tunai' &&
        uangDiterima.value < totalBayar.value
    ) {
        alert('Uang pembayaran masih kurang!')
        return
    }

    // Pastikan stok masih tersedia sebelum transaksi
    for (const item of keranjang.value) {
        const dataProduk = props.produk.find(
            p => p.id === item.id
        )

        if (!dataProduk || dataProduk.stok < item.jumlah) {
            alert(`Stok ${item.nama} tidak mencukupi!`)
            return
        }
    }

    // Menyimpan daftar barang yang dibeli
    const daftarBelanja = keranjang.value.map(item => ({
        id: item.id,
        nama: item.nama,
        harga: Number(item.harga || 0),
        hargaBeli: Number(item.hargaBeli || 0),
        jumlah: item.jumlah,
        total: Number(item.harga || 0) * item.jumlah,
        modal: Number(item.hargaBeli || 0) * item.jumlah
    }))

    // Mengurangi stok produk dari data bersama App.vue
    keranjang.value.forEach(item => {
        const dataProduk = props.produk.find(
            p => p.id === item.id
        )

        if (dataProduk) {
            dataProduk.stok -= item.jumlah
        }
    })

    // Menyimpan informasi transaksi
   // Membuat data transaksi
    const dataTransaksi = {
        id: Date.now(),
        nomor: buatNomorTransaksi(),
        tanggal: new Date(),
        pelanggan: namaPelanggan.value.trim() || 'Pelanggan Umum',
        metode: metodePembayaran.value,
        items: daftarBelanja,
        subtotal: subtotal.value,
        pajak: pajak.value,
        total: totalBayar.value,

        totalModal: daftarBelanja.reduce(
            (total, item) => total + item.modal,
            0
        ),

        keuntungan: daftarBelanja.reduce(
            (total, item) => total + (item.total - item.modal),
            0
        ),

        uangDiterima:
            metodePembayaran.value === 'Tunai'
                ? uangDiterima.value
                : totalBayar.value,

        kembalian:
            metodePembayaran.value === 'Tunai'
                ? kembalian.value
                : 0
    }

// Simpan untuk ditampilkan pada struk
transaksiTerakhir.value = dataTransaksi

// Kirim transaksi ke App.vue
emit('transaksi-selesai', dataTransaksi)

    // Menutup pembayaran dan menampilkan struk
    modalPembayaran.value = false
    modalStruk.value = true

    keranjang.value = []
    namaPelanggan.value = ''
}

// ==========================================
// 14. CETAK STRUK
// ==========================================

function cetakStruk() {
    window.print()
}

// ==========================================
// 15. TRANSAKSI BARU
// ==========================================

function transaksiBaru() {
    modalStruk.value = false
    transaksiTerakhir.value = null
    metodePembayaran.value = 'Tunai'
    uangDiterima.value = 0
}

// ==========================================
// 16. RESET PEMBAYARAN
// ==========================================

watch(metodePembayaran, () => {
    uangDiterima.value = 0
})
</script>


<template>
    <main class="main-container">
        <div class="pos-layout">
            <!--KATALOG PRODUK -->
            <section class="panel catalog-section">
                <div class="panel-header">
                    <div>
                        <h3> Katalog Produk</h3>
                        <p> Pilih produk untuk dimasukan ke keranjang kasir</p>
                    </div>
                    <span class="badge-count">{{ produkTampil.length}} Produk</span>
                </div>
                <div class="search-box">
                    <span>🔍</span>
                    <input v-model="pencarian" placeholder="Cari nama barang...">
                </div>

                <div class="category-filters">
                    <button
                    v-for="kat in kategori"
                    :key="kat"
                    :class="{ active: kategoriAktif === kat }"
                    @click="kategoriAktif = kat"
                    >
                    {{ kat }}
                    </button>
                </div>

                <div class="product-grid">
                    <div 
                    v-for="item in produkTampil"
                    :key="item.id"
                    class="product-card"
                    @click="item.stok > 0 && tambahProduk(item)"
                    >
                    <div class="product-img" style="background: #ffffff;">
                       <img
                            :src="item.gambar"
                            :alt="item.nama"
                            class="gambar-produk1"
                            @click.stop="bukaGambar(item.gambar)"
                        />
                    </div>
                    <div class="product-info">
                        <small>{{ item.kategori }}</small>
                        <h4> {{ item.nama }} </h4>
                        <div class="product-price-row">
                            <strong>{{ formatRupiah(item.harga) }}</strong>
                            <span class="stock-badge" :class="{ 'out': item.stok === 0 }">
                                Stok: {{ item.stok }}
                            </span>
                        </div>
                    </div>
                </div>
                <div v-if="produkTampil.length === 0" class="empty-state">
                    <p> Produk tidak ditemukan </p>
                </div>
            </div>
        </section>
        <!--KERANJANG & CHECKOUT --->
        <section class="panel cart-section">
            <div class="cart-header">
                <div>
                    <h3> Keranjang Belanja</h3>
                    <p>{{ totalItem }} item dipilih </p>
                </div>
                <span class="cart-icon-badge">🛒</span>
            </div>

            <div class="form-group">
                <label> Nama Pelanggan </label>
                <input v-model="namaPelanggan" placeholder="Nama pembeli (opsional)..."> 
            </div>

            <div class="cart-items-container">
                <div v-if="keranjang.length === 0" class="empty-cart">
                    <span>🛍️</span>
                    <strong>Keranjang Kosong</strong>
                    <small>Silahkan klik produk di sebelah kiri untuk mulai transaksi kasir.</small>
                </div>

                <div v-for="item in keranjang" :key="item.id" class="cart-item">
                    <div class="cart-item-emoji" :style="{ background: item.warna }"><img :src="item.gambar" :alt="item.nama" class="gambar-produk1"/></div>
                    <div class="cart-item-detail">
                        <strong> {{ item.nama }} </strong>
                        <small>{{ formatRupiah(item.harga) }}</small>
                        <div class="qty-control">
                            <button @click.stop="ubahJumlah(item, -1)">−</button>
                            <span>{{ item.jumlah }}</span>
                            <button @click.stop="ubahJumlah(item, 1)">+</button>
                        </div>
                    </div>
                    <div class="cart-item-right">
                        <b>{{ formatRupiah(item.harga * item.jumlah) }}</b>
                        <button class="btn-remove" @click.stop="hapusProduk(item.id)">✕</button>
                    </div>
                </div>
            </div>
            <div class="cart-summary">
                <div class="summary-now">
                    <span>Subtotal</span>
                    <strong> {{ formatRupiah(subtotal) }} </strong>
                </div>
                <div class="summary-row">
                    <span>Pajak (0%)</span>
                    <strong>{{ formatRupiah(pajak) }}</strong>
                </div>
                <div class="summary-row total-pay">
                    <span>Total Tagihan</span>
                    <strong>{{ formatRupiah(totalBayar) }}</strong>
                </div>
                <button class="btn-checkout" @click="checkout">
                    Proses Pembayaran ➔
                </button>
            </div>
        </section>
        </div>
    </main>
    <!--Modal Pembayaran -->
    <div v-if="modalPembayaran" class="modal-overlay">
        <div class="payment-modal">

            <div class="modal-heading">
                <div>
                    <h2>Pembayaran</h2>
                    <p>Selesaikan transaksi pelanggan</p>
                </div>
                <button class="modal-close" @click="modalPembayaran = false">✕</button>
            </div>
            <div class="payment-total">
                <span>Total Tagihan</span>
                <h1>{{ formatRupiah(totalBayar) }}</h1>
            </div>

            <label class="payment-label">Pilih Metode Pembayaran</label>

            <div class="payment-methods">
                <button
                class="payment-method"
                :class="{ selected: metodePembayaran === 'Tunai'}"
                @click="metodePembayaran = 'Tunai'"
                >
                <span class="method-icon cash-icon">💵</span>
                <strong>Tunai / Qris</strong>
                <small>Bayar dengan uang tunai</small>
                </button>

                <button 
                class="payment-method"
                :class="{ selected: metodePembayaran === 'QRIS' }"
                @click="metodePembayaran = 'QRIS'"
                >
                <span class="method-icon qris-icon">▦</span>
                <strong>QRIS</strong>
                <small>Scan Kode QR Pembayaran </small>
                </button>
            </div>
            
        <!-- PEMBAYARAN TUNAI -->
        <div v-if="metodePembayaran === 'Tunai'" class="payment-detail">

            <label>Uang Diterima</label>

            <div class="cash-input">
                <span>Rp</span>
                <input
                    type="number"
                    v-model.number="uangDiterima"
                    min="0"
                    placeholder="Masukkan nominal uang"
                />
            </div>

            <div class="quick-cash">
                <button
                    v-for="nominal in [
                        totalBayar,
                        50000,
                        100000,
                        200000,
                        500000
                    ].filter((n, i, a) => n > 0 && a.indexOf(n) === i).sort((a,b) => a-b)"
                    :key="nominal"
                    @click="uangDiterima = nominal"
                >
                    {{ formatRupiah(nominal) }}
                </button>
            </div>

            <div class="change-box">
                <span>Kembalian</span>
                <strong>{{ formatRupiah(kembalian) }}</strong>
            </div>

            <p
                v-if="uangDiterima > 0 && uangDiterima < totalBayar"
                class="payment-warning"
            >
                Uang pelanggan masih kurang
                {{ formatRupiah(totalBayar - uangDiterima) }}
            </p>

        </div>

        <!-- PEMBAYARAN QRIS -->
        <div v-else class="payment-detail qris-detail">

            <div class="qris-logo">

                <div class="qris-frame">

                    <img
                        v-if="qrisImage"
                        :src="qrisImage"
                        alt="QRIS Toko"
                    />

                    <div v-else class="qris-placeholder">
                        <span>▦</span>
                        <strong>QRIS Toko</strong>
                        <small>Gambar QRIS resmi toko belum dipasang</small>
                    </div>

                </div>

                <strong>Scan QRIS untuk Membayar</strong>

                <p>
                    Pastikan pembayaran sudah berhasil diterima
                    sebelum mengonfirmasi transaksi.
                </p>

                <div class="qris-amount">
                    {{ formatRupiah(totalBayar) }}
                </div>

            </div>

        </div>

        <!-- TOMBOL PEMBAYARAN -->
        <div class="payments-actions">

            <button
                class="btn-cancel"
                @click="modalPembayaran = false"
            >
                Batal
            </button>

            <button
                class="btn-confirm-payment"
                @click="prosesPembayaran"
                :disabled="
                    metodePembayaran === 'Tunai' &&
                    uangDiterima < totalBayar
                "
            >
                Konfirmasi Pembayaran
            </button>

        </div>
        </div>
        </div>



    <!-- Modal Struk --->
    <div v-if="modalStruk && transaksiTerakhir" class="modal-overlay receipt-overlay">
        <div class="receipt-modal">

            <div class="receipt-heading no-print">
                <div class="success-icon">✓</div>
                <h2>Pembayaran Berhasil</h2>
                <p>Transaksi berhasil disimpan. Berikut struk pelanggan.</p>
            </div>
            
            <div class="receipt-toolbar no-print">
                <label> Ukuran Kertas</label>
                <select v-model="ukuranStruk">
                    <option value="58mm">Thermal 58 mm</option>
                    <option value="80mm">Thermal 80 mm</option>
                </select>
            </div>

            <!-- Area Cetak Struk -->
            <div class="receipt-paper" :class="ukuranStruk === '80mm' ? 'receipt-80' : 'receipt-58'">

                <div class="receipt-store">
                    <h2>Baby Shop</h2>
                    <p>Perlengkapan Baby Terbaik</p>
                    <p>Terima Kasih Telah berbelanja!</p>
                </div>

                <div class="receipt-divider"></div>

                <div class="receipt-meta">
                    <div>
                        <span>No. Transaksi</span>
                        <strong>{{ transaksiTerakhir.nomor }}</strong>
                    </div>
                    <div>
                        <span>Tanggal</span>
                        <strong>
                            {{ transaksiTerakhir.tanggal.toLocaleDateString('id-ID') }}
                        </strong>
                    </div>
                     <div>
                        <span>Waktu</span>
                        <strong>
                            {{ transaksiTerakhir.tanggal.toLocaleTimeString('id-ID') }}
                        </strong>
                    </div>
                     <div>
                        <span>Pelanggan</span>
                        <strong>
                            {{ transaksiTerakhir.pelanggan }}
                        </strong>
                    </div>
                </div>

                <div class="receipt-table">
                    <div class="receipt-table-heading">
                        <span>Produk</span>
                        <span>Jumlah</span>
                        <span>Total</span>
                    </div>

                    <div 
                    v-for="item in transaksiTerakhir.items"
                    :key="item.id"
                    class="receipt-product"
                    >
                    <div class="receipt-product-name">
                        <strong>{{ item.nama }}</strong>
                        <small>{{ formatRupiah(item.harga) }}</small>
                    </div>
                    <span class="receipt-quantity">
                        {{ item.jumlah }}
                    </span>

                    <strong class="receipt-product-total">
                        {{ formatRupiah(item.total) }}
                    </strong>
                    </div>
                </div>

                <div class="receipt-divider"></div>

                <div class="receipt-calculation">
                    <div>
                        <span>Subtotal</span>
                        <strong>{{ formatRupiah(transaksiTerakhir.subtotal) }}</strong>
                    </div>
                    <div>
                        <span>Pajak</span>
                        <strong>{{ formatRupiah(transaksiTerakhir.pajak)}}</strong>
                    </div>
                    <div class="receipt-grand-total">
                        <span>Total</span>
                        <strong> {{ formatRupiah(transaksiTerakhir.total) }}</strong>
                    </div>
                    <div>
                        <span>Metode</span>
                        <strong>{{ transaksiTerakhir.metode}}</strong>
                    </div>
                    <div>
                        <span>Uang Diterima</span>
                        <strong>{{ formatRupiah(transaksiTerakhir.uangDiterima)}}</strong>
                    </div>
                    <div>
                        <span>Kembalian</span>
                        <strong>{{ formatRupiah(transaksiTerakhir.kembalian) }}</strong>
                    </div>
                </div>
                <div class="receipt-divider"></div>

                <div class="receipt-footer">
                    <strong>TERIMA KASIH</strong>
                    <p>Barang yang sudah dibeli tidak dapat ditukar kembali</p>
                    <p>*** Simpan Struk sebagai bukti pembayaran ***</p>
                </div>

            </div>
            <div class="receipt-actions no-print">
                <button class="btn-receipt-close" @click="transaksiBaru">
                    Transaksi Baru
                </button>

                <button class="btn-receipt-print" @click="cetakStruk">
                    🖨 Cetak Struk
                </button>
            </div>
        </div>
    </div>
    <!--Popup preview gambar--->
   <!-- POPUP PREVIEW GAMBAR -->
        <div
            v-if="gambarPreview"
            class="modal-gambar"
            @click.self="tutupGambar"
        >
            <div class="modal-gambar-content">

                <button
                    class="tutup-gambar"
                    @click="tutupGambar"
                >
                    ×
                </button>

                <img
                    :src="gambarPreview"
                    alt="Preview gambar produk"
                />

            </div>
        </div>
    
</template>


<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');

/* GLOBAL RESET UNTUK VUE SFC FULL SCREEN */
:global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:global(html), :global(body), :global(#app) {
    width: 100% !important;
    height: 100% !important;
    margin: 0% !important;
    padding: 0% !important;
    font-family: 'Plus Jakarta Sans', sans-serif;
    background: #f4f7fe ;
}
.main-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 28px 36px;
    min-width: 0;
    overflow-y: auto;
}
.topbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 24px;
}
.topbar h1 { font-size: 24px; font-weight: 800; color: #9e844d; }
.topbar p { font-size: 12px; color: #9e844d; margin-top: 4px; }
.topbar-right { display: flex; align-items: center; gap: 16px; }

.date-box {
    background: #ffffff;
    border: 1px solid #e0e5ed;
    padding: 8px 14px;
    border-radius: 10px;
    font-size: 11px;
    color: #9e844d;
    font-weight: 500;
}
.pos-layout {
    display: grid;
    grid-template-columns: 1fr 380px;
    gap: 20px;
    align-items: start;
}

.panel {
    background: #ffffff;
    border-radius: 16px;
    border: 1px solid #e0e5ed;
    padding: 22px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.02);
}
.panel-header, .cart-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
}
.panel-header h3, .cart-header h3 { font-size: 15px; font-weight: 700; color: #a49e48; }
.panel-header p { font-size: 11px; color: #a59e4a; margin-top: 2px; }

.badge-count {
    background: #e0e5ed;
    color: #9e844d;
    padding: 6px 10px;
    font-size: 11px;
    font-weight: 700;
}

.search-box {
    display: flex;
    align-items: center;
    background: #f4f7fe;
    border: 1px solid #e0e5ed;
    border-radius: 10px;
    padding: 0 12px;
    height: 42px;
    margin-bottom: 14px;
}

.search-box input {
    border: none;
    background: transparent;
    outline: none;
    flex: 1;
    padding-left: 8px;
    font-size: 12px;
    color: #9e844d;
}

.category-filters {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    margin-bottom: 16px;
    padding-bottom: 4px;
}

.category-filters button {
    background: #f4f7fe;
    border: 1px solid #e0e5ed;
    color: #9e844d;
    padding: 7px 14px;
    border-radius: 8px;
    font-size: 11px;
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
    transition: all 0.2s;
}

.category-filters button.active {
    background: #9e844d;
    color: white;
    border-color: #9e844d;
}

/*PRODUCT GRID*/
.product-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;

    max-height: 550px;
    overflow-y: auto;
    overflow-x: hidden;
    padding: 5px 10px 10px 5px;
}
.product-grid::-webkit-scrollbar {
    width: 6px;
}
.product-grid::-webkit-scrollbar-track {
    background: #f1f1f1;
    border-radius: 10px;
}
.product-grid::-webkit-scrollbar-thumb {
    background: #b8b8d8;
    border-radius: 10px;
}
.product-grid::-webkit-scrollbar-thumb:hover {
    background: #b8b8d8;
}
.product-card {
    border: 1px solid #e0e5ed;
    border-radius: 12px;
    padding: 10px;
    cursor: pointer;
    background: #fff;
    transition: all 0.2s ease;
    display: flex;
    flex-direction: column;
}
.product-card:hover {
    transform: translateY(-2px);
    border-color: #ad945e;
    box-shadow: 0 6px 16px rgba(67, 24, 255, 0.08);
}
.product-img {
    height: 100px;
    border-radius: 8px;
    display: grid;
    place-items: center;
    font-size: 12px; /* Ubah dari 38px agar teks alt tidak raksasa */
    margin-bottom: 8px;
    overflow: hidden;
}

.product-info small { font-size: 9px; color: #a3AED0; font-weight: 600; text-transform: uppercase; }
.product-info h4 {
    font-size: 12px;
    font-weight: 700;
    color: #9e844d;
    margin: 5px 0 10px;

    min-height: 36px;
    height: auto;

    line-height: 1.5;
    overflow: visible;

    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.product-price-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.product-price-row strong { font-size: 11px; color: #9e844d; }
.stock-badge { font-size: 9px; background: #e0e5ed; color: #05cd99 ; padding: 2px 6px; border-radius: 4px; font-weight: 600; }
.stock-badge.out { background: #ffe2ed; color: #ee5d50;}

.empty-state {
    grid-column: 1 / -1;
    text-align: center;
    padding: 40px;
    color: #707eae;
    font-size: 12px;
}

/* CART SECTION */
.form-group { margin-bottom: 14px;}
.form-group label {display: block; font-size: 11px; font-weight: 700; color: #9e844d; margin-bottom: 6px; }
.form-group input {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #e0e5ed;
    border-radius: 8px;
    font-size: 11px;
    outline: none;
    background: #f4f7fe;
    color: #9e844d;
}
.cart-items-container {
    min-height: 200px;
    max-height: 260px;
    overflow-y: auto;
    border-top: 1px solid #f0f3f9;
    border-bottom: 1px solid #f0f3f9;
    padding: 10px 0;
    margin-bottom: 12px;
}
.empty-cart {
    height: 180px; 
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #707eae;
    gap: 6px;
}
.empty-cart span { font-size: 32px;}
.empty-cart strong { font-size: 12px; color: #9e844d; }
.empty-cart small { font-size: 10px; max-width: 200px; }

.cart-item {
    display: flex;
    align-items: center;
    gap: 12px;
    width: 100%;
    padding: 14px 0;
    border-bottom: 1px solid #eee;
    box-sizing: border-box;
}

.cart-item-emoji {
    width: 105px;
    height: 105px;
    background: transparent !important;
    box-shadow: none !important;
}

.cart-item-detail { flex: 1; display: flex; flex-direction: column; gap: 2px;}
.cart-item-detail strong { font-size: 11px; color: #707eae; }
.cart-item-detail small { font-size: 10px; color: #9e844d; font-weight: 600; }

.qty-control {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 4px;
}

.qty-control button {
    width: 20px;
    height: 20px;
    border: 1px solid #e0e5ed;
    background: white;
    border-radius: 4px;
    color: #a1813c;
    font-weight: 700;
    cursor: pointer;
}

.qty-control span { font-size: 11px; font-weight: 700; }

.cart-item-right {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 6px;
}

.cart-item-right b { font-size: 11px; color: #a3AED0;}
.btn-remove {
    background: transparent;
    border: none;
    color: #ee5d50;
    font-size: 12px;
    cursor: pointer;
    font-weight: bold;
}

/*SUMMARY & CHECKOUT */
.cart-summary { display: flex; flex-direction: column; gap: 8px; }
.summary-row {
    display: flex;
    justify-content: space-between;
    font-size: 11px;
    color: #9e844d;
}
.summary-row strong { color: #a1813c; }

.summary-row.total-pay {
    border-top: 1px dashed #e0e5ed;
    padding-top: 8px;
    margin-top: 2px;
    font-size: 13px;
}
.summary-row.summary-row.total-pay strong { color: #a1813c; font-size: 15px; }

.btn-checkout {
    width: 100%;
    background: #a1813c;
    color: white;
    border: none;
    padding: 12px;
    border-radius: 10px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    margin-top: 6px;
    box-shadow: 0 4px 12px rgba(219, 176, 37, 0.25);
    transition: background 0.2s;
}
.btn-checkout:hover { background: #a1813c;}

/* OTHER PAGES*/
.other-page-panel {
    background: white;
    border-radius: 16px;
    border: 1px solid #e0e5ed;
    padding: 60px 20px;
    text-align: center;
}
.welcome-box .tag { font-size: 10px; font-weight: 700; color: #9e844d; letter-spacing: 1px; }
.welcome-box h2 { font-size: 20px; color: #a1813c; margin: 10px 0 6px; }
.welcome-box p { font-size: 12px; color: #9e844d; margin-bottom: 20px; }

.btn-primary {
    background: #a1813c;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 8px;
    font-weight: 700;
    font-size: 11px;
    cursor: pointer;
}

.footer {
    text-align: center;
    font-size: 10px;
    color: #707eae;
    margin-top: auto;
    padding-top: 20px;
}

/*RESPONSIVE DESIGN*/
@media (max-width: 992px) {
    .pos-layout{ grid-template-columns: 1fr; }
    .sidebar { width: 72px; min-width: 72px; padding: 20px 10px; }
    .brand h2, .brand small, .menu-text, .menu-dot, .user-info, .menu-label { display: none; } 
    .brand { justify-content: center; padding-left: 0; }
    .menu-item { justify-content: center; padding: 12px; }
}
/*-----------------------------
    MODAL PEMBAYARAN
-------------------------------*/
.modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: rgba(20, 25, 55, 0.55);
    backdrop-filter: blur(5px);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.payment-modal {
    background: white;
    width: 100%;
    max-width: 510px;
    max-height: 90vh;
    overflow-y: auto;
    border-radius: 20px;
    padding: 26px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
    animation: modalMasuk .25s ease;
}
@keyframes modalMasuk {
    from { opacity: 0; transform: translateY(15px); }
    to { opacity: 1; transform: translateY(0); }
}
.modal-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 22px;
}
.modal-heading h2 {
    font-size: 20px;
    color: #a1813c;
}
.modal-heading p {
    font-size: 12px;
    color: #9e844d;
    margin-top: 5px;
}
.modal-close {
    width: 34px;
    height: 34px;
    border: none;
    border-radius: 9px;
    background: #f1f3fa;
    color: #a1813c;
    cursor: pointer;
}
.payment-total {
    padding: 20px;
    border-radius: 14px;
    background: linear-gradient(120deg, #a1813c, #9e844d);
    color: white;
    margin-bottom: 22px;
}
.payment-total span {
    font-size: 12px;
    opacity: .85;
}
.payment-total h1 {
    font-size: 27px;
    margin-top: 7px;
}
.payment-label,
.payment-detail label {
    display: block;
    color: #a1813c;
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 10px;
}

.payment-methods {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
}
.payment-method {
    background: white;
    border: 1.5px solid #e5e9f2;
    border-radius: 13px;
    padding: 16px 10px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 7px;
    cursor: pointer;
    transition: .2s;
}
.payment-method:hover {
    border-color: #a1813c;
    transform: translateY(-2px);
}
.payment-method.selected {
    background: #f4f1ff;
    border: 2px solid #a1813c;
}
.method-icon {
    width: 43px;
    height: 43px;
    border-radius: 12px;
    display: grid;
    place-items: center;
    font-size: 23px;
}

.cash-icon { background: #e5e9f2; }
.qris-icon { 
    background: #eee9ff;
    color: #a1813c;
    font-size: 30px;
}

.payment-method strong {
    font-size: 12px;
    color: #a1813c;
}
.payment-method small {
    font-size: 10px;
    color: #9e844d;
}
.payment-detail {
    margin-top: 22px;
}
.cash-input {
    display: flex;
    align-items: center;
    border: 1px solid #dfe4ef;
    border-radius: 11px;
    padding: 0 13px;
    height: 48px;
    gap: 10px;
    color: #a1813c;
    font-weight: 700;
}
.cash-input input {
    border: none;
    outline: none;
    width: 100%;
    font-size: 14px;
    color: #a1813c;
    background: transparent;
}
.quick-cash {
    display: flex;
    flex-wrap: wrap;
    gap: 7px;
    margin-top: 12px;
}
.quick-cash button {
    background: #f3f5fb;
    color: #a1813c;
    border: 1px solid #e5e9f2;
    border-radius: 7px;
    padding: 7px 10px;
    font-size: 10px;
    cursor: pointer;
}
.quick-cash button:hover {
    background: #eee9ff;
}
.change-box {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #eaf9f1;
    padding: 14px;
    border-radius: 10px;
    margin-top: 16px;
    color: #188b5a;
    font-size: 12px;
}
.change-box strong {
    font-size: 16px;
}
.payment-warning {
    color: #e05252;
    font-size: 11px;
    margin-top: 9px;
}
.qris-detail {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    background: #f8f7ff;
    padding: 20px;
    border-radius: 14px;
}
.qris-logo {
    color: #a1813c;
    font-size: 23px;
    font-weight: 900;
    margin-bottom: 12px;
}
.qris-frame {
    width: 190px;
    height: 190px;
    padding: 8px;
    background: white;
    border: 1px solid #e5e5ef;
    border-radius: 12px;
    margin-bottom: 15px;
}
.qris-frame img {
    width: 100%;
    height: 100%;
    object-fit: contain;
}
.qris-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 8px;
    color: #a3AED0;
}
.qris-placeholder span {
    font-size: 65px;
    color: #a1813c;
}
.qris-placeholder strong {
    font-size: 13px;
}
.qris-placeholder small {
    font-size: 10px;
}
.qris-detail > strong {
    font-size: 13px;
    color: #a1813c;
}
.qris-detail p {
    font-size: 11px;
    color: #9e844d;
    margin-top: 7px;
    max-width: 300px;
}
.qris-amount {
    font-size: 19px;
    font-weight: 800;
    color: #a1813c;
    margin-top: 13px;
}
.payments-actions {
    display: flex;
    gap: 10px;
    margin-top: 24px;
}
.payments-actions button {
    flex: 1;
    padding: 13px;
    border-radius: 10px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
}
.btn-cancel {
    background: white;
    border: 1px solid #e0e5ed;
    color: #a1813c;
}
.btn-confirm-payment {
    flex: 1;
    background: #a1813c;
    border: none;
    color: white;
    padding: 13px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn-confirm-payment:hover:not(:disabled) {
    background: #87692e;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(161, 129, 60, 0.2);
}

.btn-confirm-payment:disabled {
    background: #c9b98f;
    opacity: 0.65;
    cursor: not-allowed;
    transform: none;
    box-shadow: none;
}

/* MODAL STRUK*/

.receipt-modal {
    width: 100%;
    max-width: 440px;
    max-height: 94vh;
    overflow-y: auto;
    background: white;
    border-radius: 18px;
    padding: 22px;
    animation: modalMasuk .25s ease;
}

.receipt-heading {
    text-align: center;
    margin-bottom: 18px;
}
.success-icon {
    width: 48px;
    height: 48px;
    display: grid;
    place-items: center;
    margin: 0 auto 12px;
    border-radius: 50%;
    background: #e5f7ef;
    color: #20a56b;
    font-size: 25px;
    font-weight: 800;
}
.receipt-heading h2 {
    font-size: 18px;
    color: #a1813c;
}
.receipt-heading p {
    font-size: 11px;
    color: #9e844d;
    margin-top: 5px;
}
.receipt-toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 14px;
    font-size: 11px;
    color: #a1813c;
}
.receipt-toolbar select {
    border: 1px solid #e0e5ed;
    padding: 8px 10px;
    border-radius: 8px;
    color: #a1813c;
    background: white;
    outline: none;
}
/*KERTAS THERMAL */

.receipt-paper {
    background: white;
    color: #111;
    margin: auto;
    padding: 12px;
    font-family: 'Arial', sans-serif;
    font-size: 10px;
    border: 1px dashed #d6d6d6;
    overflow-wrap: anywhere;
}

.receipt-58 { width: 58mm; }
.receipt-80 { width: 80mm; }

.receipt-store {
    text-align: center;
    line-height: 1.6;
}

.receipt-store h2 {
    font-size: 19px;
    font-weight: 900;
    margin-bottom: 3px;
}

.receipt-store p {
    font-size: 10px;
}
.receipt-divider {
    border-top: 1px dashed #333;
    margin: 10px 0;
}

.receipt-meta {
    display: flex;
    flex-direction: column;
    gap: 5px;
}
.receipt-meta div,
.receipt-calculation div {
    display: flex;
    justify-content: space-between;
    gap: 8px;
}

.receipt-meta span,
.receipt-calculation span {
    color: #555;
}
.receipt-meta strong,
.receipt-calculation strong {
    text-align: right;
}
.receipt-table-heading {
    display: flex;
    justify-content: space-between;
    font-weight: 800;
    margin-bottom: 9px;
}
.receipt-product {
    margin-bottom: 9px;
}
.receipt-product > strong {
    display: block;
    font-size: 10px;
    margin-bottom: 4px;
}
.receipt-product div {
    display: flex;
    justify-content: space-between;
    gap: 6px;
}
.receipt-calculation {
    display: flex;
    flex-direction: column;
    gap: 7px;
}
.receipt-grand-total {
    padding: 8px 0;
    margin: 3px 0;
    border-top: 1px dashed #333;
    border-bottom: 1px dashed #333;
    font-size: 13px;
    font-weight: 900;
}
.receipt-footer {
    text-align: center;
    line-height: 1.7;
}
.receipt-footer strong {
    font-size: 13px;
}
.receipt-footer p {
    font-size: 9px;
}
.receipt-actions {
    display: flex;
    gap: 10px;
    margin-top: 18px;
}

.receipt-actions button {
    flex: 1;
    padding: 12px;
    border-radius: 9px;
    border: none;
    font-size: 11px;
    font-weight: 700;
    cursor: pointer;
}
.btn-receipt-close{
    background: #f0f3f9;
    color: #a1813c;
}
.btn-receipt-print {
    background: #a1813c;
    color: white;
}

/*PENATURAN CETAK THERMAL*/
@media print {
    @page {
        size: auto;
        margin: 0;
    }

    :global(html),
    :global(body),
    :global(#app) {
        width: auto !important;
        height: auto !important;
        min-height: 0 !important;
        background: white !important;
        overflow: hidden; 
    }

    :global(body *) {
        visibility: hidden !important;
    }
    .receipt-paper,
    .receipt-paper * {
        visibility: visible !important;
    } 
    .receipt-paper {
        position: absolute !important;
        left: 0 !important;
        top: 0 !important;
        margin: 0 !important;
        border: none !important;
        box-shadow: none !important;
        padding: 3mm !important;
        color: #000;
        background: #fff !important;
        overflow: visible !important;
    }
    .receipt-paper.receipt-58 {
        width: 58mm !important;
    }
    .receipt-paper.receipt-80 {
        width: 58mm !important;
    }
}
/*RESPONSIVE MODAL*/
@media (max-width: 600px) {
    .modal-overlay {
        padding: 10px;
    }

    .payment-modal,
    .receipt-modal {
        padding: 17px;
        border-radius: 14px;
    }
    .payment-total h1 {
        font-size: 23px;
    }
}
/* CATALOG PRODUCT PAGE */

.catalog-page {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 25px;
    color: #a1813c;
}
/* HEADER */
.catalog-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.catalog.header p{
    font-size: 25px;
    font-weight: 800;
    color: #a1813c;
    margin-bottom: 7px;
}
.catalog-header p {
    color: #dfe4ef;
    font-size: 13px;
}
.catalog-add-button {
    display: flex;
    align-items: center;
    gap: 9px;
    background: #a1813c;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition:0.2s;
}
.catalog-add-button:hover {
    background: #a1813c;
    box-shadow: 0 5px 14px rgba(160, 159, 47, 0.2);
}
.catalog-add-button span {
    font-size: 19px;
    line-height: 12px;
}

/*SUMMARY CARDS */

.catalog-summary {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 17px;
}
.summary-card {
    background: #fff;
    border: 1px solid #edf0f7;
    border-radius: 14px;
    padding: 20px;
    display: flex;
    align-items: center;
    gap: 15px;
    min-width: 0;
    box-shadow: 0 3px 12px rgba(40, 55, 100, 0.025);
}
.summary-icon {
    width: 46px;
    height: 46px;
    min-width: 46px;
    border-radius: 12px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 21px;
    font-weight: 700;
}

.summary-icon.purple {
    background: #f0ecff;
    color: #a1813c;
}
.summary-icon.blue {
    background: #eaf3ff;
    color: #a1813c;
}
.summary-icon.green {
    background: #e8f8ef;
    color: #20a56b;
}
.summary-icon.orange {
    background: #fff3e7;
    color: #ed963d;
}
.summary-card p {
    font-size: 12px;
    color: #9e844d;
    margin-bottom: 4px;
}
.summary-card h3 {
    font-size: 22px;
    font-weight: 800;
    color: #a1813c;
    margin-bottom: 4px;
}
.summary-card small {
    color: #9e844d;
    font-size: 10px;
}

/*CONTAINER PRODUCT*/
.catalog-container {
    background: #fff;
    border: 1px solid #edf0f7;
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 3px 12px rgba(40, 55, 100, 0.025);
}
/*TOOLBAR*/
.catalog-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 22px;
}
.catalog-toolbar h3 {
    font-size: 17px;
    font-weight: 800;
    margin-bottom: 6px;
}
.catalog-toolbar p {
    color: #9e844d;
    font-size: 12px;
}
.catalog-total {
    background: #f3f5fb;
    color: #a1813c;
    font-size: 11px;
    font-weight: 700;
    padding: 8px 12px;
    border-radius: 8px;
}
/*FILTER*/
.catalog-filter p {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 18px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}
.catalog-search {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 280px;
    max-width: 100%;
    height: 42px;
    padding: 0 13px;
    border: 1px solid #e9edf5;
    border-radius: 9px;
    background: #fff;
}
.catalog-search span {
    font-size: 23px;
    color: #e6e484;
}
.catalog-search input {
    border: none;
    outline: none;
    width: 100%;
    font-size: 12px;
    color: #a1813c;
    background: transparent;
}
.catalog-search input::placeholder {
    color: #9b9924;
}
.catalog-categories {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
}
.catalog-categories button {
    background: #fff;
    border: 1px solid #e9edf5;
    color: #e6e484;
    padding: 9px 13px;
    border-radius: 8px;
    font-size: 11px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.2s;
}
.catalog-categories button:hover{
    border-color: #a1813c;
    color: #a1813c;
}
.catalog-categories button.selected {
    background: #a1813c;
    border-color: #a1813c;
    color: white;
}
/* PRODUCT GRID */

.catalog-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 17px;
}

.catalog-product-card {
  border: 1px solid #edf0f7;
  border-radius: 13px;
  overflow: hidden;
  background: #fff;
  transition: 0.25s;
  min-width: 0;
}

.catalog-product-card:hover {
  transform: translateY(-4px);
  border-color: #dcd5ff;
  box-shadow: 0 8px 22px rgba(40, 55, 100, 0.08);
}

/* GAMBAR PRODUK */

.catalog-product-image {
  height: 165px;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.catalog-product-image > span:first-child {
  font-size: 65px;
}

.catalog-stock-label {
  position: absolute;
  top: 11px;
  right: 11px;
  padding: 6px 9px;
  border-radius: 6px;
  font-size: 9px;
  font-weight: 700;
}

.label-ready {
  background: #e6f8ef;
  color: #15945b;
}

.label-low {
  background: #fff1e2;
  color: #d98225;
}

/* INFORMASI PRODUK */

.catalog-product-info {
  padding: 15px;
}

.catalog-product-category {
  display: inline-block;
  color: #6842ff;
  background: #f1eeff;
  padding: 5px 8px;
  border-radius: 5px;
  font-size: 9px;
  font-weight: 700;
  margin-bottom: 10px;
}

.catalog-product-info h4 {
  font-size: 13px;
  line-height: 1.5;
  font-weight: 700;
  color: #1b2559;
  min-height: 39px;
  margin-bottom: 16px;
}

.catalog-product-bottom {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 8px;
  border-top: 1px solid #f0f2f7;
  padding-top: 13px;
}

.catalog-product-bottom small {
  display: block;
  color: #a0a9c1;
  font-size: 10px;
  margin-bottom: 6px;
}

.catalog-product-bottom h3 {
  font-size: 13px;
  font-weight: 800;
  color: #4318ff;
  white-space: nowrap;
}

.catalog-stock {
  text-align: right;
}

.catalog-stock strong {
  display: block;
  font-size: 11px;
  color: #1b2559;
}

/* EMPTY STATE */

.catalog-empty {
  grid-column: 1 / -1;
  text-align: center;
  padding: 55px 15px;
}

.catalog-empty span {
  font-size: 35px;
  color: #aab3ca;
}

.catalog-empty h3 {
  font-size: 15px;
  margin: 12px 0 7px;
  color: #1b2559;
}

.catalog-empty p {
  color: #929dbd;
  font-size: 12px;
}

/* RESPONSIVE */

@media (max-width: 1200px) {
  .catalog-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .catalog-summary {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 850px) {
  .catalog-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .catalog-filter {
    align-items: flex-start;
    flex-direction: column;
  }
}

@media (max-width: 550px) {
  .catalog-header {
    align-items: flex-start;
    flex-direction: column;
    gap: 15px;
  }

  .catalog-summary {
    grid-template-columns: 1fr;
  }

  .catalog-container {
    padding: 15px;
  }

  .catalog-grid {
    gap: 10px;
  }

  .catalog-product-image {
    height: 115px;
  }

  .catalog-product-image > span:first-child {
    font-size: 45px;
  }

  .catalog-product-info {
    padding: 11px;
  }

  .catalog-product-info h4 {
    font-size: 11px;
  }

  .catalog-product-bottom h3 {
    font-size: 11px;
  }
}
.gambar-produk1 {
  width: 90px;
  height: 90px;
  object-fit: cover;
  border-radius: 10px;
}
.gambar-produk2 {
 width: 100% !important;   /* Agar memenuhi lebar kotak */
  height: 160px !important;  /* Sesuaikan tinggi area gambar (misal 160px) */
  object-fit: cover !important; /* Supaya gambar tidak gepeng */
  border-radius: 12px;
  display: block;
}
/* POPUP PREVIEW GAMBAR */

.modal-gambar {
    position: fixed;
    inset: 0;
    z-index: 10000;

    background: rgba(0, 0, 0, 0.65);
    backdrop-filter: blur(5px);

    display: flex;
    justify-content: center;
    align-items: center;

    padding: 20px;
}

.modal-gambar-content {
    position: relative;

    background: #ffffff;
    padding: 15px;

    width: 100%;
    max-width: 450px;

    border-radius: 18px;

    display: flex;
    justify-content: center;
    align-items: center;

    animation: popupGambar 0.25s ease;
}

.modal-gambar-content img {
    width: 100%;
    max-height: 75vh;

    object-fit: contain;
    border-radius: 12px;
}

.tutup-gambar {
    position: absolute;
    top: -13px;
    right: -13px;

    width: 35px;
    height: 35px;

    border: none;
    border-radius: 50%;

    background: #a1813c;
    color: white;

    font-size: 23px;
    cursor: pointer;

    display: flex;
    justify-content: center;
    align-items: center;

    box-shadow: 0 3px 10px rgba(0,0,0,0.2);
}

.tutup-gambar:hover {
    background: #87692e;
}

@keyframes popupGambar {
    from {
        opacity: 0;
        transform: scale(0.85);
    }

    to {
        opacity: 1;
        transform: scale(1);
    }
}


</style>