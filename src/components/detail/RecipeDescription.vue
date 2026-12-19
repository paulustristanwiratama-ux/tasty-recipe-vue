<template>
  <div v-if="recipeDetail.name" class="my-2 p-4 d-flex flex-column-reverse flex-lg-row justify-content-between border border-secondary-subtle rounded">
    <div class="pe-lg-4">
      <h2>{{ recipeDetail.name }}</h2>
      <p>{{ recipeDetail.description }}</p>

      <div class="d-flex d-lg-none flex-column justify-content-between border border-primary rounded bg-color-detail">
        <div class="w-75 my-3 pb-3 mx-auto pe-lg-4 ps-lg-3 border-bottom border-primary">
          <p class="my-0">Preptime</p>
          <p class="my-0">{{ recipeDetail.prepTime }} Mins</p>
        </div>
        <div class="w-75 px-lg-4 pb-3 mx-auto border-bottom border-primary">
          <p class="my-0">Cooktime</p>
          <p class="my-0">{{ recipeDetail.cookTime }} Mins</p>
        </div>
        <div class="w-75 my-3 mx-auto ps-lg-4 pe-3">
          <p class="my-0">Total</p>
          <p class="my-0">{{ recipeDetail.totalTime }} Mins</p>
        </div>
      </div>

      <div class="d-none d-lg-flex flex-lg-row justify-content-between border border-primary rounded bg-color-detail">
        <div class="w-75 my-3 pb-3 mx-auto pe-lg-4 ps-lg-3 border-end border-primary">
          <p class="my-0">Preptime</p>
          <p class="my-0">{{ recipeDetail.prepTime }} Mins</p>
        </div>
        <div class="w-75 my-3 px-lg-4 mx-auto border-end border-primary">
          <p class="my-0">Cooktime</p>
          <p class="my-0">{{ recipeDetail.cookTime }} Mins</p>
        </div>
        <div class="w-75 my-3 mx-auto ps-lg-4 pe-3">
          <p class="my-0">Total</p>
          <p class="my-0">{{ recipeDetail.totalTime }} Mins</p>
        </div>
      </div>
      <p class="my-3">Recipe By {{ recipeDetail.username }}</p>
      <button
        type="button"
        class="btn fav-btn px-3 py-2 rounded-pill"
        :disabled="saving"
        @click="toggleFavorite"
      >
        <i :class="[isFavorite ? 'fas' : 'far', 'fa-heart', 'pe-2']"></i>
        {{ isFavorite ? 'Remove From Favorite' : 'Add To Favorite' }}
      </button>
      <p v-if="errorMessage" class="text-danger mt-2 mb-0" role="alert">{{ errorMessage }}</p>
    </div>
    <div class="ps-lg-4" style="min-width: 0">
      <img :src="recipeDetail.imageLink" :alt="recipeDetail.name" class="recipe__detail-img rounded mx-auto d-block" />
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from "vue"
import { useRoute } from "vue-router"
import { useStore } from "vuex"

const store = useStore()
const route = useRoute()
const recipeDetail = computed(() => store.state.recipe.recipeDetail)
const recipeId = computed(() => route.params.id)
const isFavorite = computed(() => Boolean(store.state.auth.userLogin.favorites?.[recipeId.value]))
const saving = ref(false)
const errorMessage = ref("")

async function toggleFavorite() {
  errorMessage.value = ""
  saving.value = true
  try {
    await store.dispatch("auth/toggleFavorite", recipeId.value)
  } catch (error) {
    errorMessage.value = error.message
  } finally {
    saving.value = false
  }
}
</script>
