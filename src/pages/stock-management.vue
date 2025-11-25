<template>
  <v-container>
    <v-row class="mb-4 align-center">
      <v-col cols="12" md="6">
        <h2 class="text-h5 font-weight-bold">Manajemen Stok Bahan Ajar</h2>
      </v-col>
      <v-col class="text-md-right" cols="12" md="6">
        <v-btn color="blue" dark large @click="dialog = true">
          <v-icon left>mdi-plus</v-icon>
          Tambah Stok
        </v-btn>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" max-width="600px">
      <v-card>
        <v-card-title>
          <span class="text-h5">{{ formTitle }}</span>
        </v-card-title>
        <v-card-text>
          <v-container>
            <v-form ref="form" v-model="valid" lazy-validation>
              <v-text-field
                v-model="editedItem.kode"
                dense
                label="Kode Bahan Ajar"
                outlined
                :rules="[rules.required]"
              ></v-text-field>
              <v-text-field
                v-model="editedItem.judul"
                dense
                label="Judul"
                outlined
                :rules="[rules.required]"
              ></v-text-field>
              <v-select
                v-model="editedItem.kategori"
                dense
                :items="listKategori"
                label="Kategori"
                outlined
                :rules="[rules.required]"
              ></v-select>
              <v-select
                v-model="editedItem.upbjj"
                dense
                item-text="nama"
                item-value="nama"
                :items="listUpbjj"
                label="UPBJJ"
                outlined
                :rules="[rules.required]"
              ></v-select>
              <v-text-field
                v-model="editedItem.lokasiRak"
                dense
                label="Lokasi Rak"
                outlined
              ></v-text-field>
              <v-text-field
                v-model.number="editedItem.harga"
                dense
                label="Harga (Angka)"
                outlined
                :rules="[rules.required, rules.number]"
                type="number"
              ></v-text-field>
              <v-text-field
                v-model.number="editedItem.qty"
                dense
                label="Stok (Qty)"
                outlined
                :rules="[rules.required, rules.number]"
                type="number"
              ></v-text-field>
              <v-text-field
                v-model.number="editedItem.safety"
                dense
                label="Safety Stock"
                outlined
                :rules="[rules.required, rules.number]"
                type="number"
              ></v-text-field>
              <v-textarea
                v-model="editedItem.catatanHTML"
                dense
                hint="Gunakan tag HTML sederhana seperti <em> atau <b>"
                label="Catatan (HTML)"
                outlined
                rows="3"
              ></v-textarea>
            </v-form>
          </v-container>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn v-show="editedItem.kode !== ''" color="red darken-1" text @click="resetFields">
            Reset
          </v-btn>
          <v-btn color="red darken-1" text @click="closeModal">
            Batal
          </v-btn>
          <v-btn color="blue darken-1" text @click="edited ? onEdit() : onSave()">
            {{ button }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-card class="pa-4" elevation="1">
      <v-row class="mb-2 align-center" dense>
        <v-col class="d-flex align-center" cols="12" sm="3">
          <v-text-field
            v-model="search"
            append-icon="mdi-magnify"
            dense
            hide-details
            label="Cari Judul"
            outlined
            @keydown.enter="onLoad"
          ></v-text-field>
        </v-col>
      </v-row>

      <v-data-table
        class="elevation-0 mt-4"
        :headers="field"
        hide-default-footer
        :items="datas"
      >
        <template v-slot:item.harga="{ item }">
          <span>
            {{ formatRupiah(item.harga) }}
          </span>
        </template>

        <template v-slot:item.Status="{ item }">
          <v-chip :color="getStatusColor(item.safety, item.qty).color" dark small>
            {{ getStatusColor(item.safety, item.qty).text }}
          </v-chip>
        </template>

        <template v-slot:item.catatanHTML="{ item }">
          <div v-html="item.catatanHTML"></div>
        </template>

        <template v-slot:item.aksi="{ item }">
          <v-btn class="mr-2" color="blue" icon small @click="onUpdate(item.id)">
            <v-icon small>mdi-pencil</v-icon>
          </v-btn>
          <v-btn color="red" icon small @click="onDelete(item.id)">
            <v-icon small>mdi-delete</v-icon>
          </v-btn>
        </template>
      </v-data-table>
    </v-card>
  </v-container>
</template>

<script>
  const API = 'http://localhost:3002'
  const field = [
    { title: 'Kode', key: 'kode' },
    { title: 'Judul', key: 'judul' },
    { title: 'Kategori', key: 'kategori' },
    { title: 'UPBJJ', key: 'upbjj' },
    { title: 'Rak', key: 'lokasiRak' },
    { title: 'Harga', key: 'harga' },
    { title: 'Stok', key: 'qty' },
    { title: 'Safety', key: 'safety' },
    { title: 'Status', key: 'Status' },
    { title: 'Catatan', key: 'catatanHTML' },
    { title: 'Aksi', key: 'aksi', sortable: false },
  ]
  const defaultItem = {
    kode: '',
    judul: '',
    kategori: '',
    upbjj: '',
    lokasiRak: '',
    harga: 0,
    qty: 0,
    safety: 0,
    catatanHTML: '',
  }
  export default {
    data () {
      return {
        API,
        field,
        dialog: false,
        valid: true,
        editedItem: { ...defaultItem },
        edited: false,
        rules: {
          required: (value) => !!value || 'Wajib diisi.',
          number: (value) => !isNaN(parseFloat(value)) && isFinite(value) || 'Harus berupa angka.',
        },
        // bahanAjar: [
        //   {
        //     Kode: 'BIOL4201',
        //     Judul: 'Biologi Umum (Praktikum)',
        //     Kategori: 'Praktikum',
        //     UPBJJ: 'Surabaya',
        //     Rak: 'R3-B2',
        //     Harga: 'Rp 80.000,00',
        //     Stok: 12,
        //     Safety: 10,
        //     Status: 'Aman',
        //     Catatan: 'Butuh pendingin untuk kit basah',
        //   },
        //   {
        //     Kode: 'FISIP4001',
        //     Judul: 'Dasar-Dasar Sosiologi',
        //     Kategori: 'MK Pilihan',
        //     UPBJJ: 'Makassar',
        //     Rak: 'R2-C1',
        //     Harga: 'Rp 55.000,00',
        //     Stok: 2,
        //     Safety: 8,
        //     Status: 'Menipis',
        //     Catatan: 'Stok menipis, prioritaskan reorder',
        //   },
        //   {
        //     Kode: 'EKMA4115',
        //     Judul: 'Pengantar Akuntansi',
        //     Kategori: 'MK Wajib',
        //     UPBJJ: 'Jakarta',
        //     Rak: 'R1-A4',
        //     Harga: 'Rp 80.000,00',
        //     Stok: 7,
        //     Safety: 15,
        //     Status: 'Menipis',
        //     Catatan: 'Cover baru',
        //   },
        //   {
        //     Kode: 'EKMA4116',
        //     Judul: 'Pengantar Manajemen',
        //     Kategori: 'MK Wajib',
        //     UPBJJ: 'Jakarta',
        //     Rak: 'R1-A3',
        //     Harga: 'Rp 65.000,00',
        //     Stok: 19,
        //     Safety: 20,
        //     Status: 'Menipis',
        //     Catatan: 'Edisi 2024, cetak ulang',
        //   },
        //   {
        //     Kode: 'asdf',
        //     Judul: 'asdf',
        //     Kategori: 'MK Wajib',
        //     UPBJJ: 'Jakarta',
        //     Rak: '1',
        //     Harga: 'Rp 100.000,00',
        //     Stok: 5000,
        //     Safety: 1000,
        //     Status: 'Aman',
        //     Catatan: '',
        //   },
        // ],
        datas: [],
        listUpbjj: [],
        listKategori: [],
        search: '',
        minimumStock: 25,
        timeoutId: null,
      }
    },
    computed: {
      formTitle () {
        return this.edited ? 'Edit Data Stok Bahan Ajar' : 'Tambah Data Stok Bahan Ajar'
      },
      button () {
        return this.edited ? 'Edit' : 'Simpan'
      },
    },
    watch: {
      // search (newVal) {
      //   if (newVal != '' || newVal.length === 0) {
      //     clearTimeout(this.timeoutId)

      //     if (newVal === '') {
      //       this.onLoad()
      //       return
      //     }

      //     this.timeoutId = setTimeout(() => {
      //       this.onLoad()
      //     }, 500)
      //   }
      // },
      'editedItem.kategori' (newKategori) {
        switch (newKategori) {
          case 'Praktikum':
            this.editedItem.lokasiRak = 'R1-PRKT'
            break
          case 'MK Wajib':
            this.editedItem.lokasiRak = 'R1-WAJIB'
            break
          case 'MK Pilihan':
            this.editedItem.lokasiRak = 'R1-PLHN'
            break
          case 'Problem-Based':
            this.editedItem.lokasiRak = 'R1-PRBS'
            break
          default:
            this.editedItem.lokasiRak = ''
        }
      },
      'editedItem.safety' (newSafety) {
        clearTimeout(this.timeoutId)
        this.timeoutId = setTimeout(() => {
          if (newSafety < this.minimumStock) {
            alert('Safety stock yang dimasukkan terlalu rendah!')
          }
        }, 1000)
      },
    },
    mounted () {
      this.onLoad()
      this.onLoadUpbjj()
      this.onLoadKategori()
    },
    methods: {
      resetFields () {
        this.editedItem = { ...defaultItem }
        this.$refs.form.resetValidation()
      },
      closeModal () {
        this.dialog = false
        this.$refs.form.resetValidation()
        this.editedItem = { ...defaultItem }
        this.edited = false
      },
      async onLoad () {
        try {
          await this.$axios.get(`${API}/stok?judul=${this.search}`)
            .then(({ data }) => {
              this.datas = data
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal Load Data Stok')
            })
        } catch (error) {
          console.error('🚀 ~ error:', error)
          alert('Error try catch onLoad()')
        }
      },
      async onSave () {
        if (!this.$refs.form.validate()) {
          alert('Validasi Gagal!')
          return
        }

        const payload = {
          ...this.editedItem,
          harga: Number(this.editedItem.harga),
          qty: Number(this.editedItem.qty),
          safety: Number(this.editedItem.safety),
        }

        try {
          await this.$axios.post(`${API}/stok`, payload)
            .then(() => {
              this.closeModal()
              alert('Data stok berhasil ditambahkan!')
              this.onLoad()
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal menambahkan stok')
            })
        } catch (error) {
          console.log("🚀 ~ error:", error)
          alert('Gagal menambahkan stok')
        }
      },
      async onUpdate (id) {
        try {
          this.dialog = true
          this.edited = true
          await this.$axios.get(`${API}/stok/${id}`)
            .then(({ data }) => {
              this.editedItem = data
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal menambahkan stok')
            })
        } catch (error) {
          console.error("Gagal memperbarui stok:", error)
          alert('Gagal memperbarui stok.')
        }
      },
      async onEdit () {
        console.log("🚀 ~ onEdit masukkk woii")
        if (!this.$refs.form.validate()) {
          alert('Validasi Gagal!')
          return
        }

        const payload = {
          ...this.editedItem,
          harga: Number(this.editedItem.harga),
          qty: Number(this.editedItem.qty),
          safety: Number(this.editedItem.safety),
        }
        console.log("🚀 ~ onEdit payload:", payload)

        try {
          await this.$axios.put(`${API}/stok/${this.editedItem.id}`, payload)
            .then(() => {
              this.closeModal()
              alert('Data stok berhasil diperbarui!')
              this.onLoad()
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal memperbaharui stok')
            })
        } catch (error) {
          console.error("Gagal memperbarui stok:", error)
          alert('Gagal memperbarui stok.')
        }
      },
      async onDelete (id) {
        try {
          if (!confirm('Yakin Ingin Menghapus?')) return
          await this.$axios.delete(`${API}/stok/${id}`)
            .then(() => {
              alert('Data stok berhasil dihapus!')
              this.onLoad()
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal Load Data Stok')
            })
        } catch (error) {
          console.error('🚀 ~ error:', error)
          alert('Error try catch onLoad()')
        }
      },
      async onLoadUpbjj () {
        try {
          await this.$axios.get(`${API}/upbjjList`)
            .then(({ data }) => {
              this.listUpbjj = data.map(item => item.nama)
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal Load Data upbjj')
            })
        } catch (error) {
          console.error('🚀 ~ error:', error)
          alert('Error try catch onLoad()')
        }
      },
      async onLoadKategori () {
        try {
          await this.$axios.get(`${API}/kategoriList`)
            .then(({ data }) => {
              this.listKategori = data.map(item => item.nama)
            })
            .catch((e) => {
              console.error('🚀 ~ e:', e)
              alert('Gagal Load Data kategori')
            })
        } catch (error) {
          console.error('🚀 ~ error:', error)
          alert('Error try catch onLoad()')
        }
      },
      getStatusColor (safety, qty) {
        if (qty >= safety) {
          return { color: 'success', text: 'Aman' }
        } else if (qty < safety && qty > 0) {
          return { color: 'warning', text: 'Menipis' }
        } else {
          return { color: 'danger', text: 'Habis' }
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
.v-data-table >>> th {
  background-color: #2196f3 !important;
  color: white !important;
  font-weight: bold;
}
</style>