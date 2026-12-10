<script setup>
import { ref, watch, watchEffect } from 'vue'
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

// Overview (Pie) chart variables, 
const currDate = new Date()
const startWeek =  new Date(currDate.setDate(currDate.getDate() - currDate.getDay()))
const endWeek = new Date(currDate.setDate(currDate.getDate() + (6 - currDate.getDay())))

const selectedGoal = ref(null)
// source: https://stackoverflow.com/questions/5210376/how-to-get-first-and-last-day-of-the-current-week-in-javascript
const selectedWeek = ref({
  startOfWeek: startWeek,
  endOfWeek: endWeek
})
const selectedMonth = ref(new Date)
const timeFrame = ref(0)

// Progress (Line) graph variables,
const selectedGoalP = ref(null)
const selectedWeekP = ref({
  startOfWeek: startWeek,
  endOfWeek: endWeek
})
const selectedMonthP = ref(new Date())
const timeFrameP = ref(0)

const Goalexercises = ref(new Set())
const selectedExercise = ref(null)
const WeekexercisesP = ref(new Set())

function possibleWeekExercises (startTime, endTime) {
  if(workoutFullData === null){
    return
  }

  const exSet = new Set()
  
  for(const d of workoutFullData.value){
    if(d.Completion){
      if(d.Completed_At.toDate().setHours(0,0,0,0) >= startTime.setHours(0,0,0,0) && d.Completed_At.toDate().setHours(0,0,0,0) <= endTime.setHours(0,0,0,0)){
        for(const ex of d.Exercises){
          exSet.add(JSON.stringify({Name: ex.Name, ID: ex.Exercise_ID, Type: ex.Type}))
        }
      }    
    }
  }

  const exercises = new Set()
  for(const str of exSet){
    exercises.add(JSON.parse(str))
  }
  return exercises
}

const possibleGoalExercises = ((startTime, endTime) => {
  if(workoutFullData === null){
    return
  }

  const exSet = new Set()
  
  for(const d of workoutFullData.value){
    if(d.Completed_At !== null){
      if(d.Completed_At.toDate().setHours(0,0,0,0) >= new Date(startTime.Start_Date + "T00:00:00") && d.Completed_At.toDate().setHours(0,0,0,0) <= new Date(endTime.Target_Date + "T00:00:00")){
        for(const ex of d.Exercises){
          exSet.add(JSON.stringify({Name: ex.Name, ID: ex.Exercise_ID, Type: ex.Type}))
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
          <div class="overview-group">
            <div class="o-stats-input-card">
              <div class="o-stats-card-header">
                <h2>Overview Statisitics</h2>
              </div> 

              <div class="timeFrame-picker">
                <label class="timeFrame-label" for="TimeFrame">Pick a time frame: </label>
                <div class="timeFrame-input">
                  <input type="radio" name="TimeFrame" :value=1 v-model="timeFrame">Weeks</input>
                  <input type="radio" name="TimeFrame" :value=2 v-model="timeFrame">Months</input>
                  <input type="radio" name="TimeFrame" :value=3 v-model="timeFrame">Goals</input>
                </div>
              </div>

              <div v-if="timeFrame == 3" class="goal-dropdown">
                <label class="glabel-dropdown" for="selectGoal">Select a goal: </label>
                  <select class="goal-dropdown-button" id="selectGoal" v-model="selectedGoal">
                    <option v-if="goals.length !== 0" v-for="goal in goals" :key="goal.id" :value="goal"> 
                      {{ goal.Target }} workout(s), from {{ goal.Start_Date.slice(5)}} to {{ goal.Target_Date.slice(5) }}, {{ goal.Target_Date.slice(0, -6) }}
                    </option>
                    <option v-else :value="null">
                      No goals to select from
                    </option>
                  </select>    
              </div>  
            
              <div v-if="timeFrame == 1" class="weekPicker">
                <label class="week-label" for="week">Select a week: </label>
                <div class="week-button">
                  <input type="button" @click="selectedWeek = prevWeek(selectedWeek)" value="<">
                  <p>{{ selectedWeek.startOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeek.startOfWeek.getDate() }}
                    to {{ selectedWeek.endOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeek.endOfWeek.getDate() }}</p>
                  <input type="button" @click="selectedWeek = nextWeek(selectedWeek)" value=">">
                </div>
              </div>

              <div v-if="timeFrame == 2" class="monthPicker">
                <label class="month-label" for="month">Select a month: </label>
                <input type="button" @click="selectedMonth = prevMonth(selectedMonth)" id="monthButton" name="month" value="<">
                <p>{{ selectedMonth.toLocaleString("default", {month: "short"}) }} {{ selectedMonth.getFullYear() }}</p>
                <input type="button" @click="selectedMonth = nextMonth(selectedMonth)" id="month" name="month" value=">">
              </div>
            </div>

            <article class="o-stats-output-card">
                <div class="stats-will-appear" v-if="timeFrame === 0">
                  <p>Stats will appear here.</p>
                </div>
              <div class="goal-stats-card-graph">
                <PieChart v-if="timeFrame !== 0" :data="workoutFullData" :goal="selectedGoal" :timeFrame="timeFrame" :week="selectedWeek" :month="selectedMonth" ></PieChart>
              </div>
            </article> 
          </div>

          <div class="progress-group">
            <div class="pro-stats-input-card">
              <div class="pro-stats-header">
                <h2>Progress Statistics</h2>
              </div>
              <div class="timeFrame-picker">
                  <label class="timeFrame-label" for="TimeFrameP">Pick a time frame: </label>
                <div class="timeFrame-input">
                  <input type="radio" name="TimeFrameP" @click="WeekexercisesP = possibleWeekExercises(startWeek, endWeek)" :value=1 v-model="timeFrameP">Weeks</input>
                  <input type="radio" name="TimeFrameP" :value=3 v-model="timeFrameP">Goals</input>
                </div>
              </div>

                <div v-if="timeFrameP == 3" class="goal-dropdown">
                  <label class="glabel-dropdown" for="selectGoal">Select a goal: </label>
                    <select class="goal-dropdown-button" id="selectGoal" v-model="selectedGoalP" @change="Goalexercises = possibleGoalExercises(selectedGoalP, selectedGoalP)">
                      <option v-if="goals.length !== 0" v-for="goal in goals" :key="goal.id" :value="goal"> 
                        {{ goal.Target }} workouts, from {{ goal.Start_Date.slice(5)}} to {{ goal.Target_Date.slice(5) }}, {{ goal.Target_Date.slice(0, -6) }}
                      </option>
                      <option v-else :value="null">
                        No goals to select from
                      </option>
                    </select>    
                </div>  
            
                <div v-if="timeFrameP == 1" class="weekPicker">
                  <label week-label for="week">Select a week: </label>
                  <div class="week-button">
                    <input type="button" @click="selectedWeekP = prevWeek(selectedWeekP); WeekexercisesP = possibleWeekExercises(selectedWeekP.startOfWeek, selectedWeekP.endOfWeek)" value="<">
                    <p>{{ selectedWeekP.startOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeekP.startOfWeek.getDate() }}
                      to {{ selectedWeekP.endOfWeek.toLocaleString("default", {month: "short"}) }} {{ selectedWeekP.endOfWeek.getDate() }}</p>
                    <input type="button" @click="selectedWeekP = nextWeek(selectedWeekP); WeekexercisesP = possibleWeekExercises(selectedWeekP.startOfWeek, selectedWeekP.endOfWeek)" value=">">
                  </div>
                </div>

                <div v-if="timeFrameP !== 0" class="ex-dropdown">
                  <label class="elabel-dropdown" for="exercisesDropdown" > Pick an exercise: </label>
                    <select class="ex-dropdown-button" v-if="timeFrameP === 1" id="exerciseDropDown" v-model="selectedExercise">
                      <option v-if="WeekexercisesP.size !== 0" v-for="ex in WeekexercisesP" :id="ex.ID" :value="ex">
                        {{ ex.Name }}
                      </option>
                      <option v-else :value="null">No exercises completed.</option>
                    </select>

                    <select class="exercise-dropdown" v-if="timeFrameP === 3" id="exerciseDropDown" v-model="selectedExercise">
                      <option v-if="Goalexercises.size !== 0" v-for="ex in Goalexercises" :id="ex.ID" :value="ex">
                        {{ ex.Name }}
                      </option>
                      <option v-else :value="null">No exercises completed.</option>
                    </select>
                </div>
              </div>

            <article class="pro-stats-output-card">
              <div class="stats-will-appear" v-if="timeFrameP === 0">
                <p>Stats will appear here.</p>
              </div>
              <div class="LineGraphChart" v-if="timeFrameP !== 0">
                <LineGraph :data="workoutFullData" :goal="selectedGoalP" :timeFrame="timeFrameP" :week="selectedWeekP" :month="selectedMonthP" :exercise="selectedExercise"></LineGraph>
              </div>
            </article>
          </div>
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
  gap: 20px;
}

.o-stats-input-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04);
  min-height: 100px;
  padding-left: 22px;
  padding-right: 22px;
  padding-top: 28px;
  padding-bottom: 28px;
}

.o-stats-card-header h2, .pro-stats-header h2 {
  margin-top: 0px;
}

.pro-stats-input-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04);
  min-height: 100px;
  padding-left: 22px;
  padding-right: 22px;
  padding-top: 28px;
  padding-bottom: 28px;
}

.o-stats-output-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04); 
  display: flex;
  justify-content: center;
  align-items: center;
}

.pro-stats-output-card{
  background: white;
  border: 1px solid #e1e8e3;
  border-radius: 12px;
  padding: 22px;
  box-shadow: 0 2px 8px rgba(30, 60, 40, 0.04); 
  display: flex;
  justify-content: center;
  align-items: center;
}

.timeFrame-input {
  font-size: 1rem;
  color: rgb(102, 117, 108);
}


.weekPicker, .monthPicker {
  font-size: 1rem;
  color: rgb(102, 117, 108);
  display: flex;
  margin-top: 10px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
}

.weekPicker label, .monthPicker label {
  width: fit-content;
  flex-shrink: 0;
  margin-right: 10px;
  align-items: center;
  display: flex;
}

.weekPicker input, .monthPicker input {
background-color: #527b60;
  color: white;
  border-radius: 7px;
  font-weight: 600;
  cursor: pointer;
  height: 30px;
  width: 40px;
}

.weekPicker p, .monthPicker p {
  padding-left: 10px;
  padding-right: 10px;
}

option {
  background-color: white; 
  font-size: 14px;
  color: #26352e; 
  font-family: Arial, sans-serif;
}

.stats-will-appear {
  font-size: 1rem;
  color: #527b60;  
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
}

.overview-group, .progress-group {
  display: grid;
  background-color: #e3f0e5;
  border: 1px solid #e1e8e3;
  border-radius: 20px;
  padding: 18px;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 0px;
}

.LineGraphChart {
  width: 100%;
  height: 100%;
}

.timeFrame-picker, .goal-dropdown, .ex-dropdown {
  display: flex;
  flex-wrap: wrap;
  font-size: 1rem;
  color: rgb(102, 117, 108); 
  padding-right: 5px;
  padding-top: 5px;
  padding-bottom: 5px;
}

.timeFrame-label {
  width: fit-content;
  flex-shrink: 0;
  padding-right: 15px;
}

.timeFrame-input {
  width: fit-content;
  flex-shrink: 0;
}

.goal-dropdown-button, .exercise-dropdown-button {
  width: 50%;
  max-width: 290px;
  margin: 0px;
}

.glabel-dropdown, .elabel-dropdown {
  width: fit-content;
  flex-shrink: 0;
  margin-right: 15px;
  align-items: center;
}

.week-button, .month-button {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}
</style>
