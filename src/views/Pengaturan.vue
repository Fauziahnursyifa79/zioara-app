
<script setup>
import { ref, reactive, onMounted } from 'vue'

// ==========================================
// 1. DATA PENGATURAN
// ==========================================

const pengaturan = reactive({
  nama: 'Admin Ziora',
  email: 'admin@ziorababyshop.com',
  telepon: '08xxxxxxxxxx',

  namaToko: 'Ziora Baby Shop',
  alamat: 'Nganjuk, Jawa Timur',
  whatsapp: '08xxxxxxxxxx',

  tema: 'Terang',

  notifikasiStok: true,
  notifikasiTransaksi: true,
  notifikasiPenjualan: false,

  ukuranStruk: '80 mm'
})

// ==========================================
// 2. PASSWORD
// ==========================================

const passwordLama = ref('')
const passwordBaru = ref('')
const konfirmasiPassword = ref('')

// ==========================================
// 3. STATUS
// ==========================================

const pesan = ref('')
const tipePesan = ref('success')

// ==========================================
// 4. LOAD PENGATURAN
// ==========================================

onMounted(() => {
  const dataTersimpan = localStorage.getItem('pengaturanZiora')

  if (dataTersimpan) {
    Object.assign(pengaturan, JSON.parse(dataTersimpan))
  }

  terapkanTema()
})

// ==========================================
// 5. MENGATUR TEMA
// ==========================================

function terapkanTema() {
  const root = document.documentElement

  if (pengaturan.tema === 'Gelap') {
    root.dataset.theme = 'dark'
  } else if (pengaturan.tema === 'Sistem') {
    // Cek pengaturan tema bawaan OS/Browser pengguna
    const sistemGelap = window.matchMedia('(prefers-color-scheme: dark)').matches
    root.dataset.theme = sistemGelap ? 'dark' : 'light'
  } else {
    root.dataset.theme = 'light'
  }
}

// ==========================================
// 6. SIMPAN PENGATURAN
// ==========================================

function simpanPengaturan() {
  localStorage.setItem(
    'pengaturanZiora',
    JSON.stringify(pengaturan)
  )

  terapkanTema()

  tipePesan.value = 'success'
  pesan.value = 'Pengaturan berhasil disimpan!'

  setTimeout(() => {
    pesan.value = ''
  }, 3000)
}

// ==========================================
// 7. UBAH PASSWORD
// ==========================================

function ubahPassword() {
  if (!passwordLama.value || !passwordBaru.value || !konfirmasiPassword.value) {
    tipePesan.value = 'error'
    pesan.value = 'Semua kolom password harus diisi!'
    return
  }

  if (passwordBaru.value.length < 8) {
    tipePesan.value = 'error'
    pesan.value = 'Password baru minimal 8 karakter!'
    return
  }

  if (passwordBaru.value !== konfirmasiPassword.value) {
    tipePesan.value = 'error'
    pesan.value = 'Konfirmasi password tidak sama!'
    return
  }

  // Tampilan demo: belum terhubung ke autentikasi backend.
  tipePesan.value = 'success'
  pesan.value = 'Validasi berhasil. Hubungkan ke backend untuk mengubah password.'

  passwordLama.value = ''
  passwordBaru.value = ''
  konfirmasiPassword.value = ''

  setTimeout(() => {
    pesan.value = ''
  }, 4000)
}

// ==========================================
// 8. RESET PENGATURAN
// ==========================================

function resetPengaturan() {
  if (confirm('Apakah kamu yakin ingin mengembalikan pengaturan ke awal?')) {
    Object.assign(pengaturan, {
      nama: 'Admin Ziora',
      email: 'admin@ziorababyshop.com',
      telepon: '08xxxxxxxxxx',
      namaToko: 'Ziora Baby Shop',
      alamat: 'Nganjuk, Jawa Timur',
      whatsapp: '08xxxxxxxxxx',
      tema: 'Terang',
      notifikasiStok: true,
      notifikasiTransaksi: true,
      notifikasiPenjualan: false,
      ukuranStruk: '80 mm'
    })

    simpanPengaturan()
  }
}
</script>

<template>
  <div class="pengaturan-page">

    <!-- HEADER -->
    <div class="header-pengaturan">
      <div>
        <h2>Pengaturan</h2>
        <p>Atur akun, tampilan, dan informasi toko kamu.</p>
      </div>

      <button class="btn-simpan" @click="simpanPengaturan">
        <span>✓</span> Simpan Pengaturan
      </button>
    </div>

    <!-- PESAN -->
    <div
      v-if="pesan"
      class="pesan-notifikasi"
      :class="tipePesan"
    >
      {{ tipePesan === 'success' ? '✓' : '!' }} {{ pesan }}
    </div>

    <!-- PROFIL AKUN -->
    <section class="setting-card">
      <div class="card-heading">
        <div class="heading-icon">👤</div>
        <div>
          <h3>Profil Akun</h3>
          <p>Kelola informasi akun yang digunakan untuk login.</p>
        </div>
      </div>

      <div class="profile-info">
        <div class="avatar">
          {{ pengaturan.nama.charAt(0).toUpperCase() || 'A' }}
        </div>
        <div>
          <h4>{{ pengaturan.nama }}</h4>
          <p>{{ pengaturan.email }}</p>
          <span class="status-akun">● Akun Administrator</span>
        </div>
      </div>

      <div class="form-grid">
        <div class="form-group">
          <label>Nama Pengguna</label>
          <input
            v-model="pengaturan.nama"
            type="text"
            placeholder="Masukkan nama pengguna"
          />
        </div>

        <div class="form-group">
          <label>Email Login</label>
          <input
            v-model="pengaturan.email"
            type="email"
            placeholder="Masukkan email login"
          />
        </div>

        <div class="form-group">
          <label>Nomor Telepon</label>
          <input
            v-model="pengaturan.telepon"
            type="tel"
            placeholder="Masukkan nomor telepon"
          />
        </div>
      </div>
    </section>

    <!-- TEMA -->
    <section class="setting-card">
      <div class="card-heading">
        <div class="heading-icon">🎨</div>
        <div>
          <h3>Tampilan Aplikasi</h3>
          <p>Pilih tema yang nyaman untuk digunakan.</p>
        </div>
      </div>

      <div class="tema-container">

        <button
          class="tema-option"
          :class="{ aktif: pengaturan.tema === 'Terang' }"
          @click="pengaturan.tema = 'Terang'; terapkanTema()"
        >
          <div class="tema-preview tema-terang">
            <div class="preview-sidebar"></div>
            <div class="preview-content">
              <div></div>
              <div></div>
              <div></div>
            </div>
          </div>
          <div class="tema-label">
            <span>☀️ Tema Terang</span>
            <span v-if="pengaturan.tema === 'Terang'" class="check-tema">✓</span>
          </div>
          <p>Tampilan cerah dan bersih.</p>
        </button>

        <button
          class="tema-option"
          :class="{ aktif: pengaturan.tema === 'Gelap' }"
          @click="pengaturan.tema = 'Gelap'; terapkanTema()"
        >
          <div class="tema-preview tema-gelap">
            <div class="preview-sidebar"></div>
            <div class="preview-content">
              <div></div>
              <div></div>
              <div></div>
            </div>
          </div>
          <div class="tema-label">
            <span>🌙 Tema Gelap</span>
            <span v-if="pengaturan.tema === 'Gelap'" class="check-tema">✓</span>
          </div>
          <p>Tampilan gelap dan nyaman di mata.</p>
        </button>

        <button
          class="tema-option"
          :class="{ aktif: pengaturan.tema === 'Sistem' }"
          @click="pengaturan.tema = 'Sistem'; terapkanTema()"
        >
          <div class="tema-preview tema-sistem">
            <div class="preview-sidebar"></div>
            <div class="preview-content">
              <div></div>
              <div></div>
              <div></div>
            </div>
          </div>
          <div class="tema-label">
            <span>💻 Ikuti Sistem</span>
            <span v-if="pengaturan.tema === 'Sistem'" class="check-tema">✓</span>
          </div>
          <p>Menyesuaikan tema perangkat.</p>
        </button>

      </div>
    </section>

    <!-- INFORMASI TOKO -->
    <section class="setting-card">
      <div class="card-heading">
        <div class="heading-icon">🏪</div>
        <div>
          <h3>Informasi Toko</h3>
          <p>Atur identitas dan informasi Ziora Baby Shop.</p>
        </div>
      </div>

      <div class="form-grid">
        <div class="form-group">
          <label>Nama Toko</label>
          <input
            v-model="pengaturan.namaToko"
            type="text"
            placeholder="Nama toko"
          />
        </div>

        <div class="form-group">
          <label>Nomor WhatsApp Toko</label>
          <input
            v-model="pengaturan.whatsapp"
            type="tel"
            placeholder="Nomor WhatsApp"
          />
        </div>

        <div class="form-group full-width">
          <label>Alamat Toko</label>
          <textarea
            v-model="pengaturan.alamat"
            rows="3"
            placeholder="Masukkan alamat toko"
          ></textarea>
        </div>
      </div>
    </section>

    <!-- KEAMANAN -->
    <section class="setting-card">
      <div class="card-heading">
        <div class="heading-icon">🔒</div>
        <div>
          <h3>Keamanan Akun</h3>
          <p>Kelola password untuk menjaga keamanan akun.</p>
        </div>
      </div>

      <div class="form-grid">
        <div class="form-group">
          <label>Password Lama</label>
          <input
            v-model="passwordLama"
            type="password"
            placeholder="Masukkan password lama"
          />
        </div>

        <div class="form-group">
          <label>Password Baru</label>
          <input
            v-model="passwordBaru"
            type="password"
            placeholder="Minimal 8 karakter"
          />
        </div>

        <div class="form-group">
          <label>Konfirmasi Password Baru</label>
          <input
            v-model="konfirmasiPassword"
            type="password"
            placeholder="Ulangi password baru"
          />
        </div>
      </div>

      <button class="btn-password" @click="ubahPassword">
        🔐 Ubah Password
      </button>
    </section>

    <!-- NOTIFIKASI -->
    <section class="setting-card">
      <div class="card-heading">
        <div class="heading-icon">🔔</div>
        <div>
          <h3>Notifikasi</h3>
          <p>Atur pemberitahuan yang ingin ditampilkan.</p>
        </div>
      </div>

      <div class="notifikasi-list">

        <div class="notifikasi-item">
          <div>
            <h4>Peringatan Stok Menipis</h4>
            <p>Berikan pemberitahuan ketika stok produk menipis.</p>
          </div>
          <label class="switch">
            <input type="checkbox" v-model="pengaturan.notifikasiStok" />
            <span class="slider"></span>
          </label>
        </div>

        <div class="notifikasi-item">
          <div>
            <h4>Notifikasi Transaksi</h4>
            <p>Pemberitahuan ketika transaksi berhasil dilakukan.</p>
          </div>
          <label class="switch">
            <input type="checkbox" v-model="pengaturan.notifikasiTransaksi" />
            <span class="slider"></span>
          </label>
        </div>

        <div class="notifikasi-item">
          <div>
            <h4>Laporan Penjualan</h4>
            <p>Pemberitahuan terkait laporan penjualan.</p>
          </div>
          <label class="switch">
            <input type="checkbox" v-model="pengaturan.notifikasiPenjualan" />
            <span class="slider"></span>
          </label>
        </div>

      </div>
    </section>

    <!-- STRUK -->
    <section class="setting-card">
      <div class="card-heading">
        <div class="heading-icon">🧾</div>
        <div>
          <h3>Pengaturan Struk</h3>
          <p>Tentukan ukuran kertas untuk mencetak struk transaksi.</p>
        </div>
      </div>

      <div class="form-group">
        <label>Ukuran Kertas Struk</label>
        <select v-model="pengaturan.ukuranStruk">
          <option value="58 mm">58 mm</option>
          <option value="80 mm">80 mm</option>
        </select>
      </div>
    </section>

    <!-- FOOTER -->
    <div class="footer-pengaturan">
      <div>
        <h4>Pengaturan Ziora Baby Shop</h4>
        <p>Kelola aplikasi kasir dengan mudah.</p>
      </div>

      <button class="btn-reset" @click="resetPengaturan">
        ↻ Reset Pengaturan
      </button>
    </div>

  </div>
</template>

<style scoped>



/* Warna Default (Terang) */
:root {
  --warna-utama: #9e844d;
  --warna-gelap: #795f32;
  --warna-bg: #f7f7f5;
  --warna-card: #ffffff;
  --warna-teks: #333333;
  --warna-muted: #888888;
  --warna-border: #eeeeeb;
}

/* Warna saat Tema Gelap aktif */
html[data-theme="dark"] {
  --warna-bg: #181918;
  --warna-card: #242523;
  --warna-teks: #f3f3f0;
  --warna-muted: #b1b1aa;
  --warna-border: #3a3b38;
}

/* Pastikan body/layout utama menggunakan variabel tersebut */
body {
  background-color: var(--warna-bg);
  color: var(--warna-teks);
  transition: background-color 0.2s, color 0.2s;
}
/* ==========================================
   HALAMAN UTAMA
========================================== */

.pengaturan-page {
  --warna-utama: #9e844d;
  --warna-gelap: #795f32;
  --warna-bg: #f7f7f5;
  --warna-card: #ffffff;
  --warna-teks: #333333;
  --warna-muted: #888888;
  --warna-border: #eeeeeb;

  color: var(--warna-teks);
  width: 100%;
  padding: 5px 2px 25px;
}

/* TEMA GELAP */

:global(html[data-theme="dark"]) .pengaturan-page {
  --warna-bg: #20211f;
  --warna-card: #2c2d2a;
  --warna-teks: #f3f3f0;
  --warna-muted: #b1b1aa;
  --warna-border: #454640;
}

.header-pengaturan {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  margin-bottom: 25px;
}

.header-pengaturan h2 {
  font-size: 24px;
  font-weight: 650;
  margin: 0 0 7px;
}

.header-pengaturan p {
  color: var(--warna-muted);
  font-size: 13px;
  margin: 0;
}

/* ==========================================
   TOMBOL
========================================== */

.btn-simpan,
.btn-password {
  background: var(--warna-utama);
  color: white;
  border: none;
  padding: 12px 19px;
  border-radius: 9px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: .2s;
}

.btn-simpan:hover,
.btn-password:hover {
  background: var(--warna-gelap);
  transform: translateY(-1px);
}

/* ==========================================
   CARD
========================================== */

.setting-card {
  background: var(--warna-card);
  border: 1px solid var(--warna-border);
  border-radius: 13px;
  padding: 23px;
  margin-bottom: 19px;
}

.card-heading {
  display: flex;
  align-items: center;
  gap: 13px;
  margin-bottom: 23px;
}

.heading-icon {
  width: 43px;
  height: 43px;
  background: #f5f0e5;
  border-radius: 11px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.card-heading h3 {
  font-size: 16px;
  font-weight: 650;
  margin: 0 0 5px;
}

.card-heading p {
  font-size: 12px;
  color: var(--warna-muted);
  margin: 0;
}

/* ==========================================
   PROFIL
========================================== */

.profile-info {
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 16px;
  background: var(--warna-bg);
  border-radius: 10px;
  margin-bottom: 23px;
}

.avatar {
  width: 53px;
  height: 53px;
  border-radius: 50%;
  background: var(--warna-utama);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 23px;
  font-weight: 600;
}

.profile-info h4 {
  margin: 0 0 5px;
  font-size: 14px;
}

.profile-info p {
  margin: 0 0 5px;
  font-size: 12px;
  color: var(--warna-muted);
}

.status-akun {
  font-size: 11px;
  color: #4b9c69;
}

/* ==========================================
   FORM
========================================== */

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 19px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 16px;
}

.form-group label {
  font-size: 12px;
  font-weight: 600;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  box-sizing: border-box;
  border: 1px solid var(--warna-border);
  background: var(--warna-bg);
  color: var(--warna-teks);
  border-radius: 8px;
  padding: 12px 13px;
  font-family: inherit;
  font-size: 13px;
  outline: none;
  transition: .2s;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  border-color: var(--warna-utama);
  box-shadow: 0 0 0 3px #9e844d18;
}

.form-group textarea {
  resize: vertical;
}

.full-width {
  grid-column: 1 / -1;
}

/* ==========================================
   TEMA
========================================== */

.tema-container {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.tema-option {
  background: var(--warna-bg);
  border: 2px solid var(--warna-border);
  border-radius: 11px;
  padding: 10px;
  text-align: left;
  cursor: pointer;
  transition: .2s;
  color: var(--warna-teks);
}

.tema-option:hover,
.tema-option.aktif {
  border-color: var(--warna-utama);
}

.tema-preview {
  height: 100px;
  display: flex;
  gap: 7px;
  padding: 9px;
  border-radius: 7px;
  margin-bottom: 12px;
}

.tema-terang {
  background: #eeeeec;
}

.tema-gelap {
  background: #292b2c;
}

.tema-sistem {
  background: linear-gradient(110deg, #eeeeec 50%, #292b2c 50%);
}

.preview-sidebar {
  width: 24%;
  border-radius: 4px;
  background: #9e844d;
}

.preview-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.preview-content div {
  flex: 1;
  border-radius: 4px;
  background: #ffffff;
}

.tema-gelap .preview-content div {
  background: #484a4b;
}

.tema-sistem .preview-content div {
  background: linear-gradient(90deg, #fff 50%, #484a4b 50%);
}

.tema-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  font-weight: 600;
}

.check-tema {
  color: var(--warna-utama);
  font-size: 17px;
}

.tema-option p {
  color: var(--warna-muted);
  font-size: 11px;
  margin: 7px 0 2px;
}

/* ==========================================
   PASSWORD
========================================== */

.btn-password {
  margin-top: 3px;
}

/* ==========================================
   NOTIFIKASI
========================================== */

.notifikasi-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 17px 0;
  border-bottom: 1px solid var(--warna-border);
}

.notifikasi-item:first-child {
  padding-top: 0;
}

.notifikasi-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.notifikasi-item h4 {
  font-size: 13px;
  font-weight: 600;
  margin: 0 0 5px;
}

.notifikasi-item p {
  font-size: 11px;
  color: var(--warna-muted);
  margin: 0;
}

/* SWITCH */

.switch {
  position: relative;
  display: inline-block;
  width: 43px;
  height: 23px;
  flex-shrink: 0;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  inset: 0;
  background: #cccccc;
  border-radius: 30px;
  transition: .3s;
}

.slider::before {
  content: "";
  position: absolute;
  height: 17px;
  width: 17px;
  left: 3px;
  bottom: 3px;
  background: white;
  border-radius: 50%;
  transition: .3s;
}

.switch input:checked + .slider {
  background: var(--warna-utama);
}

.switch input:checked + .slider::before {
  transform: translateX(20px);
}

/* ==========================================
   NOTIFIKASI PESAN
========================================== */

.pesan-notifikasi {
  padding: 13px 16px;
  border-radius: 9px;
  font-size: 13px;
  margin-bottom: 18px;
}

.pesan-notifikasi.success {
  background: #e8f6ec;
  color: #287b43;
}

.pesan-notifikasi.error {
  background: #fdeaea;
  color: #c13c3c;
}

/* ==========================================
   FOOTER
========================================== */

.footer-pengaturan {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 15px 5px;
}

.footer-pengaturan h4 {
  font-size: 13px;
  margin: 0 0 5px;
}

.footer-pengaturan p {
  color: var(--warna-muted);
  font-size: 11px;
  margin: 0;
}

.btn-reset {
  padding: 10px 15px;
  background: transparent;
  border: 1px solid var(--warna-border);
  color: var(--warna-muted);
  border-radius: 8px;
  cursor: pointer;
  font-size: 12px;
}

.btn-reset:hover {
  border-color: #d66b6b;
  color: #d66b6b;
}

/* ==========================================
   RESPONSIVE
========================================== */

@media (max-width: 700px) {
  .header-pengaturan {
    align-items: flex-start;
    flex-direction: column;
  }

  .form-grid {
    grid-template-columns: 1fr;
  }

  .full-width {
    grid-column: auto;
  }

  .tema-container {
    grid-template-columns: 1fr;
  }

  .setting-card {
    padding: 16px;
  }

  .footer-pengaturan {
    align-items: flex-start;
    flex-direction: column;
  }
}

@media (max-width: 400px) {
  .btn-simpan {
    width: 100%;
  }

  .notifikasi-item {
    align-items: flex-start;
  }
}
</style>
