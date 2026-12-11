<script setup>
import { computed, ref } from "vue"
import { Pie } from "vue-chartjs"
import 'chartjs-adapter-date-fns';

import {
    Chart as ChartJS,
    Title,
    Tooltip,
    Legend,
    ArcElement,
    TimeScale
} from 'chart.js'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  ArcElement,
  TimeScale
)

const props = defineProps(["data", "goal", "timeFrame", "month", "week"]);
const isLoading = ref(false)

const getCatColor = (cat) => {
    return cat === "Arms"? "rgba(204, 121, 167, 1)" :
            cat === "Legs"? "rgba(213, 94, 0, 1)" :
            cat === "Chest"? "rgba(0, 114, 178, 1)" :
            cat === "Back"? "rgba(240, 228, 66, 1)" :
            cat === "Shoulders"? "rgba(0, 158, 115, 1)" :
            cat === "Core"? "rgba(86, 180, 233, 1)" :
            cat === "Cardio"? "rgba(230, 159, 0, 1)" : "rgb(0,0,0)"
}

function sumCategory (data) {
    const categories = {
        Chest: 0,
        Back: 0,
        Shoulders: 0,
        Cardio: 0,
        Core: 0,
        Arms: 0,
        Legs: 0
    }

    for(const d of data){
        for(const ex of d.Exercises){
            const cat = ex.Category
            categories[cat] += 1
        }
    }

    for(const [key, value] of Object.entries(categories)){
        if(value === 0){
            delete categories[key]
        }
    }

    return categories
}

const sortedData = computed (() => {
    isLoading.value = true
    try{
    if (props.data === null){
        return
    }

    const chartData = []

    // Sort by week
    if(props.timeFrame == 1){
        for (const d of props.data){
            if(d.Completed_At !== null){
                if(d.Completed_At.toDate().setHours(0,0,0,0) >= props.week.startOfWeek.setHours(0,0,0,0) && d.Completed_At.toDate().setHours(0,0,0,0) <= props.week.endOfWeek.setHours(0,0,0,0)){
                    chartData.push( d )
                }
            }
        }
    }

    // Sort by Month
    if(props.timeFrame == 2){
        for (const d of props.data){
            if(d.Completed_At !== null){
                if(d.Completed_At.toDate().getMonth() == props.month.getMonth()){
                    chartData.push( d )
                }
            }
        }
    }
    
    // Sort by start and end date of goal
    if(props.timeFrame == 3 && props.goal !== null){
        for (const d of props.data){
            if(d.Completed_At !== null){
                // source https://www.reddit.com/r/learnjavascript/comments/11gzehq/javascript_returning_1_day_less/  
                if(d.Completed_At.toDate().setHours(0,0,0,0) >= new Date(props.goal.Start_Date + "T00:00:00") && d.Completed_At.toDate().setHours(0,0,0,0) <= new Date(props.goal.Target_Date + "T00:00:00")){
                    chartData.push( d )
                }
            }
        }
    }

    if(chartData.length === 0){
        return null
    }
    const catData = sumCategory(chartData)

    const label = Object.keys(catData)
    const dataset = Object.values(catData)

    const colorData = []
    label.forEach((cat) => {
        colorData.push(getCatColor(cat))
    })

    // background color uses Okabe & Ito color pallet
    const chartConfig = { 
        labels: label,
        datasets: [{
            data: dataset,
            backgroundColor: colorData
        }],
    }
    return chartConfig
    }
    catch(err){
        console.error(err)
    }
    finally{
        isLoading.value = false
    }
}) 

const dataOptions = computed (() => {
    const optConfig = {
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                title: {
                    display: true,
                    text: 'Number of Exercises Completed per Category',
                    position: 'top',
                    align: 'center'

                },
                legend: {
                    position: 'bottom'
                }
            }
        }
    }

    return optConfig
})

</script>

<template>
    <main>
        <div v-if="isLoading">
            <p>Loading Graph</p>
        </div>
        <div id="piechart-div">
            <Pie v-if="sortedData !== null" :data="sortedData" :options="dataOptions.options">Cannot load chart.</Pie>
            <p class="no-graph" v-else>Nothing to show.</p>
        </div>
    </main>
</template>

<style scoped>

.piechart-div {
  display: grid;
  gap: 20px;
  /* min-height: 200px;
  min-width: 300px; */
}

.no-graph {
    font-size: 1rem;
    color: #527b60; 
    display: flex;
    justify-content: center;
    align-items: center;
}

</style>
