<template>
  <v-container class="fill-height" fluid>
    <v-row align="center" class="text-center" justify="center">
      <v-col cols="12">
        <h1 class="display-1 font-weight-regular mb-2 text-h4">
          Sistem Informasi Stok & Tracking Bahan Ajar
        </h1>
        <p class="subtitle-1 grey--text text-subtitle-1">
          Universitas Terbuka
        </p>
      </v-col>

      <v-col cols="12" lg="4" md="6" sm="8">
        <v-row justify="center">
          <v-col cols="12" md="6">
            <v-card
              class="mx-auto pa-4"
              elevation="3"
              height="100%"
              hover
              outlined
            >
              <v-card-title class="justify-center text-h6 primary--text">
                Manajemen Stok
              </v-card-title>
              <v-card-text
                class="text-center text-body-2 grey--text text--darken-1"
              >
                Lihat, tambah, edit, dan kelola stok bahan ajar.
              </v-card-text>
              <v-card-actions class="justify-center">
                <v-btn color="primary" text to="/stock-management"> Selengkapnya </v-btn>
              </v-card-actions>
            </v-card>
          </v-col>

          <v-col cols="12" md="6">
            <v-card
              class="mx-auto pa-4"
              elevation="3"
              height="100%"
              hover
              outlined
            >
              <v-card-title class="justify-center text-h6 success--text">
                Tracking DO
              </v-card-title>
              <v-card-text
                class="text-center text-body-2 grey--text text--darken-1"
              >
                Lacak status pengiriman (Delivery Order) bahan ajar.
              </v-card-text>
              <v-card-actions class="justify-center">
                <v-btn color="success" text to="/tracking-do"> Lacak Sekarang </v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup></script>

<style scoped></style>