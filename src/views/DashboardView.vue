<script setup>
import { ref, watch, computed } from 'vue'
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
const errorMessage = ref('')
const isLoading = ref(false)
const workoutFullData = ref([])

const selectedGoal = ref(null)
const currDate = new Date()
// source: https://stackoverflow.com/questions/5210376/how-to-get-first-and-last-day-of-the-current-week-in-javascript
const selectedWeek = ref({
  startOfWeek: new Date(currDate.setDate(currDate.getDate() - currDate.getDay())),
  endOfWeek: new Date(currDate.setDate(currDate.getDate() + (6 - currDate.getDay())))
})
const selectedMonth = ref(new Date)
const timeFrame = ref(0)

const selectedGoalP = ref(null)
const selectedWeekP = ref({
  startOfWeek: new Date(currDate.setDate(currDate.getDate() - currDate.getDay())),
  endOfWeek: new Date(currDate.setDate(currDate.getDate() + (6 - currDate.getDay())))
})
const selectedMonthP = ref(new Date())
const timeFrameP = ref(0)

const Weekexercises = ref(new Set())
const Goalexercises = ref(new Set())
const selectedExercise = ref(null)

const possibleWeekExercises = ((startTime, endTime) => {
  if(workoutFullData === null){
    return
  }

  const exSet = new Set()
  
  for(const d of workoutFullData.value){
    if(d.Completed_At !== null){
      if(d.Completed_At.toDate().setHours(0,0,0,0) >= startTime.setHours(0,0,0,0) && d.Completed_At.toDate().setHours(0,0,0,0) <= endTime.setHours(0,0,0,0)){
        for(const ex of d.Exercises){
          exSet.add(JSON.stringify({Name: ex.Name, ID: ex.Exercise_ID}))
        }
      }    
    }
  }

    const exercises = new Set()
  for(const str of exSet){
    exercises.add(JSON.parse(str))
  }
  return exercises
})

const possibleGoalExercises = ((startTime, endTime) => {
  if(workoutFullData === null){
    return
  }

  const exSet = new Set()
  
  for(const d of workoutFullData.value){
    if(d.Completed_At !== null){
      if(d.Completed_At.toDate().setHours(0,0,0,0) >= new Date(startTime.Start_Date + "T00:00:00") && d.Completed_At.toDate().setHours(0,0,0,0) <= new Date(endTime.Target_Date + "T00:00:00")){
        for(const ex of d.Exercises){
          exSet.add(JSON.stringify({Name: ex.Name, ID: ex.Exercise_ID}))
        }
      }    
    }
  }

  const exercises = new Set()
  for(const str of exSet){
    exercises.add(JSON.parse(str))
  }
  return exercises
})

const prevMonth = (date) => {
  return new Date(date.setMonth(date.getMonth() - 1))
}

const nextMonth = (date) => {
  return new Date(date.setMonth(date.getMonth() + 1))
}

const prevWeek = (date) => {
  const start = date.startOfWeek.getDate() - 7
  const end = date.endOfWeek.getDate() - 7
  
  const startDate = new Date(date.startOfWeek.setDate(start))
  const endDate = new Date(date.endOfWeek.setDate(end))
  return {
    startOfWeek: startDate,
    endOfWeek: endDate
  }
}

const nextWeek = (date) => {
  const start = date.startOfWeek.getDate() + 7
  const end = date.endOfWeek.getDate() + 7
  
  const startDate = new Date(date.startOfWeek.setDate(start))
  const endDate = new Date(date.endOfWeek.setDate(end))
  return {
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


        if (workoutSnap.length === 0){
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
          <!-- <div class="g-stats-input-card">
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
              <input type="button" @click="selectedWeek = prevWeek(selectedWeek)" value="<">
              <p>Week of {{ selectedWeek.startOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeek.startOfWeek.getDate() }}
                to {{ selectedWeek.endOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeek.endOfWeek.getDate() }}</p>
              <input type="button" @click="selectedWeek = nextWeek(selectedWeek)" value=">">
            </div>

            <div v-if="timeFrame == 2" class="monthPicker">
              <label for="month">Select a month: </label>
              <input type="button" @click="selectedMonth = prevMonth(selectedMonth)" id="monthButton" name="month" value="<">
              <p>{{ selectedMonth.toLocaleString("default", {month: "short"}) }} {{ selectedMonth.getFullYear() }}</p>
              <input type="button" @click="selectedMonth = nextMonth(selectedMonth)" id="month" name="month" value=">">
            </div>
          </div> -->

          <article class="g-stats-output-card">
            <div class="goal-stats-card-graph">
              <PieChart v-if="timeFrame !== 0" :data="workoutFullData" :goal="selectedGoal" :timeFrame="timeFrame" :week="selectedWeek" :month="selectedMonth" ></PieChart>
            </div>
          </article> 

          <div class="reg-stats-input-card">
            <div class="reg-stats-header">
              <h2>Progress Statistics</h2>
            </div>
            <div>
              <label for="TimeFrameP">Pick a time frame: </label>
              <input type="radio" name="TimeFrameP" :value=1 v-model="timeFrameP">Weeks</input>
              <input type="radio" name="TimeFrameP" :value=2 v-model="timeFrameP">Months</input>
              <input type="radio" name="TimeFrameP" :value=3 v-model="timeFrameP">Goals</input>

              <div v-if="timeFrameP == 3" class="goal-dropdown-button">
                <label for="selectGoal">Select a goal: </label>
                  <select id="selectGoal" v-model="selectedGoalP" @change="Goalexercises = possibleGoalExercises(selectedGoalP, selectedGoalP)">
                    <option v-if="goals.length !== 0" v-for="goal in goals" :key="goal.id" :value="goal"> 
                      {{ goal.Target }} workouts, from {{ goal.Start_Date }} to {{ goal.Target_Date }}
                    </option>
                    <option v-else :value="null">
                      No goals to select from
                    </option>
                  </select>    
              </div>  
            
              <div v-if="timeFrameP == 1" class="weekPicker">
                <label for="week">Select a week: </label>
                <input type="button" @click="selectedWeekP = prevWeek(selectedWeekP); Weekexercises = possibleWeekExercises(selectedWeekP.startOfWeek, selectedWeekP.endOfWeek)" value="<">
                <p>Week of {{ selectedWeekP.startOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeekP.startOfWeek.getDate() }}
                  to {{ selectedWeekP.endOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeekP.endOfWeek.getDate() }}</p>
                <input type="button" @click="selectedWeekP = nextWeek(selectedWeekP); Weekexercises = possibleWeekExercises(selectedWeekP.startOfWeek, selectedWeekP.endOfWeek)" value=">">
              </div>
              
              <!-- <div v-if="timeFrameP == 2" class="monthPicker">
                <label for="month">Select a month: </label>
                <input type="button" @click="selectedMonthP = prevMonth(selectedMonthP)" id="monthButton" name="month" value="<">
                <p>{{ selectedMonthP.toLocaleString("default", {month: "short"}) }} {{ selectedMonthP.getFullYear() }}</p>
                <input type="button" @click="selectedMonthP = nextMonth(selectedMonthP)" id="month" name="month" value=">">
              </div> -->

              <div v-if="timeFrameP !== 0" class="exerciseDropDown">
                <label for="exercisesDropdown" > Pick an exercise: </label>
                  <select v-if="timeFrameP === 1" id="exerciseDropDown" v-model="selectedExercise">
                    <option v-if="Weekexercises.size !== 0" v-for="ex in Weekexercises" :id="ex.ID" :value="ex">
                      {{ ex.Name }}
                    </option>
                    <option v-else :value="null">No exercises completed within this time frame.</option>
                  </select>

                  <select v-if="timeFrameP === 3" id="exerciseDropDown" v-model="selectedExercise">
                    <option v-if="Goalexercises.size !== 0" v-for="ex in Goalexercises" :id="ex.ID" :value="ex">
                      {{ ex.Name }}
                    </option>
                    <option v-else :value="null">No exercises completed within this time frame.</option>
                  </select>
              </div>
              
            </div>
          </div>

          <article class="reg-stats-output-card">
            <div class="LineGraphChart">
              <LineGraph :data="workoutFullData" :goal="selectedGoalP" :timeFrame="timeFrameP" :week="selectedWeekP" :month="selectedMonthP" :exercise="selectedExercise"></LineGraph>
            </div>
          </article>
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
