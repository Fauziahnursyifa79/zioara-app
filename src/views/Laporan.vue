
<script setup>
import { ref, computed } from 'vue'

// ==========================================
// 1. MENERIMA DATA DARI APP.VUE
// ==========================================

const props = defineProps({
    transaksi: {
        type: Array,
        default: () => []
    },
    pengeluaran: {
        type: Array,
        default: () => []
    }
})

const emit = defineEmits(['tambah-pengeluaran'])

// ==========================================
// 2. PENGATURAN PERIODE
// ==========================================

const periodeAktif = ref('Harian')

const tanggalAktif = ref(
    tanggalLokal(new Date())
)

const bulanAktif = ref(
    String(new Date().getMonth() + 1)
)

const tahunAktif = ref(
    String(new Date().getFullYear())
)

const daftarTahun = ['2025', '2026', '2027', '2028']

const daftarBulan = [
    { nama: 'Januari', nilai: '1' },
    { nama: 'Februari', nilai: '2' },
    { nama: 'Maret', nilai: '3' },
    { nama: 'April', nilai: '4' },
    { nama: 'Mei', nilai: '5' },
    { nama: 'Juni', nilai: '6' },
    { nama: 'Juli', nilai: '7' },
    { nama: 'Agustus', nilai: '8' },
    { nama: 'September', nilai: '9' },
    { nama: 'Oktober', nilai: '10' },
    { nama: 'November', nilai: '11' },
    { nama: 'Desember', nilai: '12' }
]

// ==========================================
// 3. FORMAT TANGGAL DAN RUPIAH
// ==========================================

function tanggalLokal(tanggal) {
    const tahun = tanggal.getFullYear()
    const bulan = String(tanggal.getMonth() + 1).padStart(2, '0')
    const hari = String(tanggal.getDate()).padStart(2, '0')

    return `${tahun}-${bulan}-${hari}`
}

function formatRupiah(angka) {
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0
    }).format(angka || 0)
}

function formatTanggal(tanggal) {
    if (!tanggal) return '-'

    return new Date(tanggal).toLocaleDateString('id-ID', {
        day: '2-digit',
        month: 'long',
        year: 'numeric'
    })
}

// ==========================================
// 4. BATAS TANGGAL MINGGU
// ==========================================

const batasMinggu = computed(() => {
    const tanggal = new Date(tanggalAktif.value + 'T00:00:00')

    const hari = tanggal.getDay()
    const selisih = hari === 0 ? -6 : 1 - hari

    const awal = new Date(tanggal)
    awal.setDate(tanggal.getDate() + selisih)

    const akhir = new Date(awal)
    akhir.setDate(awal.getDate() + 6)

    return {
        awal: tanggalLokal(awal),
        akhir: tanggalLokal(akhir)
    }
})

// ==========================================
// 5. FILTER TRANSAKSI BERDASARKAN PERIODE
// ==========================================

const transaksiTampil = computed(() => {
    return props.transaksi.filter(item => {
        const tanggal = new Date(item.tanggal)

        if (isNaN(tanggal.getTime())) return false

        const tanggalTransaksi = tanggalLokal(tanggal)

        if (periodeAktif.value === 'Harian') {
            return tanggalTransaksi === tanggalAktif.value
        }

        if (periodeAktif.value === 'Mingguan') {
            return (
                tanggalTransaksi >= batasMinggu.value.awal &&
                tanggalTransaksi <= batasMinggu.value.akhir
            )
        }

        if (periodeAktif.value === 'Bulanan') {
            return (
                tanggal.getMonth() + 1 === Number(bulanAktif.value) &&
                tanggal.getFullYear() === Number(tahunAktif.value)
            )
        }

        if (periodeAktif.value === 'Tahunan') {
            return tanggal.getFullYear() === Number(tahunAktif.value)
        }

        return false
    }).sort((a, b) => new Date(b.tanggal) - new Date(a.tanggal))
})

// ==========================================
// 6. FILTER PENGELUARAN
// ==========================================

const pengeluaranTampil = computed(() => {
    return props.pengeluaran.filter(item => {
        const tanggal = item.tanggal

        if (periodeAktif.value === 'Harian') {
            return tanggal === tanggalAktif.value
        }

        if (periodeAktif.value === 'Mingguan') {
            return (
                tanggal >= batasMinggu.value.awal &&
                tanggal <= batasMinggu.value.akhir
            )
        }

        const tgl = new Date(tanggal + 'T00:00:00')

        if (periodeAktif.value === 'Bulanan') {
            return (
                tgl.getMonth() + 1 === Number(bulanAktif.value) &&
                tgl.getFullYear() === Number(tahunAktif.value)
            )
        }

        if (periodeAktif.value === 'Tahunan') {
            return tgl.getFullYear() === Number(tahunAktif.value)
        }

        return false
    })
})

// ==========================================
// 7. PERHITUNGAN LAPORAN
// ==========================================

// Total pendapatan penjualan
const totalPenjualan = computed(() => {
    return transaksiTampil.value.reduce(
        (total, item) => total + Number(item.total || 0),
        0
    )
})

// Modal barang yang sudah terjual
const totalModal = computed(() => {
    return transaksiTampil.value.reduce((total, transaksi) => {
        return total + (transaksi.items || []).reduce((jumlah, item) => {
            return jumlah + (
                Number(item.hargaBeli || 0) *
                Number(item.jumlah || 0)
            )
        }, 0)
    }, 0)
})

// Laba kotor
const labaKotor = computed(() => {
    return totalPenjualan.value - totalModal.value
})

// Total pengeluaran operasional
const totalPengeluaran = computed(() => {
    return pengeluaranTampil.value.reduce(
        (total, item) => total + Number(item.nominal || 0),
        0
    )
})

// Keuntungan bersih
const keuntunganBersih = computed(() => {
    return labaKotor.value - totalPengeluaran.value
})

// Jumlah barang terjual
const jumlahBarangTerjual = computed(() => {
    return transaksiTampil.value.reduce((total, transaksi) => {
        return total + (transaksi.items || []).reduce(
            (jumlah, item) => jumlah + Number(item.jumlah || 0),
            0
        )
    }, 0)
})

// ==========================================
// 8. FORM TAMBAH PENGELUARAN
// ==========================================

const modalPengeluaran = ref(false)

const formPengeluaran = ref({
    keterangan: '',
    kategori: 'Operasional',
    nominal: '',
    tanggal: tanggalLokal(new Date())
})

function bukaFormPengeluaran() {
    formPengeluaran.value = {
        keterangan: '',
        kategori: 'Operasional',
        nominal: '',
        tanggal: tanggalLokal(new Date())
    }

    modalPengeluaran.value = true
}

function simpanPengeluaran() {
    const data = formPengeluaran.value

    if (
        !data.keterangan.trim() ||
        !data.nominal ||
        Number(data.nominal) <= 0 ||
        !data.tanggal
    ) {
        alert('Lengkapi semua data pengeluaran!')
        return
    }

    emit('tambah-pengeluaran', {
        id: Date.now(),
        keterangan: data.keterangan.trim(),
        kategori: data.kategori,
        nominal: Number(data.nominal),
        tanggal: data.tanggal
    })

    modalPengeluaran.value = false
    alert('Pengeluaran berhasil disimpan!')
}

// ==========================================
// 9. INFORMASI PERIODE
// ==========================================

const keteranganPeriode = computed(() => {
    if (periodeAktif.value === 'Harian') {
        return formatTanggal(tanggalAktif.value)
    }

    if (periodeAktif.value === 'Mingguan') {
        return `${formatTanggal(batasMinggu.value.awal)} - ${formatTanggal(batasMinggu.value.akhir)}`
    }

    if (periodeAktif.value === 'Bulanan') {
        const bulan = daftarBulan.find(
            item => item.nilai === bulanAktif.value
        )

        return `${bulan?.nama || ''} ${tahunAktif.value}`
    }

    return `Tahun ${tahunAktif.value}`
})

// ==========================================
// 10. CETAK LAPORAN
// ==========================================

function cetakLaporan() {
    window.print()
}
</script>

<template>
    <main class="report-page">

        <!-- HEADER -->
        <header class="report-header">
            <div>
                <span class="report-tag">ZIORA BABY SHOP</span>
                <h1>Laporan Penjualan</h1>
                <p>Pantau transaksi, modal, pengeluaran dan keuntungan toko.</p>
            </div>

            <button class="btn-print" @click="cetakLaporan">
                🖨 Cetak Laporan
            </button>
        </header>

        <!-- PILIH PERIODE -->
        <section class="period-panel">
            <div class="period-heading">
                <div>
                    <h3>Periode Laporan</h3>
                    <p>Pilih periode untuk melihat rekap penjualan.</p>
                </div>
                <span class="period-badge">{{ keteranganPeriode }}</span>
            </div>

            <div class="period-buttons">
                <button
                    v-for="periode in ['Harian', 'Mingguan', 'Bulanan', 'Tahunan']"
                    :key="periode"
                    :class="{ active: periodeAktif === periode }"
                    @click="periodeAktif = periode"
                >
                    {{ periode }}
                </button>
            </div>

            <div class="period-inputs">

                <div v-if="periodeAktif === 'Harian' || periodeAktif === 'Mingguan'">
                    <label>{{ periodeAktif === 'Harian' ? 'Pilih Tanggal' : 'Pilih Tanggal dalam Minggu' }}</label>
                    <input type="date" v-model="tanggalAktif">
                </div>

                <template v-if="periodeAktif === 'Bulanan'">
                    <div>
                        <label>Pilih Bulan</label>
                        <select v-model="bulanAktif">
                            <option
                                v-for="bulan in daftarBulan"
                                :key="bulan.nilai"
                                :value="bulan.nilai"
                            >
                                {{ bulan.nama }}
                            </option>
                        </select>
                    </div>

                    <div>
                        <label>Pilih Tahun</label>
                        <select v-model="tahunAktif">
                            <option v-for="tahun in daftarTahun" :key="tahun">
                                {{ tahun }}
                            </option>
                        </select>
                    </div>
                </template>

                <div v-if="periodeAktif === 'Tahunan'">
                    <label>Pilih Tahun</label>
                    <select v-model="tahunAktif">
                        <option v-for="tahun in daftarTahun" :key="tahun">
                            {{ tahun }}
                        </option>
                    </select>
                </div>

            </div>
        </section>

        <!-- RINGKASAN -->
        <section class="report-summary">

            <div class="summary-card">
                <div class="summary-icon icon-sales">💰</div>
                <div>
                    <p>Total Penjualan</p>
                    <h3>{{ formatRupiah(totalPenjualan) }}</h3>
                    <small>{{ transaksiTampil.length }} transaksi berhasil</small>
                </div>
            </div>

            <div class="summary-card">
                <div class="summary-icon icon-capital">📦</div>
                <div>
                    <p>Modal Barang Terjual</p>
                    <h3>{{ formatRupiah(totalModal) }}</h3>
                    <small>{{ jumlahBarangTerjual }} barang terjual</small>
                </div>
            </div>

            <div class="summary-card">
                <div class="summary-icon icon-expense">💸</div>
                <div>
                    <p>Total Pengeluaran</p>
                    <h3>{{ formatRupiah(totalPengeluaran) }}</h3>
                    <small>Biaya operasional toko</small>
                </div>
            </div>

            <div class="summary-card">
                <div class="summary-icon icon-profit">📈</div>
                <div>
                    <p>Keuntungan Bersih</p>
                    <h3 :class="{ 'negative-profit': keuntunganBersih < 0 }">
                        {{ formatRupiah(keuntunganBersih) }}
                    </h3>
                    <small>Setelah dikurangi modal dan biaya</small>
                </div>
            </div>

        </section>

        <!-- RINCIAN KEUANGAN -->
        <section class="report-panel">
            <div class="panel-heading">
                <div>
                    <h3>Rincian Keuangan</h3>
                    <p>Perhitungan pendapatan dan keuntungan toko.</p>
                </div>
                <span>💼</span>
            </div>

            <div class="finance-list">
                <div>
                    <span>Total Penjualan</span>
                    <strong>{{ formatRupiah(totalPenjualan) }}</strong>
                </div>

                <div>
                    <span>(-) Modal Barang Terjual</span>
                    <strong class="text-orange">{{ formatRupiah(totalModal) }}</strong>
                </div>

                <div class="finance-subtotal">
                    <span>Laba Kotor</span>
                    <strong>{{ formatRupiah(labaKotor) }}</strong>
                </div>

                <div>
                    <span>(-) Pengeluaran Operasional</span>
                    <strong class="text-orange">{{ formatRupiah(totalPengeluaran) }}</strong>
                </div>

                <div class="finance-total">
                    <span>Keuntungan Bersih</span>
                    <strong :class="{ 'negative-profit': keuntunganBersih < 0 }">
                        {{ formatRupiah(keuntunganBersih) }}
                    </strong>
                </div>
            </div>
        </section>

        <!-- RIWAYAT TRANSAKSI -->
        <section class="report-panel">
            <div class="panel-heading">
                <div>
                    <h3>Riwayat Transaksi</h3>
                    <p>Daftar transaksi kasir berdasarkan periode yang dipilih.</p>
                </div>

                <span class="total-label">{{ transaksiTampil.length }} Transaksi</span>
            </div>

            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>No.</th>
                            <th>No. Transaksi</th>
                            <th>Tanggal</th>
                            <th>Pelanggan</th>
                            <th>Metode</th>
                            <th>Total</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="(item, index) in transaksiTampil" :key="item.nomor">
                            <td>{{ index + 1 }}</td>
                            <td class="transaction-number">{{ item.nomor }}</td>
                            <td>{{ formatTanggal(item.tanggal) }}</td>
                            <td>{{ item.pelanggan }}</td>
                            <td>
                                <span class="payment-badge">
                                    {{ item.metode }}
                                </span>
                            </td>
                            <td class="amount-cell">{{ formatRupiah(item.total) }}</td>
                        </tr>

                        <tr v-if="transaksiTampil.length === 0">
                            <td colspan="6" class="empty-table">
                                <span>📭</span>
                                <strong>Belum ada transaksi</strong>
                                <small>Transaksi kasir akan muncul di sini setelah pembayaran berhasil.</small>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- PENGELUARAN -->
        <section class="report-panel">
            <div class="panel-heading expense-heading">
                <div>
                    <h3>Pengeluaran Toko</h3>
                    <p>Catat pembelian kebutuhan dan biaya operasional toko.</p>
                </div>

                <button class="btn-add-expense" @click="bukaFormPengeluaran">
                    + Tambah Pengeluaran
                </button>
            </div>

            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>No.</th>
                            <th>Tanggal</th>
                            <th>Keterangan</th>
                            <th>Kategori</th>
                            <th>Nominal</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="(item, index) in pengeluaranTampil" :key="item.id">
                            <td>{{ index + 1 }}</td>
                            <td>{{ formatTanggal(item.tanggal) }}</td>
                            <td>{{ item.keterangan }}</td>
                            <td>
                                <span class="expense-category">{{ item.kategori }}</span>
                            </td>
                            <td class="amount-cell">{{ formatRupiah(item.nominal) }}</td>
                        </tr>

                        <tr v-if="pengeluaranTampil.length === 0">
                            <td colspan="5" class="empty-table">
                                <span>🧾</span>
                                <strong>Belum ada pengeluaran</strong>
                                <small>Pengeluaran toko yang kamu tambahkan akan muncul di sini.</small>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- MODAL TAMBAH PENGELUARAN -->
        <div
            v-if="modalPengeluaran"
            class="modal-overlay"
            @click.self="modalPengeluaran = false"
        >
            <div class="expense-modal">
                <div class="modal-header">
                    <div>
                        <h2>Tambah Pengeluaran</h2>
                        <p>Masukkan biaya operasional toko.</p>
                    </div>

                    <button class="btn-close" @click="modalPengeluaran = false">✕</button>
                </div>

                <form @submit.prevent="simpanPengeluaran">
                    <div class="form-group">
                        <label>Keterangan Pengeluaran</label>
                        <input
                            v-model="formPengeluaran.keterangan"
                            placeholder="Contoh: Biaya listrik toko"
                            required
                        >
                    </div>

                    <div class="form-group">
                        <label>Kategori</label>
                        <select v-model="formPengeluaran.kategori">
                            <option>Operasional</option>
                            <option>Pembelian Barang</option>
                            <option>Transportasi</option>
                            <option>Listrik dan Air</option>
                            <option>Gaji Karyawan</option>
                            <option>Lainnya</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>Nominal Pengeluaran</label>
                        <input
                            type="number"
                            v-model.number="formPengeluaran.nominal"
                            min="1"
                            placeholder="Masukkan nominal"
                            required
                        >
                    </div>

                    <div class="form-group">
                        <label>Tanggal Pengeluaran</label>
                        <input
                            type="date"
                            v-model="formPengeluaran.tanggal"
                            required
                        >
                    </div>

                    <div class="modal-actions">
                        <button
                            type="button"
                            class="btn-cancel"
                            @click="modalPengeluaran = false"
                        >
                            Batal
                        </button>

                        <button type="submit" class="btn-save">
                            Simpan Pengeluaran
                        </button>
                    </div>
                </form>
            </div>
        </div>

    </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');

* {
    box-sizing: border-box;
}

.report-page {
    width: 100%;
    min-height: 100%;
    padding: 28px 36px;
    display: flex;
    flex-direction: column;
    gap: 22px;
    font-family: 'Plus Jakarta Sans', sans-serif;
    color: #705a35;
}

.report-header,
.period-heading,
.panel-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
}

.report-tag {
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 1.5px;
    color: #a1813c;
}

.report-header h1 {
    font-size: 25px;
    font-weight: 800;
    color: #a1813c;
    margin: 7px 0;
}

.report-header p,
.period-heading p,
.panel-heading p {
    font-size: 12px;
    color: #a49a88;
}

.btn-print,
.btn-add-expense {
    border: none;
    background: #a1813c;
    color: white;
    padding: 11px 16px;
    border-radius: 9px;
    font-size: 11px;
    font-weight: 700;
    cursor: pointer;
    white-space: nowrap;
}

.period-panel,
.report-panel {
    background: white;
    border: 1px solid #eee9df;
    border-radius: 15px;
    padding: 22px;
    box-shadow: 0 3px 12px rgba(50, 40, 20, .025);
}

.period-heading h3,
.panel-heading h3 {
    font-size: 15px;
    font-weight: 800;
    color: #846b3e;
    margin-bottom: 5px;
}

.period-badge,
.total-label {
    background: #f5f0e5;
    color: #95783f;
    padding: 8px 12px;
    border-radius: 7px;
    font-size: 10px;
    font-weight: 700;
}

.period-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 9px;
    margin: 20px 0;
}

.period-buttons button {
    padding: 9px 19px;
    border: 1px solid #e9e4da;
    background: white;
    color: #9c8c6c;
    border-radius: 8px;
    font-size: 11px;
    font-weight: 700;
    cursor: pointer;
}

.period-buttons button.active {
    background: #a1813c;
    border-color: #a1813c;
    color: white;
}

.period-inputs {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.period-inputs > div {
    display: flex;
    flex-direction: column;
    gap: 7px;
    min-width: 180px;
}

.period-inputs label,
.form-group label {
    font-size: 11px;
    font-weight: 700;
    color: #80683e;
}

.period-inputs input,
.period-inputs select,
.form-group input,
.form-group select {
    height: 40px;
    padding: 0 12px;
    border: 1px solid #e7e1d5;
    border-radius: 8px;
    background: white;
    color: #80683e;
    outline: none;
    font-family: inherit;
    font-size: 11px;
}

.period-inputs input:focus,
.period-inputs select:focus,
.form-group input:focus,
.form-group select:focus {
    border-color: #a1813c;
}

.report-summary {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 15px;
}

.summary-card {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 0;
    background: white;
    border: 1px solid #eee9df;
    border-radius: 13px;
    padding: 17px;
}

.summary-icon {
    width: 43px;
    height: 43px;
    min-width: 43px;
    display: grid;
    place-items: center;
    border-radius: 11px;
    font-size: 20px;
}

.icon-sales { background: #f5f0e5; }
.icon-capital { background: #f1eff8; }
.icon-expense { background: #fff0e9; }
.icon-profit { background: #eaf5ed; }

.summary-card p {
    color: #a49a88;
    font-size: 10px;
    margin-bottom: 6px;
}

.summary-card h3 {
    font-size: clamp(13px, 1.25vw, 19px);
    font-weight: 800;
    color: #80683e;
    overflow-wrap: anywhere;
}

.summary-card small {
    display: block;
    color: #aaa08f;
    font-size: 9px;
    margin-top: 5px;
}

.negative-profit {
    color: #dc5b50 !important;
}

.panel-heading {
    margin-bottom: 20px;
}

.panel-heading > span {
    font-size: 20px;
}

.finance-list {
    display: flex;
    flex-direction: column;
}

.finance-list > div {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    padding: 14px 4px;
    border-bottom: 1px solid #f1eee8;
    font-size: 12px;
}

.finance-list span {
    color: #9b907d;
}

.finance-list strong {
    color: #80683e;
    text-align: right;
}

.finance-list .text-orange {
    color: #d18a4e;
}

.finance-list .finance-subtotal {
    background: #faf8f3;
    padding: 15px 12px;
    margin: 7px 0;
    border-radius: 8px;
    font-weight: 700;
}

.finance-list .finance-total {
    border: none;
    background: #f5f0e5;
    border-radius: 9px;
    padding: 17px 12px;
    margin-top: 10px;
    font-weight: 800;
    font-size: 13px;
}

.table-wrapper {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 720px;
    border-collapse: collapse;
}

thead {
    background: #faf8f4;
}

th {
    padding: 13px 12px;
    color: #927a50;
    font-size: 10px;
    text-align: left;
    font-weight: 800;
    white-space: nowrap;
}

td {
    padding: 14px 12px;
    border-bottom: 1px solid #f1eee8;
    color: #81745e;
    font-size: 11px;
    white-space: nowrap;
}

.transaction-number {
    color: #a1813c;
    font-weight: 700;
}

.payment-badge,
.expense-category {
    display: inline-block;
    background: #f5f0e5;
    color: #92743b;
    border-radius: 6px;
    padding: 6px 9px;
    font-size: 10px;
    font-weight: 700;
}

.amount-cell {
    font-weight: 800;
    color: #80683e;
}

.empty-table {
    height: 145px;
    text-align: center;
    white-space: normal;
}

.empty-table span,
.empty-table strong,
.empty-table small {
    display: block;
}

.empty-table span {
    font-size: 25px;
    margin-bottom: 8px;
}

.empty-table strong {
    font-size: 12px;
    color: #80683e;
    margin-bottom: 5px;
}

.empty-table small {
    font-size: 10px;
    color: #aaa08f;
}

.expense-heading {
    align-items: center;
}

.modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: rgba(30, 25, 18, .55);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
}

.expense-modal {
    width: 100%;
    max-width: 450px;
    max-height: 90vh;
    overflow-y: auto;
    background: white;
    border-radius: 17px;
    padding: 25px;
    box-shadow: 0 15px 50px rgba(0,0,0,.15);
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 23px;
}

.modal-header h2 {
    font-size: 18px;
    color: #80683e;
    margin-bottom: 5px;
}

.modal-header p {
    font-size: 11px;
    color: #aaa08f;
}

.btn-close {
    border: none;
    background: #f5f0e5;
    color: #80683e;
    width: 32px;
    height: 32px;
    border-radius: 8px;
    cursor: pointer;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-bottom: 16px;
}

.form-group input,
.form-group select {
    width: 100%;
    height: 43px;
}

.modal-actions {
    display: flex;
    gap: 10px;
    margin-top: 24px;
}

.modal-actions button {
    flex: 1;
    border: none;
    border-radius: 8px;
    padding: 12px;
    font-size: 11px;
    font-weight: 700;
    cursor: pointer;
}

.btn-cancel {
    background: #f5f0e5;
    color: #80683e;
}

.btn-save {
    background: #a1813c;
    color: white;
}

@media (max-width: 1100px) {
    .report-summary {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 650px) {
    .report-page {
        padding: 18px 14px;
    }

    .report-header {
        align-items: flex-start;
        flex-direction: column;
    }

    .period-panel,
    .report-panel {
        padding: 16px;
    }

    .period-heading {
        align-items: flex-start;
        flex-direction: column;
    }

    .report-summary {
        grid-template-columns: 1fr;
    }

    .expense-heading {
        align-items: flex-start;
        flex-direction: column;
    }

    .period-inputs > div {
        width: 100%;
    }
}

@media print {
    @page {
        size: A4;
        margin: 12mm;
    }

    :global(body) {
        background: white !important;
    }

    .report-page {
        padding: 0;
    }

    .btn-print,
    .btn-add-expense,
    .period-buttons,
    .period-inputs,
    .modal-overlay {
        display: none !important;
    }

    .period-panel,
    .report-panel,
    .summary-card {
        box-shadow: none;
        break-inside: avoid;
    }

    .report-summary {
        grid-template-columns: repeat(2, 1fr);
    }

    table {
        min-width: 0;
    }

    th, td {
        font-size: 8px;
        padding: 7px 5px;
    }
}
</style>
