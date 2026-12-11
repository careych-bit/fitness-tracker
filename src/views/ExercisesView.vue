<script setup>
import { computed, onMounted, ref } from 'vue'
import { storeToRefs } from 'pinia'

import { useExerciseStore } from '../stores/exerciseStore'

const exerciseStore = useExerciseStore()
const { exercises, isLoading, errorMessage } = storeToRefs(exerciseStore)

const selectedCategory = ref('All')
const searchQuery = ref('')

const categories = ['All', 'Chest', 'Back', 'Legs', 'Shoulders', 'Arms', 'Core', 'Cardio']

const filteredExercises = computed(() => {
  return exercises.value.filter((exercise) => {
    const matchesCategory =
      selectedCategory.value === 'All' || exercise.category === selectedCategory.value

    const matchesSearch =
      exercise.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      exercise.muscleGroup.toLowerCase().includes(searchQuery.value.toLowerCase())

    return matchesCategory && matchesSearch
  })
})

onMounted(() => {
  exerciseStore.fetchExercises()
})

const getCatColor = (cat) => {
  return cat === "Arms"? "rgba(204, 121, 167, 1)" :
        cat === "Legs"? "rgba(213, 94, 0, 1)" :
        cat === "Chest"? "rgba(0, 114, 178, 1)" :
        cat === "Back"? "rgba(240, 228, 66, 1)" :
        cat === "Shoulders"? "rgba(0, 158, 115, 1)" :
        cat === "Core"? "rgba(86, 180, 233, 1)" :
        cat === "Cardio"? "rgba(230, 159, 0, 1)" : "rgb(0,0,0)"
}

</script>

<template>
  <main class="exercise-library">
    <div class="exercise-container">
      <header class="page-header">
        <h1>Exercise Library</h1>
        <p>Browse exercises by category and muscle group.</p>
      </header>

      <section class="exercise-filters">
        <label for="search">Search:</label>

        <input id="search" v-model="searchQuery" type="text" placeholder="Search exercises..." />

        <label for="category">Filter by category:</label>

        <select id="category" v-model="selectedCategory">
          <option v-for="category in categories" :key="category" :value="category">
            {{ category }}
          </option>
        </select>
      </section>

      <p v-if="isLoading" class="exercise-status">Loading exercises...</p>

      <p v-else-if="errorMessage" class="exercise-status">
        {{ errorMessage }}
      </p>

      <p v-else-if="filteredExercises.length === 0" class="no-results">
        No exercises match your search.
      </p>

      <section v-else class="exercise-grid">
        <article v-for="exercise in filteredExercises" :key="exercise.id" class="exercise-card">
          <h2>{{ exercise.name }}</h2>
          <p class="exercise-category" :style="{backgroundColor: getCatColor(exercise.category)}">
            {{ exercise.category }}
          </p>
          <p>
            <strong>Muscle Group:</strong>
            {{ exercise.muscleGroup }}
          </p>
          <p>{{ exercise.description }}</p>
        </article>
      </section>
    </div>
  </main>
</template>

<style scoped>
.exercise-library {
  /* max-width: 1200px; */
  margin: 0 auto;
  padding: 2rem 1rem;

  min-height: 100vh;
  padding: 40px 24px;
  background: #f5f7f6;
  color: #26352e;
  font-family: Arial, sans-serif;
}

.exercise-container {
  max-width: 1100px;
  margin: 0 auto;
}

.page-header {
  margin-bottom: 2rem;
  color: #263d32;
}

.page-header h1 {
  margin-bottom: 0.5rem;
  font-size: 32px;
  color: #263d32;
}

.page-header p {
  font-size: 16px;
  font-weight: bold;
  color: #66756c;
}

.exercise-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  align-items: center;
  margin-bottom: 2rem;
}

.exercise-filters input,
.exercise-filters select {
  padding: 0.65rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  font: inherit;
}

.exercise-filters label {
  font-weight: bold;
}

.exercise-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.exercise-card {
  padding: 1.25rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: white;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04);
}

.exercise-card h2 {
  margin-top: 0;
  margin-bottom: 0.5rem;
}

.exercise-card > :last-child  {
  color: #66756c;
}

.exercise-category {
  display: inline-block;
  margin: 0 0 0.75rem;
  padding: 0.25rem 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.875rem;
  font-weight: 600;
  color: white;
}

.no-results {
  margin-top: 2rem;
}

@media (max-width: 900px) {
  .exercise-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .exercise-grid {
    grid-template-columns: 1fr;
  }

  .exercise-filters {
    flex-direction: column;
    align-items: stretch;
  }
}
</style>
