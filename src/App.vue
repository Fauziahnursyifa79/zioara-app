
<script setup>
import { ref, computed, watch } from 'vue'

// IMPORT HALAMAN
import Dashboard from './views/Dashboard.vue'
import Kasir from './views/Kasir.vue'
import Tambahproduk from './views/Tambahproduk.vue'
import Barcode from './views/Barcode.vue'
import Laporan from './views/Laporan.vue'
import Pengaturan from './views/Pengaturan.vue'
import Login from './views/Login.vue'

// STATUS LOGIN
const sudahLogin = ref(
  localStorage.getItem('zioraLogin') === 'true'
)

// KETIKA LOGIN BERHASIL
function loginBerhasil(data) {
  localStorage.setItem('zioraLogin', 'true')
  localStorage.setItem('zioraEmail', data.email)

  sudahLogin.value = true
}

// KETIKA LOGIN GOOGLE
function loginGoogle() {
  alert('Google Authentication belum dihubungkan.')
}

// LOGOUT
function logout() {
  localStorage.removeItem('zioraLogin')
  localStorage.removeItem('zioraEmail')

  sudahLogin.value = false
}

// MENU AKTIF
const menuAktif = ref('Dashboard')

// ==========================================
// 1. DATA TRANSAKSI
// ==========================================

function ambilTransaksiTersimpan() {
    try {
        return JSON.parse(localStorage.getItem('dataTransaksi')) || []
    } catch (error) {
        return []
    }
}

const transaksi = ref(ambilTransaksiTersimpan())

// Menerima transaksi dari Kasir.vue
function simpanTransaksi(data) {
    // Masukkan transaksi ke dalam array
    transaksi.value.push(data)

    // Simpan langsung ke Local Storage
    try {
        localStorage.setItem(
            'dataTransaksi',
            JSON.stringify(transaksi.value)
        )

        console.log('Transaksi berhasil disimpan!')
        console.log(
            'Isi Local Storage:',
            localStorage.getItem('dataTransaksi')
        )
    } catch (error) {
        console.error('Gagal menyimpan transaksi:', error)
        alert('Transaksi gagal disimpan ke penyimpanan browser!')
    }
}

// Simpan transaksi otomatis ke Local Storage
watch(
    transaksi,
    (dataBaru) => {
        localStorage.setItem('dataTransaksi', JSON.stringify(dataBaru))
    },
    { deep: true }
)

// ==========================================
// 2. DATA PRODUK
// ==========================================

function ambilProdukTersimpan() {
    try {
        return JSON.parse(localStorage.getItem('dataProduk')) || []
    } catch (error) {
        return []
    }
}

const produk = ref(ambilProdukTersimpan())

// Simpan perubahan produk otomatis
watch(
    produk,
    (dataBaru) => {
        localStorage.setItem('dataProduk', JSON.stringify(dataBaru))
    },
    { deep: true }
)

// ==========================================
// 3. FUNGSI MENAMBAHKAN PRODUK
// ==========================================

function tambahProduk(data) {
    // Cek agar kode barang tidak sama
    const kodeSudahAda = produk.value.some(
        item => item.barcode === data.barcode
    )

    if (kodeSudahAda) {
        alert('Kode barang sudah digunakan! Silakan gunakan kode lain.')
        return
    }

    produk.value.push(data)

    console.log('Daftar produk:', produk.value)

    alert('Produk berhasil disimpan dan ditambahkan ke daftar produk!')
}

// ==========================================
// 4. DAFTAR HALAMAN
// ==========================================

const halamanAktif = computed(() => {
    const halaman = {
        Dashboard: Dashboard,
        Kasir: Kasir,
        Produk: Tambahproduk,
        Barcode: Barcode,
        Laporan: Laporan,
        Pengaturan: Pengaturan
    }

    return halaman[menuAktif.value]
})

// ==========================================
// 5. DAFTAR MENU SIDEBAR
// ==========================================

const menus = [
    { nama: 'Dashboard', icon: '▦' },
    { nama: 'Kasir', icon: '🛒' },
    { nama: 'Produk', icon: '📦' },
    { nama: 'Barcode', icon: '🔍' },
    { nama: 'Laporan', icon: '📊' },
     { nama: 'Pengaturan', icon: '⚙️' }
]
</script>

<template>
     <Login
        v-if="!sudahLogin"
        @login-berhasil="loginBerhasil"
        @login-google="loginGoogle"
    />
    <div v-else class="app-layout">
        <!--SIDEBAR-->
        <aside class="sidebar">
            <div class="brand">
                <div class="brand-icon">
                    <img src="/images/logo.png" alt="Logo Ziora Baby Shop">
                </div>
                <div>
                    <h2> Ziora Baby Shop</h2>
                    <small>Perlengkapan Baby Terbaik</small>
                </div>
            </div>
            <div class="menu-label">NAVIGASI UTAMA</div>
            <nav class="nav-menu">
                <button 
                v-for="menu in menus"
                :key="menu.nama"
                class="menu-item"
                :class="{ active: menuAktif === menu.nama}"
                @click="menuAktif = menu.nama"
                >
                <span class="menu-icon">{{ menu.icon }}</span>
                <span class="menu-text">{{ menu.nama }}</span>
                <span v-if="menu.nama === 'Dashboard'" class="menu-dot"></span>
                </button>
            </nav>
            <div class="sidebar-footer">
                <div class="user-profile">
                    <div class="avatar">A</div>
                    <div class="user-info">
                        <strong>Admin Toko</strong>
                        <small>Kasir Utama </small>
                    </div>
                </div>
                  <button class="btn-logout" @click="logout">
                    ↪ Keluar
                  </button>
            </div>
        </aside>

        <!--MAIN CONTAINER-->
        <main class="main-container">
            <!--TOPBAR-->
            <header class="topbar">
                <div>
                    <h1>{{menuAktif}}</h1>

                    <p v-if="menuAktif === 'Dashboard'">
                        Ringkasan informasi dan aktivitas toko BabyShop.
                    </p>
                </div>

                <div class="topbar-right">
                    <div class="date-box">
                        <span>📅</span>
                        {{ new Date().toLocaleDateString('id-ID', {
                            weekday: 'long',
                            day: 'numeric',
                            month: 'long',
                            year: 'numeric'
                        }) }}
                    </div>
                    <div class="avatar top-avatar">A</div>
                </div>
            </header>
            <!--HEADER HALAMAN DASHBOARD-->
            <section v-if="menuAktif === 'Dashboard'" class="stats-grid">
                <!--Laporan Penjualan-->
                <div class="stat-card blue-border">
                    <div class="stat-top">
                        <span class="stat-title"> Total <br> Penjualan </span>
                        <div class="stat-icon blue"> ↗ </div>
                    </div>
                    <h2 class="stat-value">Rp 1.254.000</h2>
                    <div class="stat-bottom">
                        <span class="badge-green">↑ 15,4%</span>
                        <small> dari periode sebelumnya</small>
                    </div>
                </div>
                 <div class="stat-card blue-border">
                    <div class="stat-top">
                        <span class="stat-title"> Total <br> Penjualan </span>
                        <div class="stat-icon blue"> ↗ </div>
                    </div>
                    <h2 class="stat-value">Rp 1.254.000</h2>
                    <div class="stat-bottom">
                        <span class="badge-green">↑ 15,4%</span>
                        <small> dari periode sebelumnya</small>
                    </div>
                </div>
                 <div class="stat-card blue-border">
                    <div class="stat-top">
                        <span class="stat-title"> Total <br> Penjualan </span>
                        <div class="stat-icon blue"> ↗ </div>
                    </div>
                    <h2 class="stat-value">Rp 1.254.000</h2>
                    <div class="stat-bottom">
                        <span class="badge-green">↑ 15,4%</span>
                        <small> dari periode sebelumnya</small>
                    </div>
                </div>
                 <div class="stat-card blue-border">
                    <div class="stat-top">
                        <span class="stat-title"> Total <br> Penjualan </span>
                        <div class="stat-icon blue"> ↗ </div>
                    </div>
                    <h2 class="stat-value">Rp 1.254.000</h2>
                    <div class="stat-bottom">
                        <span class="badge-green">↑ 15,4%</span>
                        <small> dari periode sebelumnya</small>
                    </div>
                </div>
            </section>
            <!-- MENAMPILKAN HALAMAN LAIN -->
          <component
                v-else
                :is="halamanAktif"
                :produk="produk"
                :transaksi="transaksi"
                @simpan="tambahProduk"
                @transaksi-selesai="simpanTransaksi"
            />
        </main>
    </div>
</template>

<!--STYLE-->
<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;500;600;700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap');
:global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:global(html), :global(body), :global(#app) {
    width: 100% !important;
    height: 100% !important;
    margin: 0 !important;
    padding: 0 !important;
    font-family: 'Poppins', sans-serif;
    background: #f4f7fe;
    color: rgb(179, 142, 49);
}
.app-layout {
    display: flex;
    width: 100vw;
    min-height: 100vh;
    background-color: #eee3ba;
}

/* RESPONSIVE DESIGN */
@media (max-width: 992px) {
    .pos-layout { grid-template-columns: 1fr; }
    .sidebar { width: 72px; min-width: 72px; padding: 20px 10px; }
    ..brand h2, .brand small, .menu-text, .menu-dot, .user-info, .menu-label { display: none; }
    .brand { justify-content: center; padding-left: 0; }
    .menu-item { justify-content: center; padding: 12px; }
}
.topbar h1 { font-size: 24px; font-weight: 505; color: #6e5500; }
.topbar p { font-size: 12px; color: #b59a00; margin-top: 4px; }
.topbar-right { display: flex; align-items: center; gap: 16px; }

.date-box {
    background: #ffffff;
    border: 1px solid #b59a00;
    padding: 8px 14px;
    border-radius: 10px;
    font-size: 11px;
    color: #b59a00;
    font-weight: 500;
}
.top-avatar {
    background: #6e5500;
    color: white;
}
.pos-layout {
    display: grid;
    grid-template-columns: 1fr 380px;
    gap: 20px;
    align-items: start;
}
.topbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    margin-bottom: 24px;
}
.main-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 28px 36px;
    min-width: 0;
    overflow-y: auto;
}

/* SIDEBAR STYLING */
.sidebar {
    width: 260px;
    min-width: 260px;
    background: #ffffff;
    border-right: 1px solid #e0e5ed;
    display: flex;
    flex-direction: column;
    padding: 24px 20px;
    min-height: 100vh;
    flex-shrink: 0;
}
.brand {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
    padding-left: 6px;
}
.brand-icon {
    height: 60px;
    width: 60px;
    min-width: 60px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #ffffff;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 1 4px 15px rgba(67, 24, 255, 0.15);
}
.brand-icon img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    padding: 0px;
}
.menu-label {
    font-size: 10px;
    font-weight: 700;
    color: #7d6000;
    letter-spacing: 1.2px;
    margin-bottom: 12px;
    padding-left: 10px;
}
.nav-menu {
    display: flex;
    flex-direction: column;
    gap: 6px;
}
.brand h2 { font-size: 14px; font-weight: 600; color: #7d6000; }
.brand small { font-size: 9px; color: #b59a00; font-weight: 600;}
.menu-item {
    font-family:'Comfortaa', sans-serif ;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 14px;
    width: 100%;
    padding: 12px 16px;
    border: none;
    background: transparent;
    color: #7d6000;
    font-size: 13px;
    border-radius: 12px;
    text-align: left;
    transition: all 0.2s ease;
}
.sidebar-footer {
    margin-top: auto;
    border-top: 1px solid #e0e5ed;
    padding-top: 16px;
}
.user-profile {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 8px;
}
.avatar {
    width: 40px;
    height: 40px;
    background:#c9b165;
    color: #fff5d5;
    border-radius: 50%;
    display: grid;
    place-items: center;
    font-weight: 800;
    font-size: 14px;
}

.user-info { display: flex; flex-direction: column; }
.user-info strong { font-size: 12px; color: #6e5500; }
.user-info small { font-size: 10px; color: #7d6000;}

/*LAYOUT GRID DASHBOARD */
.stats-grid {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 16px;
    margin-bottom: 24px;
}

/* KARTU UTAMA */
.stat-card {
    background: #ffffff;
    border: 1px solid #6e5500;
    border-radius: 16px;
    padding: 20px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    position: relative;
    overflow: hidden;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.01);
}
.stat-card.blue-border { border-bottom: 4px solid #6e5500;}

.stat-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 12px;
}

.stat-title {
    font-size: 13px;
    font-weight: 700;
    color: #b59a00;
    line-height: 1.3;
}

/*Kotak ikon dikartu */
.stat-icon {
    width: 38px;
    height: 38px;
    border-radius: 10px;
    display: grid;
}
.btn-logout {
    width: 100%;
    padding: 11px;
    margin-top: 12px;
    border: 1px solid #eadfc4;
    border-radius: 10px;
    background: #fff9ed;
    color: #8b6730;
    font-family: 'Poppins', sans-serif;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
}

.btn-logout:hover {
    background: #8b6730;
    color: white;
}
</style>