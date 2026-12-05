
<script setup>
import { ref } from 'vue'

const namaProduk = ref('')
const hargaProduk = ref(0)
const stokProduk = ref(0)
</script>

<template>
    <div class="tambah-produk">
        <h2>Tambah Produk</h2>
        <p>Halaman untuk menambahkan produk baru.</p>

        <div>
            <label>Nama Produk</label>
            <input v-model="namaProduk" type="text">
        </div>

        <div>
            <label>Harga Produk</label>
            <input v-model="hargaProduk" type="number">
        </div>

        <div>
            <label>Stok Produk</label>
            <input v-model="stokProduk" type="number">
        </div>
    </div>
</template>

<style scoped>
.tambah-produk {
    width: 100%;
}

.tambah-produk input {
    display: block;
    padding: 10px;
    margin: 8px 0 16px;
}
</style>
