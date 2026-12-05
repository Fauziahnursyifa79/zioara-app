

<script setup>
import { ref, computed, watch, nextTick } from 'vue'
import JsBarcode from 'jsbarcode'

// ==========================================
// MENERIMA DATA PRODUK DARI APP.VUE
// ==========================================

const props = defineProps({
  produk: {
    type: Array,
    default: () => []
  }
})

// ==========================================
// STATE
// ==========================================

const produkDipilihId = ref('')
const barcodePreview = ref(null)
const jumlahCetak = ref(1)

// Menggunakan daftar produk dari App.vue
const produk = computed(() => props.produk)

// Menampung SVG barcode untuk setiap label cetak
const printBarcodeRefs = ref([])

// ==========================================
// PRODUK YANG DIPILIH
// ==========================================

const produkDipilih = computed(() => {
  return props.produk.find(
    item => String(item.id) === String(produkDipilihId.value)
  ) || null
})

// ==========================================
// FORMAT RUPIAH
// ==========================================

function formatRupiah(angka) {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    maximumFractionDigits: 0
  }).format(Number(angka) || 0)
}

// ==========================================
// PILIH PRODUK PERTAMA OTOMATIS
// ==========================================

watch(
  () => props.produk,
  (daftarProduk) => {
    if (daftarProduk.length > 0) {
      const masihAda = daftarProduk.some(
        item => String(item.id) === String(produkDipilihId.value)
      )

      if (!masihAda) {
        produkDipilihId.value = String(daftarProduk[0].id)
      }
    } else {
      produkDipilihId.value = ''
    }
  },
  { immediate: true, deep: true }
)

// ==========================================
// MEMBUAT TAMPILAN BARCODE
// ==========================================

async function tampilkanBarcode() {
  await nextTick()

  const item = produkDipilih.value

  if (!barcodePreview.value) return

  if (!item || !item.barcode) {
    barcodePreview.value.innerHTML = ''
    return
  }

  try {
    JsBarcode(barcodePreview.value, String(item.barcode), {
      format: 'CODE128',
      width: 2,
      height: 65,
      displayValue: true,
      fontSize: 13,
      fontOptions: 'bold',
      margin: 8,
      background: '#ffffff',
      lineColor: '#493629'
    })
  } catch (error) {
    barcodePreview.value.innerHTML = ''
    console.error('Gagal membuat barcode:', error)
  }
}

// Perbarui barcode setiap produk berubah
watch(
  produkDipilih,
  () => tampilkanBarcode(),
  { immediate: true, deep: true, flush: 'post' }
)

// ==========================================
// CETAK LABEL BARCODE
// ==========================================

async function cetakBarcode() {
    const item = produkDipilih.value

    if (!item) {
        alert('Pilih produk terlebih dahulu!')
        return
    }

    if (!item.barcode) {
        alert('Produk belum memiliki kode barcode!')
        return
    }

    const jumlah = Math.max(
        1,
        Math.min(500, Number(jumlahCetak.value) || 1)
    )

    // Siapkan elemen SVG untuk semua label
    printBarcodeRefs.value = []

    await nextTick()

    // Buat barcode pada setiap label
    printBarcodeRefs.value.forEach(svg => {
        if (svg) {
            JsBarcode(svg, String(item.barcode), {
                format: 'CODE128',
                width: 2,
                height: 45,
                displayValue: true,
                fontSize: 11,
                margin: 4,
                background: '#ffffff',
                lineColor: '#493629'
            })
        }
    })

    window.print()
}
</script>


<template>
  <div class="barcode-page">

    <!-- HEADER -->
    <div class="barcode-header">
      <div>
        <h2>Buat Barcode Produk</h2>
        <p>
          Pilih produk yang sudah tersimpan untuk membuat
          dan mencetak label barcode.
        </p>
      </div>
    </div>

    <!-- JIKA BELUM ADA PRODUK -->
    <div v-if="produk.length === 0" class="empty-barcode">
      <span>📦</span>
      <h3>Belum Ada Produk</h3>
      <p>
        Silakan tambahkan produk terlebih dahulu
        melalui halaman Tambah Produk.
      </p>
    </div>

    <!-- JIKA PRODUK SUDAH ADA -->
    <div v-else class="barcode-layout">

      <!-- KOLOM KIRI -->
      <div class="barcode-main">

        <div class="barcode-card">

          <div class="section-heading">
            <div class="section-icon">▥</div>

            <div>
              <h3>Pilih Produk</h3>
              <p>Pilih produk yang ingin dibuatkan barcode.</p>
            </div>
          </div>

          <!-- PILIH PRODUK -->
          <div class="form-group">
            <label>Nama Produk</label>

            <select v-model="produkDipilihId">
              <option
                v-for="item in produk"
                :key="item.id"
                :value="String(item.id)"
              >
                {{ item.nama }} - {{ item.barcode || 'Belum ada barcode' }}
              </option>
            </select>
          </div>

          <!-- INFORMASI PRODUK -->
          <div v-if="produkDipilih" class="product-information">

            <h4>Informasi Barang</h4>

            <div class="information-row">
              <span>Nama Produk</span>
              <strong>{{ produkDipilih.nama }}</strong>
            </div>

            <div class="information-row">
              <span>Kategori</span>
              <strong>{{ produkDipilih.kategori }}</strong>
            </div>

            <div class="information-row">
              <span>Merek</span>
              <strong>{{ produkDipilih.merek || '-' }}</strong>
            </div>

            <div class="information-row">
              <span>Ukuran / Varian</span>
              <strong>{{ produkDipilih.ukuran || '-' }}</strong>
            </div>

            <div class="information-row">
              <span>Harga Jual</span>
              <strong>{{ formatRupiah(produkDipilih.harga) }}</strong>
            </div>

            <div class="information-row">
              <span>Stok</span>
              <strong>
                {{ produkDipilih.stok }} {{ produkDipilih.satuan || 'Pcs' }}
              </strong>
            </div>

            <div class="information-row">
              <span>Kode Barang</span>
              <strong>{{ produkDipilih.barcode || '-' }}</strong>
            </div>

          </div>

        </div>

        <!-- PREVIEW BARCODE -->
        <div v-if="produkDipilih" class="barcode-card">

          <div class="section-heading">
            <div class="section-icon">▤</div>

            <div>
              <h3>Preview Barcode</h3>
              <p>Berikut tampilan barcode produk.</p>
            </div>
          </div>

          <div class="barcode-preview">

            <div class="label-cetak">

              <h4>{{ produkDipilih.nama }}</h4>

              <p>{{ produkDipilih.kategori }}</p>

              <svg ref="barcodePreview"></svg>

              <strong>
                {{ formatRupiah(produkDipilih.harga) }}
              </strong>

            </div>

          </div>

          <!-- JUMLAH LABEL -->
          <div class="form-group quantity-group">
            <label>Jumlah Label yang Dicetak</label>

            <input
              v-model.number="jumlahCetak"
              type="number"
              min="1"
              max="500"
            />
          </div>

          <!-- TOMBOL CETAK -->
          <button
            type="button"
            class="btn-print-barcode"
            @click="cetakBarcode"
          >
            🖨 Cetak Label Barcode
          </button>

        </div>

      </div>

      <!-- SIDEBAR -->
      <div class="barcode-sidebar">

        <div class="barcode-summary">

          <h3>Ringkasan Barcode</h3>

          <div class="summary-item">
            <span>Total Produk</span>
            <strong>{{ produk.length }}</strong>
          </div>

          <div class="summary-item">
            <span>Produk Memiliki Barcode</span>
            <strong>
              {{ produk.filter(item => item.barcode).length }}
            </strong>
          </div>

          <div class="summary-item">
            <span>Produk Tanpa Barcode</span>
            <strong>
              {{ produk.filter(item => !item.barcode).length }}
            </strong>
          </div>

        </div>

        <div class="barcode-hint">
          <span>💡</span>

          <div>
            <strong>Informasi</strong>

            <p>
              Barcode diambil langsung dari data produk
              yang sudah disimpan. Kamu tidak perlu
              memasukkan kode barang kembali.
            </p>
          </div>
        </div>

      </div>

    </div>

    <!-- AREA CETAK LABEL -->
    <div
      v-if="produkDipilih && produkDipilih.barcode"
      class="print-area"
    >
      <div
        v-for="nomor in Math.max(1, Math.min(500, Number(jumlahCetak) || 1))"
        :key="nomor"
        class="print-label"
      >
        <strong>{{ produkDipilih.nama }}</strong>

        <small>{{ produkDipilih.kategori }}</small>

        <svg
          :id="`print-barcode-${nomor}`"
          class="print-barcode-svg"
        ></svg>

        <b>{{ formatRupiah(produkDipilih.harga) }}</b>
      </div>
    </div>

  </div>
</template>



<style scoped>
.barcode-page {
  display: flex;
  flex-direction: column;
  gap: 22px;
  color: #493629;
  width: 100%;
}

.barcode-header h2 {
  margin: 0 0 7px;
  font-size: 22px;
  font-weight: 750;
}

.barcode-header p {
  margin: 0;
  color: #a18b79;
  font-size: 12px;
  line-height: 1.6;
}

.barcode-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 290px;
  gap: 22px;
  align-items: start;
}

.barcode-main,
.barcode-sidebar {
  display: flex;
  flex-direction: column;
  gap: 20px;
  min-width: 0;
}

.barcode-card,
.barcode-summary {
  background: #fffdf9;
  border: 1px solid #eee2d5;
  border-radius: 15px;
  padding: 23px;
  box-shadow: 0 4px 18px rgba(83,57,37,.045);
}

.section-heading {
  display: flex;
  align-items: center;
  gap: 13px;
  margin-bottom: 22px;
  padding-bottom: 17px;
  border-bottom: 1px solid #f0e7dd;
}

.section-icon {
  width: 43px;
  height: 43px;
  display: grid;
  place-items: center;
  border-radius: 11px;
  background: #efe2d4;
  color: #795438;
  font-size: 21px;
}

.section-heading h3 {
  margin: 0 0 5px;
  font-size: 15px;
  color: #543b2b;
}

.section-heading p {
  margin: 0;
  color: #a18b79;
  font-size: 11px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.form-group label {
  color: #654a36;
  font-size: 12px;
  font-weight: 700;
}

.form-group input,
.form-group select {
  width: 100%;
  box-sizing: border-box;
  padding: 12px 14px;
  border: 1px solid #e8dbce;
  border-radius: 9px;
  outline: none;
  background: #fffefa;
  color: #543b2b;
  font-family: inherit;
  font-size: 12px;
}

.form-group input:focus,
.form-group select:focus {
  border-color: #a47a55;
  box-shadow: 0 0 0 3px rgba(164,122,85,.1);
}

/* INFORMASI PRODUK */

.product-information {
  margin-top: 23px;
  padding: 18px;
  border: 1px solid #eee2d5;
  border-radius: 11px;
  background: #faf6f0;
}

.product-information h4 {
  margin: 0 0 14px;
  font-size: 13px;
  color: #654a36;
}

.information-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 15px;
  padding: 11px 0;
  border-bottom: 1px solid #eee5dc;
  font-size: 11px;
}

.information-row:last-child {
  border-bottom: none;
}

.information-row span {
  color: #a18e7d;
}

.information-row strong {
  max-width: 60%;
  color: #654a36;
  text-align: right;
  overflow-wrap: anywhere;
}

/* PREVIEW LABEL */

.barcode-preview {
  min-height: 190px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  border: 1px dashed #d8c4b1;
  border-radius: 12px;
  background: #faf6f0;
}

.label-cetak {
  width: 260px;
  padding: 15px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 7px;
  background: white;
  color: #493629;
  text-align: center;
}

.label-cetak h4 {
  margin: 0;
  font-size: 13px;
  font-weight: 800;
}

.label-cetak p {
  margin: 0;
  font-size: 10px;
  color: #795438;
}

.label-cetak svg {
  display: block;
  max-width: 100%;
}

.label-cetak > strong {
  font-size: 12px;
}

.quantity-group {
  margin-top: 18px;
  max-width: 250px;
}

/* TOMBOL CETAK */

.btn-print-barcode {
  width: 100%;
  margin-top: 18px;
  padding: 13px;
  border: none;
  border-radius: 9px;
  background: #795438;
  color: white;
  font-family: inherit;
  font-size: 12px;
  font-weight: 750;
  cursor: pointer;
  transition: .2s;
}

.btn-print-barcode:hover {
  background: #5d3d29;
  transform: translateY(-1px);
}

/* SIDEBAR */

.barcode-summary h3 {
  margin: 0 0 17px;
  font-size: 15px;
  color: #543b2b;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding: 13px 0;
  border-bottom: 1px solid #eee5dc;
  font-size: 11px;
}

.summary-item:last-child {
  border: none;
}

.summary-item span {
  color: #a18e7d;
}

.summary-item strong {
  color: #795438;
}

.barcode-hint {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 17px;
  border: 1px solid #eadbca;
  border-radius: 12px;
  background: #f7efe6;
}

.barcode-hint > span {
  font-size: 22px;
}

.barcode-hint strong {
  color: #654a36;
  font-size: 12px;
}

.barcode-hint p {
  margin: 6px 0 0;
  color: #947c67;
  font-size: 10px;
  line-height: 1.7;
}

/* PRODUK KOSONG */

.empty-barcode {
  padding: 65px 20px;
  text-align: center;
  background: #fffdf9;
  border: 1px dashed #ddcbbb;
  border-radius: 15px;
}

.empty-barcode span {
  font-size: 48px;
}

.empty-barcode h3 {
  color: #654a36;
}

.empty-barcode p {
  color: #a18e7d;
  font-size: 12px;
}

/* AREA CETAK */

.print-area {
  display: none;
}

@media (max-width: 850px) {
  .barcode-layout {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .barcode-card,
  .barcode-summary {
    padding: 17px;
  }

  .barcode-preview {
    padding: 10px;
  }

  .label-cetak {
    max-width: 100%;
    box-sizing: border-box;
  }
}

/* KHUSUS PRINT */

@media print {
  @page {
    size: auto;
    margin: 5mm;
  }

  body * {
    visibility: hidden !important;
  }

  .print-area,
  .print-area * {
    visibility: visible !important;
  }

  .print-area {
    display: flex !important;
    flex-wrap: wrap;
    gap: 5mm;
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
  }

  .print-label {
    width: 50mm;
    min-height: 30mm;
    box-sizing: border-box;
    padding: 3mm;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 2px;
    background: white;
    color: black;
    text-align: center;
    overflow: hidden;
    break-inside: avoid;
  }

  .print-label strong {
    font-size: 9pt;
  }

  .print-label small {
    font-size: 7pt;
  }

  .print-label b {
    font-size: 8pt;
  }

  .print-barcode-svg {
    max-width: 100%;
    height: auto;
  }
}
</style>
