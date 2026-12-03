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
    return categories
}

const sortedData = computed (() => {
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
                    console.log("inside month, ", d)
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

    const catData = sumCategory(chartData)


    const label = Object.keys(catData)
    const dataset = Object.values(catData)
    // background color uses Okabe & Ito color pallet
    const chartConfig = { 
        labels: label,
        datasets: [{
            label: "Pie Chart",
            data: dataset,
            backgroundColor: [
                "rgba(204, 121, 167, 1)",
                "rgba(213, 94, 0, 1)",
                "rgba(0, 114, 178, 1)",
                "rgba(240, 228, 66, 1)",
                "rgba(0, 158, 115, 1)",
                "rgba(86, 180, 233, 1)",
                "rgba(230, 159, 0, 1)"
            ]
        }],
    }
    return chartConfig
}) 

const dataOptions = computed (() => {
    const optConfig = {
        options: {
            responsive: true,
            maintainAspectRatio: true,
        }
    }

    return optConfig
})


</script>

<template>
    <div id="piechart-div">
        <Pie :data="sortedData" :options="dataOptions">Cannot load chart.</Pie>
        <!-- <p v-else>No data to generate chart.</p> -->
    </div>
</template>
