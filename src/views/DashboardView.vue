<script setup>
import { ref, watch } from 'vue'
import { storeToRefs } from 'pinia'

import { useAuthStore } from '@/stores/authStore'
import { useGoalStore } from '@/stores/goalStore'


// import workouts and firebase
import { db } from "@/firebase"
import LineGraph from "./LineGraph.vue"
import PieChart from "./PieChart.vue"

import {
  collection,
  getDocs,
  query,
  where,
} from 'firebase/firestore'



const authStore = useAuthStore();
const goalStore = useGoalStore();

const { goals } = storeToRefs(goalStore);
const { user: currentUser } = storeToRefs(authStore)

const selectedGoal = ref(null)
const currDate = new Date()
const selectedWeek = ref({
  startOfWeek: new Date(currDate.setDate(currDate.getDate() - currDate.getDay())),
  endOfWeek: new Date(currDate.setDate(currDate.getDate() + (6 - currDate.getDay())))
})
const selectedMonth = ref({
  Month: new Date(),
})
const timeFrame = ref(0)

const errorMessage = ref('')
const isLoading = ref(false)
const workoutFullData = ref([])

const prevMonth = () => {
  const prevDate = new Date(selectedMonth.value.Month.setMonth(selectedMonth.value.Month.getMonth() - 1))
  return selectedMonth.value = {
    Month: prevDate
  }
}

const nextMonth = () => {
  const nextDate = new Date(selectedMonth.value.Month.setMonth(selectedMonth.value.Month.getMonth() + 1))
  return selectedMonth.value = {
    Month: nextDate
  }
}

const prevWeek = () => {
  const start = selectedWeek.value.startOfWeek.getDate() - 7
  const end = selectedWeek.value.endOfWeek.getDate() - 7
  
  const startDate = new Date(selectedWeek.value.startOfWeek.setDate(start))
  const endDate = new Date(selectedWeek.value.endOfWeek.setDate(end))
  return selectedWeek.value = {
    startOfWeek: startDate,
    endOfWeek: endDate
  }
}

const nextWeek = () => {
  const start = selectedWeek.value.startOfWeek.getDate() + 7
  const end = selectedWeek.value.endOfWeek.getDate() + 7
  
  const startDate = new Date(selectedWeek.value.startOfWeek.setDate(start))
  const endDate = new Date(selectedWeek.value.endOfWeek.setDate(end))
  return selectedWeek.value = {
    startOfWeek: startDate,
    endOfWeek: endDate
  }
}

async function loadWorkouts() {
    if (!currentUser.value) {
        return
    }

    isLoading.value = true
    errorMessage.value = ''

    try{
        const workoutsQ = query(collection(db, 'workouts'), where('User_ID', '==', currentUser.value.uid))
        const workoutSnap = await getDocs(workoutsQ)


        if (workoutSnap.length == 0){
            console.log("No workouts")
            errorMessage.value = 'You don\'t have any workouts yet'
            return
        }

        workoutSnap.forEach((doc) => {
            const workoutData = doc.data()
            workoutFullData.value.push({
                Workout_ID: doc.id,
                User_ID: workoutData.User_ID,
                Name: workoutData.Workout_name,
                Date: workoutData.Date,
                Duration: workoutData.Duration,
                Start_time: workoutData.Start_time,
                Completion: workoutData.Completion,
                Completed_At: workoutData.Completed_At || null,
                Notes: workoutData.Notes,
                Exercises: workoutData.Exercises

            })
        })  
    }
    catch(error){
        console.error(error)
        errorMessage.value = 'Unable to load workouts. Please try again.'
    }
    finally {
        isLoading.value = false
    }
}

watch(
  currentUser,
  async (user) => {
    if (user) {
      loadWorkouts()
      await goalStore.fetchGoals()
    } 
    else {
      workoutFullData.value = []
      goalStore.clearGoals()
      
    }
  },
    { immediate: true }
)

</script>


<template>
  <main class="dashboard-page">
    <div class="dashboard-container">
      <header class="page-header">
        <h1>Dashboard</h1>
      </header>
      <section class="stats-section">
        <div class="stats-grid">
          <div class="g-stats-input-card">
            <div class="goal-stats-card-header">
              <h2>Overview Statisitics</h2>
            </div> 

            <label for="TimeFrame">Pick a time frame: </label>
            <input type="radio" name="TimeFrame" :value=1 v-model="timeFrame">Weeks</input>
            <input type="radio" name="TimeFrame" :value=2 v-model="timeFrame">Months</input>
            <input type="radio" name="TimeFrame" :value=3 v-model="timeFrame">Goals</input>

            <div v-if="timeFrame == 3" class="goal-dropdown-button">
              <label for="selectGoal">Select a goal: </label>
                <select id="selectGoal" v-model="selectedGoal">
                  <option v-if="goals.length !== 0" v-for="goal in goals" :key="goal.id" :value="goal"> 
                    {{ goal.Target }} workouts, from {{ goal.Start_Date }} to {{ goal.Target_Date }}
                  </option>
                  <option v-else :value="null">
                    No goals to select from
                  </option>
                </select>    
            </div>  
            
            <div v-if="timeFrame == 1" class="weekPicker">
              <label for="week">Select a week: </label>
              <input type="button" @click="prevWeek" value="<">
              <p>Week of {{ selectedWeek.startOfWeek.getMonth() }} {{ selectedWeek.startOfWeek.getDate() }}
                to {{ selectedWeek.endOfWeek.getMonth() }} {{ selectedWeek.endOfWeek.getDate() }}</p>
              <input type="button" @click="nextWeek" value=">">
            </div>

            <div v-if="timeFrame == 2" class="monthPicker">
              <label for="month">Select a month: </label>
              <input type="button" @click="prevMonth" id="month" name="month" value="<">
              <p>{{ selectedMonth.Month.toLocaleString("default", {month: "short"}) }} {{ selectedMonth.Month.getFullYear() }}</p>
              <input type="button" @click="nextMonth" id="month" name="month" value=">">
            </div>
            
          </div>
          <article class="g-stats-output-card">
            <div class="goal-stats-card-graph">
              <PieChart v-if="timeFrame !== 0" :data="workoutFullData" :goal="selectedGoal" :timeFrame="timeFrame" :week="selectedWeek" :month="selectedMonth" ></PieChart>
            </div>
          </article>

          <div class="reg-stats-input-card">
            <div class="reg-stats-header">
              <h2>Progress Statistics</h2>
            </div>
          </div>
          <article class="reg-stats-output-card">AHHHHH</article>
        </div>
      </section>
    </div>
  </main>
</template>

<style scoped>
.dashboard-page {
  min-height: 100vh;
  padding: 40px 12px;
  background: #f5f7f6;
  color: #26352e;
  font-family: Arial, sans-serif;
}

.dashboard-container {
  max-width: 1100px;
  margin: 0 auto;
}

.page-header {
  margin-bottom: 30px;
}

.page-header h1 {
  font-size: 32px;
  color: #263d32;
  margin-bottom: 8px;
}

.dashboard-page h2 {
  font-size: 21px;
  margin-bottom: 20px;
}

.stats-section {
  margin-top: 30px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.g-stats-input-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04);
}

.reg-stats-input-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04);
}

.g-stats-output-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04); 
}

.reg-stats-output-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04); 
}

.goal-stats-card-header{
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

.reg-stats-header {
 display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

</style>
