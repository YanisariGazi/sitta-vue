<template>
  <v-container>
    <v-row class="mb-4 align-center">
      <v-col cols="12" md="6">
        <h2 class="text-h5 font-weight-bold">Tracking Bahan Ajar</h2>
      </v-col>
    </v-row>
    <v-row class="mb-5" justify="center">
      <v-col class="d-flex align-center" cols="12" md="6" sm="8">
        <v-text-field
          v-model="searchQuery"
          class="mr-2 white"
          dense
          flat
          hide-details
          label="Masukkan Nomor DO"
          outlined
          placeholder="Contoh: DO2025-0001"
          solo
          @keydown.enter="onSearch"
        ></v-text-field>
        <v-btn
          color="primary"
          :disabled="!searchQuery"
          large
          :loading="isLoading"
          @click="onSearch"
        >
          Search
        </v-btn>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" md="8" sm="10">
        <v-alert v-if="isLoading" text type="info">
          Mencari informasi pengiriman...
        </v-alert>

        <v-alert
          v-else-if="searchAttempted && !trackingData"
          text
          type="warning"
        >
          Nomor DO <strong>{{ lastSearchedQuery }}</strong> tidak ditemukan,
          atau formatnya salah.
        </v-alert>

        <v-card v-else-if="trackingData" class="pa-5" elevation="3">
          <v-card-title class="text-h6 primary--text font-weight-bold mb-4">
            Informasi Pengiriman
          </v-card-title>

          <v-row class="text-body-2 mb-4" dense>
            <v-col cols="12" md="6">
              <div><strong>Nomor DO:</strong> {{ lastSearchedQuery }}</div>
              <div>
                <strong>Status:</strong>
                <v-chip color="orange" dark small>{{
                  trackingData.status
                }}</v-chip>
              </div>
              <div>
                <strong>Tanggal Kirim:</strong>
                {{ trackingData.tanggalKirim }}
              </div>
              <div>
                <strong>Total:</strong> {{ formatRupiah(trackingData.total) }}
              </div>
            </v-col>
            <v-col cols="12" md="6">
              <div><strong>Nama Penerima:</strong> {{ trackingData.nama }}</div>
              <div>
                <strong>Ekspedisi:</strong> {{ trackingData.ekspedisi }}
              </div>
              <div><strong>Paket:</strong> {{ trackingData.paket }}</div>
            </v-col>
          </v-row>

          <v-divider class="my-4"></v-divider>

          <v-card-title class="text-h6 font-weight-bold mb-4">
            Riwayat Perjalanan
          </v-card-title>

          <v-timeline align-top dense>
            <v-timeline-item
              v-for="(riwayat, index) in trackingData.perjalanan"
              :key="index"
              :color="index === 0 ? 'success' : 'grey lighten-1'"
              small
            >
              <div class="text-body-2">
                <span class="font-weight-bold" v-text="riwayat.waktu"></span> -
                {{ riwayat.keterangan }}
              </div>
            </v-timeline-item>
          </v-timeline>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
  const API = 'http://localhost:3002/tracking'

  export default {
    data () {
      return {
        searchQuery: '',
        lastSearchedQuery: '',
        trackingData: null,
        isLoading: false,
        searchAttempted: false,
      }
    },
    methods: {
      async onSearch () {
        try {
          if (!this.searchQuery) return

          this.isLoading = true
          this.trackingData = null
          this.searchAttempted = true
          this.lastSearchedQuery = this.searchQuery.toUpperCase()
          await this.$axios.get(`${API}?nomor_do=${this.lastSearchedQuery}`)
            .then(({ data }) => {
              this.trackingData = data[0]
            })
            .catch((e) => {
              console.log('🚀 ~ e:', e)
              this.trackingData = null
              alert(`Nomor DO ${this.lastSearchedQuery} tidak ditemukan.`)
            })
        } catch (error) {
          console.error('Gagal mencari tracking DO:', error)
          this.trackingData = null
          alert('Gagal terhubung ke server API tracking.')
        } finally {
          this.isLoading = false
        }
      },
      formatRupiah (number, locales = 'id-ID', style = 'currency', currency = 'IDR') {
        if (typeof number !== 'number') return number

        return new Intl.NumberFormat(locales, {
          style,
          currency,
          minimumFractionDigits: 0,
          maximumFractionDigits: 0,
        }).format(number)
      },
    },
  }
</script>

<style scoped>
/* Pastikan tombol navigasi 'Tracking DO' aktif */
.active-nav-button {
  border-bottom: 2px solid white
}
/* Style tambahan untuk tampilan pencarian */
.v-text-field.white {
  background-color: white !important
}
/* Style untuk timeline jika diperlukan */
.v-timeline-item__body {
  padding-bottom: 20px
}
</style>