<template>
  <section class="card" aria-labelledby="favorite-title">
    <div class="card-header bg-white py-3">
      <h1 id="favorite-title" class="h4 mb-1">Favorite Recipes</h1>
      <p class="text-muted mb-0">Recipes you love will appear here.</p>
    </div>
    <div class="card-body">
      <RecipeList v-if="recipes.length" :recipes="recipes" />
      <p v-else class="mb-0">No favorite recipes yet.</p>
    </div>
  </section>
</template>

<script setup>
import { computed, onMounted } from 'vue';
import { useStore } from 'vuex';
import RecipeList from '../recipe/RecipeList.vue';

const store = useStore();

const recipes = computed(() => {
  const favorites = store.state.auth.userLogin.favorites || {};
  return store.state.recipe.recipes.filter((recipe) => favorites[recipe.id]);
});

onMounted(() => {
  store.dispatch('recipe/getRecipeData');
});
</script>
