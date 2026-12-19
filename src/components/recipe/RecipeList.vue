<template>
  <div class="recipe__list-recipe row row-cols-1 row-cols-sm-2 row-cols-lg-4 g-3" style="padding-top: 12px; padding-bottom: 12px">
    <div class="col" v-for="recipe in recipes" :key="recipe.id">
      <div class="card h-100">
        <img :src="recipe.imageLink" class="card-img-top" :alt="recipe.name" height="240" style="object-fit: cover" />
        <div class="card-body d-flex flex-column" style="color: #0a0a0a">
          <p class="mb-0">{{ recipe.category }}</p>
          <h4 class="fs-5 mb-0">{{ recipe.name }}</h4>
          <RouterLink :to="`/recipe/${recipe.id}`" class="btn rounded-pill login w-100 mt-auto mb-3">Detail</RouterLink>
          <p class="mb-0">Recipe By {{ recipe.username }}</p>
        </div>
        <button
          type="button"
          class="btn btn-link position-absolute bg-light px-2 py-1 rounded-circle top-0 end-0 m-4 like-icon border-0"
          :class="isFavorite(recipe.id) ? 'text-danger' : 'text-secondary'"
          :aria-label="isFavorite(recipe.id) ? 'Remove from favorites' : 'Add to favorites'"
          :disabled="pendingId === recipe.id"
          @click="toggleFavorite(recipe)"
        >
          <i :class="[isFavorite(recipe.id) ? 'fas' : 'far', 'fa-heart']"></i>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { useStore } from 'vuex';

defineProps({
  recipes: Array
});

const store = useStore();
const router = useRouter();
const pendingId = ref(null);

function isFavorite(recipeId) {
  return Boolean(store.state.auth.userLogin.favorites?.[recipeId]);
}

async function toggleFavorite(recipe) {
  if (!store.state.auth.token) {
    router.push('/login');
    return;
  }

  pendingId.value = recipe.id;
  try {
    await store.dispatch('auth/toggleFavorite', recipe.id);
  } catch (error) {
    console.error(error);
  } finally {
    pendingId.value = null;
  }
}
</script>
