<template>
  <v-container v-if="product">
    <v-btn to="/" icon="mdi-arrow-left" class="mb-4" />
    <v-row>
      <v-col cols="12" md="6">
        <v-img :src="product.image" aspect-ratio="1" />
      </v-col>
      <v-col cols="12" md="6">
        <h1 class="text-h4">{{ product.title }}</h1>
        <p class="text-h5 font-weight-bold">${{ product.price }}</p>
        <v-rating
          :model-value="product.rating.rate"
          readonly
          color="amber"
          class="mb-4"
        />
        <p>{{ product.description }}</p>
        <v-chip class="me-2" color="primary">{{ product.category }}</v-chip>
        <p><strong>Оценок:</strong> {{ product.rating.count }}</p>
      </v-col>
    </v-row>
  </v-container>
  <v-container v-else>
    <v-alert type="error">Товар не найден</v-alert>
  </v-container>
</template>

<script setup>
const route = useRoute()
const id = route.params.id

const { data: product } = await useAsyncData(`product-${id}`, () =>
  $fetch(`https://fakestoreapi.com/products/${id}`)
)
</script>