<script setup>
import { computed, ref } from "vue"

import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  TimeScale
} from 'chart.js'
import { Line } from 'vue-chartjs'
import 'chartjs-adapter-date-fns';

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  TimeScale
)

const props = defineProps(["data", "goal", "timeFrame", "week", "month", "exercise"]);

const minAxis = ref(new Date())
const maxAxis = ref(new Date())
const topSetData = ref()
const botSetData = ref()
const maxRepData = ref()


function getMaxMonthDay (date) {
    console.log("get max date, ", date)
    switch (date.getMonth()) {
        case (0):
            return new Date(date.getFullYear(), 0, 31, 23, 59, 59).toLocaleString("default")
        case (1):
            // source: https://www.geeksforgeeks.org/javascript/javascript-program-to-check-if-a-given-year-is-leap-year/
            if(date.getFullYear() % 100 === 0? date.getFullYear() % 400 === 0: date.getFullYear() % 4 === 0){
                return new Date(date.getFullYear(), 1, 29, 23, 59, 59).toLocaleString("default")
            }
            else {
                return new Date(date.getFullYear(), 1, 28, 23, 59, 59).toLocaleString("default")
            }
        case (2):
            return new Date(date.getFullYear(), 2, 31, 23, 59, 59).toLocaleString("default")
        case (3):
            return new Date(date.getFullYear(), 3, 30, 23, 59, 59).toLocaleString("default")
        case (4):
            return new Date(date.getFullYear(), 4, 31, 23, 59, 59).toLocaleString("default")
        case (5):
            return new Date(date.getFullYear(), 5, 30, 23, 59, 59).toLocaleString("default")
        case (6):
            return new Date(date.getFullYear(), 6, 31, 23, 59, 59).toLocaleString("default")
        case (7):
            return new Date(date.getFullYear(), 7, 31, 23, 59, 59).toLocaleString("default")
        case (8):
            return new Date(date.getFullYear(), 8, 30, 23, 59, 59).toLocaleString("default")
        case (9):
            return new Date(date.getFullYear(), 9, 31, 23, 59, 59).toLocaleString("default")
        case (10):
            return new Date(date.getFullYear(), 10, 30, 23, 59, 59).toLocaleString("default")
        case (11):
            return new Date(date.getFullYear(), 11, 31, 23, 59, 59).toLocaleString("default")
    }
}


const sortedData = computed(() => {
    if (props.data === undefined){
        return
    }
    if(props.exercise === null){
        return
    }

    // check if workout is completed
    // check if workout has selected exercise exercise 
    // check if exercise is strength or cardio
    // check entries for max weight
    // add to new object for strength { x:(date completed) y:(max weight) r: (reps of max weight)}
    // add to new object for cardio { x:(date completed) y:(distance)}

    const linedata = []
    for (const d of props.data) {
        if(d.Completion || d.Completed_At !== null){
            for(const ex of d.Exercises){
                if(ex.Exercise_ID === props.exercise.ID){
                    if(ex.Type === "strength"){
                        const maxWeight = ex.Entries.reduce((a, b) => {
                            console.log("a, b", a, b)
                            if(a.weight > b.weight){
                                return a.weight
                            }
                            else {
                                return b.weight
                            }
                        })
                        console.log("max weight, ", maxWeight)
                        linedata.push({
                            x: d.Completed_At,
                        })
                    }
                    else if(ex.Type === "cardio"){
                        const maxDistance = ex.Entries.reduce((a, b) => {
                            a.distance - b.distance
                        })
                        console.log("max distance, ", maxDistance)
                        linedata.push({
                            x: d.Completed_At,
                            y: maxDistance.distance,
                            r: maxDistance.duration
                        })  

                    }
                }
            }
        }
            
    }

    // const linedata = props.data.filter((element) => {
    //     if(element.Completion === true){ 
    //         for(const ex of element.Exercises){
    //             if(ex.Exercise_ID === props.exercise.ID){
    //                 return element
    //             }
    //         }
            
    //     }
    // })

    // linedata.sort((a, b) => {
    //     if(a.Date > b.Date){
    //         return 1
    //     }
    //     if(a.Date < b.Date){
    //         return -1
    //     }
    //     else {
    //         return 0
    //     }
    // })

    // console.log("min and max ", minAxis.value, maxAxis.value)
    const chartConfig = {
        data: {
        datasets: [{
            label: "Workout Duration Over Time",
            data: linedata
        }],
        
        },    
    }
    
    console.log("linedata ", linedata)
    return chartConfig
    
})


const chartOptions = computed(() => {

    if(props.timeFrame === 1){
        minAxis.value = props.week.startOfWeek.setHours(0,0,0,0)
        maxAxis.value = props.week.endOfWeek.setHours(0,0,0,0)
    }

    // if(props.timeFrame === 2){
    //     // source https://stackoverflow.com/questions/13571700/get-first-and-last-date-of-current-month-with-javascript-or-jquery
    //     minAxis.value = new Date(props.month.getFullYear(), props.month.getMonth(), 1, 23, 59, 59).toLocaleString("default")
    //     maxAxis.value = getMaxMonthDay(props.month)
    //     console.log("max, min ", minAxis.value, maxAxis.value)
    // }

    if (props.goal !== null && props.timeFrame === 3){
        // console.log("goal, ", props.goal.Start_Date, props.goal.Target_Date)
        minAxis.value = props.goal.Start_Date
        maxAxis.value = props.goal.Target_Date
    }

    // console.log("min and max ", minAxis.value, maxAxis.value)
    const optConfig = {
        options: {
            parsing: {
                xAxisKey: "Date",
                yAxisKey: "Duration"
            },
            responsive: true,
            maintainAspectRatio: true,
            scales: {
                x: {
                    offset: true,
                    min: minAxis.value,
                    max: maxAxis.value,
                    type: "time",
                    time: {
                        unit: "day",
                        displayFormats:{
                            day: "MMM d"
                        }
                    },
                    bounds: "ticks",
                },
                y: {
                    min: 0,
                }
            }
        }
    }

    return optConfig
})

</script>

<template>
    <main>
        <div class="linegraph-div" v-if="props.timeFrame !== 0">
            <Line v-if="sortedData !== undefined" id="linegraph" :data="sortedData.data" :options="chartOptions.options">Cannot load chart</Line>
        </div>
    </main>
</template>

<style scoped>

/* .linegraph-div {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
} */

</style>