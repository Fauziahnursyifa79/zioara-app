
<script setup>
import { ref } from 'vue'

const emit = defineEmits(['kembali', 'simpan'])

const kategoriProduk = [
  'Baju Bayi',
  'Celana Pendek',
  'Stroller',
  'Skincare Baby',
  'Sepatu dan Sandal',
  'Aksesoris',
  'Perlengkapan Bayi',
  'Mainan',
  'Lainnya'
]

// ==========================================
// FORM PRODUK
// ==========================================

function formAwal() {
  return {
    nama: '',
    barcode: '',
    kategori: 'Baju Bayi',
    merek: '',
    deskripsi: '',
    hargaBeli: 0,
    harga: 0,
    stok: 0,
    stokMinimum: 5,
    satuan: 'Pcs',
    warna: '#e8efff',
    gambar: '📦',
    supplier: '',
    ukuran: '',
    status: 'Aktif'
  }
}

const formProduk = ref(formAwal())
const previewGambar = ref(null)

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
// KODE BARANG OTOMATIS
// ==========================================

function buatKodeOtomatis() {
  const angka = Math.floor(100000 + Math.random() * 900000)

  // Contoh hasil: ZB123456
  formProduk.value.barcode = `ZB${angka}`
}

// ==========================================
// PREVIEW GAMBAR
// ==========================================

function pilihGambar(event) {
  const file = event.target.files[0]

  if (!file) return

  if (!file.type.startsWith('image/')) {
    alert('File harus berupa gambar!')
    event.target.value = ''
    return
  }

  // Batasi ukuran gambar maksimal 2 MB
  if (file.size > 2 * 1024 * 1024) {
    alert('Ukuran gambar maksimal 2 MB!')
    event.target.value = ''
    return
  }

  const reader = new FileReader()

  reader.onload = () => {
    previewGambar.value = reader.result
    formProduk.value.gambar = reader.result
  }

  reader.onerror = () => {
    alert('Gagal membaca gambar!')
  }

  reader.readAsDataURL(file)
}

function hapusGambar() {
  previewGambar.value = null
  formProduk.value.gambar = ''

  const input = document.getElementById('inputGambar')

  if (input) {
    input.value = ''
  }
}

// ==========================================
// RESET FORM
// ==========================================

function resetFormProduk() {
  hapusGambar()
  formProduk.value = formAwal()
}

// ==========================================
// SIMPAN PRODUK
// ==========================================

function simpanProduk() {
  const data = formProduk.value

  if (
    !data.nama.trim() ||
    !data.barcode.trim() ||
    !data.kategori ||
    Number(data.hargaBeli) <= 0 ||
    Number(data.harga) <= 0 ||
    Number(data.stok) < 0 ||
    Number(data.stokMinimum) < 0
  ) {
    alert('Mohon lengkapi data produk dengan benar!')
    return
  }

  if (Number(data.harga) < Number(data.hargaBeli)) {
    alert('Harga jual tidak boleh lebih kecil dari harga beli!')
    return
  }

  const produkBaru = {
    ...data,
    id: Date.now(),
    nama: data.nama.trim(),
    barcode: data.barcode.trim(),
    hargaBeli: Number(data.hargaBeli),
    harga: Number(data.harga),
    stok: Number(data.stok),
    stokMinimum: Number(data.stokMinimum)
  }

  emit('simpan', produkBaru)

  alert('Produk berhasil ditambahkan!')

  // Reset form setelah produk berhasil dikirim
  previewGambar.value = null
formProduk.value = formAwal()

const input = document.getElementById('inputGambar')

if (input) {
  input.value = ''
}
}
</script>

<template>
  <div class="add-product-page">

    <!-- HEADER -->
    <div class="add-product-header">
      <div>
        <h2>Tambah Produk Baru</h2>
        <p>
          Masukkan informasi lengkap produk untuk menambahkannya
          ke katalog toko.
        </p>
      </div>

      <button
        type="button"
        class="btn-back-product"
        @click="emit('kembali')"
      >
        ← Kembali
      </button>
    </div>

    <!-- GRID UTAMA -->
    <div class="add-product-layout">

      <!-- INFORMASI PRODUK -->
      <div class="add-product-card">

        <div class="add-section-heading">
          <div class="add-section-icon">▣</div>

          <div>
            <h3>Informasi Produk</h3>
            <p>Informasi dasar produk yang akan dijual.</p>
          </div>
        </div>

        <div class="add-form-grid">

          <div class="add-form-group full">
            <label>Nama Produk <span>*</span></label>

            <input
              v-model="formProduk.nama"
              type="text"
              placeholder="Contoh: Baju Bayi Premium"
            />
          </div>

          <div class="add-form-group">
            <label>Kategori Produk <span>*</span></label>

            <select v-model="formProduk.kategori">
              <option
                v-for="kat in kategoriProduk"
                :key="kat"
                :value="kat"
              >
                {{ kat }}
              </option>
            </select>
          </div>

          <div class="add-form-group">
            <label>Merek Produk</label>

            <input
              v-model="formProduk.merek"
              type="text"
              placeholder="Masukkan merek"
            />
          </div>

          <div class="add-form-group full">
            <label>Deskripsi Produk</label>

            <textarea
              v-model="formProduk.deskripsi"
              rows="3"
              placeholder="Tuliskan deskripsi produk..."
            ></textarea>
          </div>

          <div class="add-form-group">
            <label>Ukuran / Varian</label>

            <input
              v-model="formProduk.ukuran"
              type="text"
              placeholder="Contoh: 0-3 Bulan"
            />
          </div>

          <div class="add-form-group">
            <label>Satuan Produk</label>

            <select v-model="formProduk.satuan">
              <option value="Pcs">Pcs</option>
              <option value="Pack">Pack</option>
              <option value="Box">Box</option>
              <option value="Set">Set</option>
              <option value="Dus">Dus</option>
              <option value="Pasang">Pasang</option>
            </select>
          </div>

          <div class="add-form-group full">
            <label>Supplier</label>

            <input
              v-model="formProduk.supplier"
              type="text"
              placeholder="Nama supplier"
            />
          </div>

          <!-- FOTO -->
          <div class="add-form-group full">
            <label>Foto Produk</label>

            <div class="form-upload-image">

              <input
                id="inputGambar"
                type="file"
                accept="image/*"
                @change="pilihGambar"
              />

              <div
                v-if="previewGambar"
                class="image-preview"
              >
                <img :src="previewGambar" alt="Preview produk" />

                <button
                  type="button"
                  @click="hapusGambar"
                >
                  ×
                </button>
              </div>

              <small>Format JPG, PNG, atau WEBP.</small>
            </div>
          </div>

        </div>
      </div>

      <!-- INFORMASI HARGA -->
      <div class="add-product-card">

        <div class="add-section-heading">
          <div class="add-section-icon price-icon">Rp</div>

          <div>
            <h3>Informasi Harga</h3>
            <p>Atur modal dan harga jual produk.</p>
          </div>
        </div>

        <div class="add-form-grid">

          <div class="add-form-group full">
            <label>Harga Beli / Modal <span>*</span></label>

            <div class="add-input-money">
              <span>Rp</span>

              <input
                v-model.number="formProduk.hargaBeli"
                type="number"
                min="0"
                placeholder="0"
              />
            </div>
          </div>

          <div class="add-form-group full">
            <label>Harga Jual <span>*</span></label>

            <div class="add-input-money">
              <span>Rp</span>

              <input
                v-model.number="formProduk.harga"
                type="number"
                min="0"
                placeholder="0"
              />
            </div>
          </div>

          <div class="add-form-group full">
            <div class="profit-preview">
              <div>
                <small>Estimasi Keuntungan / Produk</small>

                <strong>
                  {{
                    formatRupiah(
                      formProduk.harga - formProduk.hargaBeli
                    )
                  }}
                </strong>
              </div>

              <span>↗</span>
            </div>
          </div>

        </div>
      </div>

      <!-- MANAJEMEN STOK -->
      <div class="add-product-card stock-card">

        <div class="add-section-heading">
          <div class="add-section-icon stock-icon">▤</div>

          <div>
            <h3>Manajemen Stok</h3>
            <p>Atur persediaan dan identitas produk.</p>
          </div>
        </div>

        <div class="add-form-grid stock-grid">

          <!-- KODE BARANG -->
          <div class="add-form-group">
            <label>Kode Barang / Barcode <span>*</span></label>

            <input
              v-model.trim="formProduk.barcode"
              type="text"
              placeholder="Contoh: ZB123456"
            />

            <button
              type="button"
              class="btn-generate-code"
              @click="buatKodeOtomatis"
            >
              ✨ Buat Kode Otomatis
            </button>

            <small>
              Isi manual atau buat kode secara otomatis.
            </small>
          </div>

          <!-- STOK -->
          <div class="add-form-group">
            <label>Jumlah Stok Awal <span>*</span></label>

            <input
              v-model.number="formProduk.stok"
              type="number"
              min="0"
              placeholder="Jumlah stok"
            />

            <small>Jumlah barang tersedia.</small>
          </div>

          <div class="add-form-group">
            <label>Minimum Stok</label>

            <input
              v-model.number="formProduk.stokMinimum"
              type="number"
              min="0"
              placeholder="Contoh: 5"
            />
          </div>

          <div class="add-form-group">
            <label>Status Produk</label>

            <select v-model="formProduk.status">
              <option value="Aktif">Aktif</option>
              <option value="Nonaktif">Nonaktif</option>
            </select>
          </div>

          <div class="add-form-group">
            <label>Warna Identitas Produk</label>

            <input
              v-model="formProduk.warna"
              type="color"
              class="color-picker"
            />
          </div>

        </div>
      </div>

    </div>

    <!-- TOMBOL AKSI -->
    <div class="add-product-actions">

      <button
        type="button"
        class="btn-cancel-product"
        @click="resetFormProduk"
      >
        Reset Form
      </button>

      <button
        type="button"
        class="btn-save-product"
        @click="simpanProduk"
      >
        + Simpan Produk
      </button>

    </div>

  </div>
</template>

<style scoped>
.add-product-page {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 22px;
  color: #9e844d;
  box-sizing: border-box;
}

.add-product-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
}

.add-product-header h2 {
  font-size: 22px;
  font-weight: 700;
  margin: 0 0 7px;
}

.add-product-header p {
  color: #6b621c;
  font-size: 12px;
  margin: 0;
  line-height: 1.6;
}

.add-product-layout {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  align-items: stretch;
  width: 100%;
}

.add-product-card {
  background: #ffffff;
  border: 1px solid #e9edf5;
  border-radius: 15px;
  padding: 23px;
  min-width: 0;
  box-shadow: 0 3px 12px rgba(40,55,100,.025);
}

.stock-card {
  grid-column: 1 / -1;
}

.add-section-heading {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 23px;
}

.add-section-icon {
  width: 43px;
  height: 43px;
  flex-shrink: 0;
  border-radius: 11px;
  display: grid;
  place-items: center;
  background: #f0ecff;
  color: #9e844d;
  font-size: 19px;
  font-weight: 800;
}

.price-icon {
  background: #eaf3ff;
  color: #9e844d;
  font-size: 13px;
}

.stock-icon {
  background: #e8f8ef;
  color: #20a66b;
}

.add-section-heading h3 {
  font-size: 14px;
  font-weight: 750;
  margin: 0 0 5px;
}

.add-section-heading p {
  font-size: 11px;
  color: #71682f;
  margin: 0;
}

.add-form-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px 15px;
}

.stock-grid {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

.add-form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-width: 0;
}

.add-form-group.full {
  grid-column: 1 / -1;
}

.add-form-group label {
  font-size: 11px;
  font-weight: 700;
  color: #9e844d;
}

.add-form-group label span {
  color: #ef5350;
}

.add-form-group input,
.add-form-group select,
.add-form-group textarea {
  width: 100%;
  min-width: 0;
  box-sizing: border-box;
  border: 1px solid #e3e8f1;
  background: #fafbfe;
  border-radius: 9px;
  padding: 12px 13px;
  outline: none;
  font-family: inherit;
  font-size: 11px;
  color: #9e844d;
  transition: .2s;
}

.add-form-group input:focus,
.add-form-group select:focus,
.add-form-group textarea:focus {
  border-color: #9e844d;
  background: white;
  box-shadow: 0 0 0 3px rgba(104,66,255,.07);
}

.add-form-group textarea {
  resize: vertical;
  line-height: 1.7;
}

.add-form-group small {
  font-size: 10px;
  color: #a0a9c1;
}

/* TOMBOL KODE OTOMATIS */
.btn-generate-code {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d8c9a7;
  border-radius: 8px;
  background: #f8f3e9;
  color: #795f32;
  font-family: inherit;
  font-size: 11px;
  font-weight: 700;
  cursor: pointer;
  transition: .2s;
}

.btn-generate-code:hover {
  background: #eee3ce;
}

/* HARGA */
.add-input-money {
  display: flex;
  align-items: center;
  background: #fafbfe;
  border: 1px solid #e3e8f1;
  border-radius: 9px;
  padding-left: 12px;
  color: #9e844d;
  font-size: 12px;
  font-weight: 800;
}

.add-input-money input {
  border: none;
  background: transparent;
  box-shadow: none !important;
}

.profit-preview {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 17px;
  border-radius: 10px;
  background: #effaf4;
  border: 1px solid #d8f2e3;
  margin-top: 2px;
}

.profit-preview small {
  display: block;
  margin-bottom: 7px;
  color: #639b7b;
  font-size: 10px;
}

.profit-preview strong {
  color: #15945b;
  font-size: 18px;
}

.profit-preview > span {
  font-size: 23px;
  color: #20a66b;
}

/* FOTO PRODUK */
.form-upload-image {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.image-preview {
  width: 130px;
  height: 130px;
  position: relative;
  border: 1px solid #e9edf5;
  border-radius: 12px;
  overflow: hidden;
  background: #fafbfe;
}

.image-preview img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.image-preview button {
  position: absolute;
  top: 6px;
  right: 6px;
  width: 25px;
  height: 25px;
  border: none;
  border-radius: 50%;
  background: #ef5350;
  color: white;
  cursor: pointer;
  font-size: 17px;
}

/* WARNA */
.color-picker {
  height: 42px;
  padding: 5px !important;
  cursor: pointer;
}

/* TOMBOL AKSI */
.add-product-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding-bottom: 15px;
}

.btn-back-product,
.btn-cancel-product,
.btn-save-product {
  padding: 11px 17px;
  border-radius: 9px;
  font-family: inherit;
  font-size: 11px;
  font-weight: 700;
  cursor: pointer;
  transition: .2s;
}

.btn-back-product,
.btn-cancel-product {
  border: 1px solid #e0e5ed;
  background: white;
  color: #898828;
}

.btn-save-product {
  border: none;
  background: #9e844d;
  color: white;
  box-shadow: 0 4px 10px rgba(104,66,255,.18);
}

.btn-save-product:hover {
  background: #795f32;
  transform: translateY(-1px);
}

.btn-back-product:hover,
.btn-cancel-product:hover {
  background: #f5f6fb;
}

/* RESPONSIVE */
@media (max-width: 1000px) {
  .stock-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 700px) {
  .add-product-layout {
    grid-template-columns: 1fr;
  }

  .stock-card {
    grid-column: auto;
  }

  .add-product-header {
    align-items: flex-start;
  }

  .add-product-header h2 {
    font-size: 18px;
  }
}

@media (max-width: 480px) {
  .add-product-card {
    padding: 16px;
  }

  .add-form-grid,
  .stock-grid {
    grid-template-columns: 1fr;
  }

  .add-form-group.full {
    grid-column: auto;
  }

  .add-product-actions {
    flex-direction: column-reverse;
  }

  .add-product-actions button {
    width: 100%;
  }
}
</style>
