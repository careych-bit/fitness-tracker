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
    console.log("categories, ", categories)
    }
    return categories
}

const sortedData = computed (() => {
    if (props.data == null){
        return
    }

    const chartData = []

    // Sort by week
    if(props.timeFrame == 1){
        for (const d of props.data){
            if(d.Completed_At !== null){
                console.log("week out ", d)

                if(d.Completed_At.toDate() <= props.week.endOfWeek && d.Completed_At.toDate() >= props.week.startOfWeek){
                    console.log("week in ", d)
                    chartData.push( d )
                }
            }
        }
    }

    // Sort by Month
    if(props.timeFrame == 2){
        for (const d of props.data){
            if(d.Completed_At !== null){
                if(d.Completed_At.toDate().getMonth(0) == props.month.Month.getMonth()){
                    console.log("inside month, ", d)
                    chartData.push( d )
                }
            }
        }
    }
    
    // Sort by start and end date of goal
    console.log("goals ", props.goal)

    if(props.timeFrame == 3 && props.goal !== null){
        console.log("start and end ", typeof props.goal.Start_Date, typeof props.goal.Target_Date)
        console.log("goals  value ", props.goal.value)
        for (const d of props.data){
            if(d.Completed_At !== null){
                console.log("out if ", d)
                console.log("completed ", d.Completed_At.toDate())
                if(d.Completed_At.toDate() >= new Date(props.goal.Start_Date) && d.Completed_At.toDate() <= new Date(props.goal.Target_Date)){
                    console.log("inside goal, ", d)
                    chartData.push( d )
                }
            }
        }
    }

    console.log("cahrdata, ", chartData)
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
