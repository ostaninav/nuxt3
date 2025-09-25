<template>
  <v-container>
    <h1 class="text-h4 mb-4">Каталог товаров</h1>
    <v-row>
      <v-col
        v-for="product in products"
        :key="product.id"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <v-card @click="goToProduct(product.id)" class="cursor-pointer">
          <v-img :src="product.image" height="200px" cover />
          <v-card-title>{{ product.title }}</v-card-title>
          <v-card-text>
            <strong>${{ product.price }}</strong>
            <v-rating
              :model-value="product.rating.rate"
              readonly
              size="small"
              class="mt-1"
            />
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
const { data: products } = await useAsyncData('products', () =>
  $fetch('https://fakestoreapi.com/products')
)

const router = useRouter()
const goToProduct = (id) => {
  router.push(`/product/${id}`)
}
</script>

<style scoped>
.cursor-pointer {
  cursor: pointer;
}
</style>