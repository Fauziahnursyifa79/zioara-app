<script setup>
import { ref } from 'vue'

const emit = defineEmits(['login-berhasil', 'login-google'])

const email = ref('')
const password = ref('')
const ingatSaya = ref(false)
const tampilPassword = ref(false)
const pesan = ref('')
const tipePesan = ref('error')
const loading = ref(false)

// LOGIN EMAIL
function login() {
  pesan.value = ''

  if (!email.value || !password.value) {
    tipePesan.value = 'error'
    pesan.value = 'Email dan password wajib diisi!'
    return
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) {
    tipePesan.value = 'error'
    pesan.value = 'Format email tidak valid!'
    return
  }

  loading.value = true

  // DEMO LOGIN - BELUM TERHUBUNG BACKEND
  setTimeout(() => {
    loading.value = false

    emit('login-berhasil', {
      email: email.value,
      ingatSaya: ingatSaya.value
    })
  }, 700)
}

// LOGIN GOOGLE
function loginGoogle() {
  // Akan dihubungkan dengan Firebase Google Authentication
  emit('login-google')
}

// LUPA PASSWORD
function lupaPassword() {
  tipePesan.value = 'error'
  pesan.value = 'Fitur lupa password belum diaktifkan.'
}
</script>

<template>
  <div class="login-page">

    <!-- BAGIAN KIRI -->
    <div class="login-banner">
      <div class="banner-content">

        <div class="brand-logo">
          <div class="logo-icon">Z</div>
          <div>
            <h2>Ziora Baby Shop</h2>
            <p>Perlengkapan Baby Terbaik</p>
          </div>
        </div>

        <div class="banner-text">
          <span class="welcome-label">WELCOME TO ZIORA</span>

          <h1>
            Kelola Toko
            <span>Lebih Mudah</span>
            Setiap Hari.
          </h1>

          <p>
            Selamat datang di sistem manajemen Ziora Baby Shop.
            Kelola penjualan, produk, stok, dan laporan toko
            dalam satu aplikasi.
          </p>
        </div>

        <div class="banner-footer">
          <span>✦</span> Sistem Kasir Ziora Baby Shop
        </div>

      </div>

      <div class="circle circle-one"></div>
      <div class="circle circle-two"></div>
    </div>

    <!-- BAGIAN KANAN -->
    <div class="login-content">

      <div class="login-form-wrapper">

        <div class="mobile-logo">
          <div class="logo-icon">Z</div>
          <h2>Ziora Baby Shop</h2>
        </div>

        <div class="form-heading">
          <span class="heading-label">SELAMAT DATANG KEMBALI</span>
          <h2>Login Akun</h2>
          <p>Masukkan informasi akun untuk melanjutkan.</p>
        </div>

        <!-- PESAN -->
        <div
          v-if="pesan"
          class="pesan-login"
          :class="tipePesan"
        >
          {{ pesan }}
        </div>

        <!-- FORM LOGIN -->
        <form @submit.prevent="login">

          <div class="form-group">
            <label>Email</label>

            <div class="input-wrapper">
              <span class="input-icon">✉</span>

              <input
                v-model="email"
                type="email"
                placeholder="Masukkan email Anda"
                autocomplete="username"
              />
            </div>
          </div>

          <div class="form-group">
            <label>Password</label>

            <div class="input-wrapper">
              <span class="input-icon">🔒</span>

              <input
                v-model="password"
                :type="tampilPassword ? 'text' : 'password'"
                placeholder="Masukkan password"
                autocomplete="current-password"
              />

              <button
                type="button"
                class="toggle-password"
                @click="tampilPassword = !tampilPassword"
              >
                {{ tampilPassword ? 'Sembunyikan' : 'Lihat' }}
              </button>
            </div>
          </div>

          <div class="form-options">

            <label class="remember">
              <input
                type="checkbox"
                v-model="ingatSaya"
              />
              <span>Ingat saya</span>
            </label>

            <button
              type="button"
              class="forgot-password"
              @click="lupaPassword"
            >
              Lupa password?
            </button>

          </div>

          <button
            type="submit"
            class="btn-login"
            :disabled="loading"
          >
            {{ loading ? 'Memproses...' : 'Login' }}
            <span>→</span>
          </button>

        </form>

        <!-- PEMBATAS -->
        <div class="divider">
          <span></span>
          <p>ATAU LOGIN DENGAN</p>
          <span></span>
        </div>

        <!-- GOOGLE -->
        <button
          type="button"
          class="btn-google"
          @click="loginGoogle"
        >
          <svg viewBox="0 0 48 48" width="21" height="21">
            <path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/>
            <path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.76 7.18l7.73 6C44.42 38.02 46.98 31.88 46.98 24.55z"/>
            <path fill="#FBBC05" d="M10.53 28.59A14.4 14.4 0 0 1 9.75 24c0-1.59.27-3.12.76-4.59l-7.98-6.19A23.9 23.9 0 0 0 0 24c0 3.86.92 7.52 2.56 10.78l7.97-6.19z"/>
            <path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.91-5.8l-7.73-6c-2.15 1.45-4.92 2.3-8.18 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/>
          </svg>

          <span>Login dengan Google</span>
        </button>

        <div class="login-footer">
          <p>© 2026 Ziora Baby Shop</p>
          <span>Perlengkapan Baby Terbaik</span>
        </div>

      </div>

    </div>

  </div>
</template>

<style scoped>
/* RESET GLOBAL AGAR LOGIN TIDAK DIBATASI CSS BAWAAN VITE */
:global(*) {
  box-sizing: border-box;
}

:global(html),
:global(body),
:global(#app) {
  width: 100% !important;
  min-width: 100% !important;
  min-height: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

:global(body) {
  overflow-x: hidden;
}

/* HALAMAN LOGIN FULL SCREEN */
.login-page {
  position: fixed;
  inset: 0;
  z-index: 9999;
  width: 100vw;
  height: 100vh;
  min-height: 100dvh;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  overflow-y: auto;
  overflow-x: hidden;
  background: #fff;
  font-family: 'Plus Jakarta Sans', 'Segoe UI', sans-serif;
}

/* BAGIAN KIRI */
.login-banner {
  position: relative;
  min-width: 0;
  min-height: 100%;
  overflow: hidden;
  background: linear-gradient(145deg, #9e844d, #70552d);
  color: white;
  display: flex;
  align-items: center;
  padding: 55px 65px;
}

.banner-content {
  position: relative;
  z-index: 2;
  width: 100%;
}

.brand-logo {
  display: flex;
  align-items: center;
  gap: 13px;
}

.logo-icon {
  width: 49px;
  height: 49px;
  flex-shrink: 0;
  background: white;
  color: #927642;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 13px;
  font-size: 27px;
  font-weight: 800;
}

.brand-logo h2,
.mobile-logo h2 {
  font-size: 17px;
  margin: 0 0 4px;
  font-weight: 700;
}

.brand-logo p {
  font-size: 11px;
  margin: 0;
  opacity: .8;
}

.banner-text {
  margin-top: 115px;
  max-width: 480px;
}

.welcome-label,
.heading-label {
  font-size: 10px;
  letter-spacing: 2px;
  font-weight: 700;
}

.banner-text h1 {
  font-size: clamp(34px, 4vw, 52px);
  line-height: 1.25;
  margin: 20px 0;
  font-weight: 750;
}

.banner-text h1 span {
  color: #f1dfb6;
}

.banner-text p {
  font-size: 14px;
  line-height: 1.9;
  max-width: 410px;
  opacity: .85;
}

.banner-footer {
  margin-top: 110px;
  font-size: 12px;
  opacity: .85;
}

.banner-footer span {
  margin-right: 7px;
}

.circle {
  position: absolute;
  border: 1px solid #ffffff20;
  border-radius: 50%;
  pointer-events: none;
}

.circle-one {
  width: 450px;
  height: 450px;
  right: -160px;
  top: -130px;
}

.circle-two {
  width: 350px;
  height: 350px;
  right: -100px;
  bottom: -160px;
}

/* BAGIAN KANAN */
.login-content {
  min-width: 0;
  min-height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 45px;
  background: #fff;
}

.login-form-wrapper {
  width: 100%;
  max-width: 410px;
  margin: auto;
}

.mobile-logo {
  display: none;
  align-items: center;
  gap: 12px;
  margin-bottom: 45px;
}

.form-heading {
  margin-bottom: 35px;
}

.form-heading h2 {
  color: #38352e;
  font-size: 30px;
  margin: 13px 0 9px;
  font-weight: 750;
}

.form-heading p {
  font-size: 13px;
  color: #99958c;
  margin: 0;
}

.heading-label {
  color: #a18855;
}

.form-group {
  margin-bottom: 22px;
}

.form-group label {
  display: block;
  font-size: 13px;
  font-weight: 650;
  color: #49463f;
  margin-bottom: 10px;
}

.input-wrapper {
  height: 52px;
  display: flex;
  align-items: center;
  border: 1px solid #e9e6df;
  border-radius: 9px;
  padding: 0 14px;
  transition: .2s;
}

.input-wrapper:focus-within {
  border-color: #9e844d;
  box-shadow: 0 0 0 3px #9e844d15;
}

.input-icon {
  color: #a18855;
  margin-right: 11px;
  font-size: 15px;
}

.input-wrapper input {
  flex: 1;
  min-width: 0;
  border: none;
  outline: none;
  background: transparent;
  font-family: inherit;
  font-size: 12px;
  color: #38352e;
}

.input-wrapper input::placeholder {
  color: #b8b5ad;
}

.toggle-password {
  border: none;
  background: none;
  color: #927642;
  font-size: 10px;
  cursor: pointer;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 3px 0 25px;
}

.remember {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #77736b;
  font-size: 11px;
  cursor: pointer;
}

.remember input {
  accent-color: #9e844d;
}

.forgot-password {
  border: none;
  background: none;
  color: #927642;
  font-size: 11px;
  cursor: pointer;
}

.btn-login {
  width: 100%;
  height: 51px;
  border: none;
  border-radius: 9px;
  background: #9e844d;
  color: white;
  font-size: 13px;
  font-weight: 650;
  cursor: pointer;
  transition: .2s;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 12px;
}

.btn-login:hover {
  background: #795f32;
  transform: translateY(-1px);
}

.btn-login:disabled {
  opacity: .65;
  cursor: not-allowed;
}

.divider {
  display: flex;
  align-items: center;
  gap: 13px;
  margin: 28px 0;
}

.divider span {
  flex: 1;
  height: 1px;
  background: #eeeae2;
}

.divider p {
  font-size: 9px;
  letter-spacing: 1px;
  color: #aaa69c;
  white-space: nowrap;
}

.btn-google {
  width: 100%;
  height: 51px;
  background: white;
  border: 1px solid #e9e6df;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  font-size: 12px;
  font-weight: 600;
  color: #514e47;
  cursor: pointer;
  transition: .2s;
}

.btn-google:hover {
  background: #faf9f6;
  border-color: #c5b48f;
}

.login-footer {
  text-align: center;
  margin-top: 55px;
}

.login-footer p {
  font-size: 11px;
  color: #89857c;
  margin-bottom: 5px;
}

.login-footer span {
  font-size: 10px;
  color: #b0aaa0;
}

.pesan-login {
  padding: 12px;
  margin-bottom: 20px;
  border-radius: 8px;
  font-size: 12px;
}

.pesan-login.error {
  background: #fff0ef;
  color: #c14e45;
}

/* RESPONSIVE TABLET DAN HP */
@media (max-width: 850px) {
  .login-page {
    position: fixed;
    inset: 0;
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    overflow-y: auto;
  }

  .login-banner {
    display: none;
  }

  .login-content {
    width: 100%;
    min-height: 100vh;
    min-height: 100dvh;
    padding: 30px 22px;
  }

  .login-form-wrapper {
    max-width: 430px;
  }

  .mobile-logo {
    display: flex;
  }

  .login-footer {
    margin-top: 45px;
  }
}

@media (max-height: 700px) and (min-width: 851px) {
  .login-banner {
    padding-top: 30px;
    padding-bottom: 30px;
  }

  .banner-text {
    margin-top: 55px;
  }

  .banner-footer {
    margin-top: 55px;
  }

  .login-content {
    padding-top: 25px;
    padding-bottom: 25px;
  }

  .form-heading {
    margin-bottom: 22px;
  }

  .form-group {
    margin-bottom: 16px;
  }

  .login-footer {
    margin-top: 30px;
  }
}
</style>
