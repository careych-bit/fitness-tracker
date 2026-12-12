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
  TimeScale,
  LineController,
  BubbleController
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
  TimeScale,
  LineController,
  BubbleController
)

const props = defineProps(["data", "goal", "timeFrame", "week", "month", "exercise"]);

const minAxis = ref(new Date())
const maxAxis = ref(new Date())
const isLoading = ref(false)
let title = ""


function getTimeFrame (dataList) {
    const newDataList = dataList.filter((d) => {
        if(d.Completion === true){
            if(props.timeFrame === 1){
                if(d.Completed_At.toDate().setHours(0,0,0,0) >= props.week.startOfWeek.setHours(0,0,0,0) && d.Completed_At.toDate().setHours(0,0,0,0) <= props.week.endOfWeek.setHours(0,0,0,0)){
                    return d
                }  
            } 
            if(props.timeFrame === 3 && props.goal !== null){
                if(d.Completed_At.toDate().setHours(0,0,0,0) >= new Date(props.goal.Start_Date + "T00:00:00") && d.Completed_At.toDate().setHours(0,0,0,0) <= new Date(props.goal.Target_Date + "T00:00:00")){
                    return d
                }  
            }         
        }
    })

    return newDataList
}

const getExercise = ((dataList) => {
    const newDataList = dataList.filter((d) => {
        for(const ex of d.Exercises){
            if(ex.Exercise_ID === props.exercise.ID){
                return d
            }
        }
    })

    return newDataList
})

const getMaxWeight = ((dataList) => {
    const newData = dataList.map((d) => {
        let maxWeight = {reps: 0, weight: 0}
        for(const ex of d.Exercises){
            if(ex.Exercise_ID === props.exercise.ID){
                for(const entry of ex.Entries){
                    if(entry.weight > maxWeight.weight){
                        maxWeight = entry
                    }
                }
                break
            }
        }
        return {  x : d.Completed_At.toDate().setHours(0,0,0,0), 
            y: maxWeight.weight,
            r: maxWeight.reps
        }
    })
    return newData
})


const getMaxDistance = ((dataList) => {
    const newData = dataList.map((d) => {
        let maxD = {distance: 0, duration: 0}
        for(const ex of d.Exercises){
            if(ex.Exercise_ID === props.exercise.ID){
                for(const entry of ex.Entries){
                    maxD.distance +=  entry.distance
                    maxD.duration += entry.duration
                }
                break
            }
        }
        return {  x : d.Completed_At.toDate().setHours(0,0,0,0), 
            y: maxD.duration,
            r: maxD.distance
        }
    })
    return newData
})

const sortedData = computed (() => {
    isLoading.value = true
    try{
    if (props.data === undefined){
        return
    }
    if(props.exercise === null){
        return
    }

    let lineGraphData = []
    lineGraphData = getExercise(getTimeFrame(props.data))

    if(props.exercise.Type == "strength") {
        title = props.exercise.Name + " weight over time"
        lineGraphData = getMaxWeight(lineGraphData)
    }


    if(props.exercise.Type == "cardio") {
        title = "Duration spent " + props.exercise.Name + " over time"
        lineGraphData = getMaxDistance(lineGraphData)
    }


    lineGraphData.sort((a, b) => {
        if(a.x > b.x){
            return 1
        }
        if(a.x < b.x){
            return -1
        }
        else {
            return 0
        }
    })

    const chartConfig = {
        data: {
        datasets: [{
            type: "line",
            data: lineGraphData,
            borderColor: "rgb(66, 135, 245)",
            pointRadius: 0
        }, 
        {
            type: "bubble",
            data: lineGraphData,
            borderColor: "rgb(66, 135, 245)" 
        }]
        },    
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


const chartOptions = computed(() => {
    let xAxisLabel = "Day"
    let yAxisLabel = ""

    if(props.exercise.Type === "strength"){
        yAxisLabel = "Weight (lbs)"
    }
    if(props.exercise.Type === "cardio"){
        yAxisLabel = "Duration (min)"
    }

    if(props.timeFrame === 1){
        minAxis.value = props.week.startOfWeek.setHours(0,0,0,0)
        maxAxis.value = props.week.endOfWeek.setHours(0,0,0,0)
    }

    if (props.goal !== null && props.timeFrame === 3){
        minAxis.value = props.goal.Start_Date
        maxAxis.value = props.goal.Target_Date
    }

    const optConfig = {
        options: {
            plugins: {
                legend: {
                    display: false
                },
                title: {
                    display: true,
                    text: title,
                    position: 'top',
                    align: 'center'

                },
                tooltip: {
                    callbacks: {
                        label: function(context) {
                            if(props.exercise.Type === "strength"){
                                return context.raw.y + "lbs" + ", " + context.raw.r + " reps"
                            }
                            if(props.exercise.Type === "cardio"){
                                return context.raw.y + " minutes, " + context.raw.r + " miles: "
                            }
                        }
                    }
                }
            },
            parsing: {
                xAxisKey: "x",
                yAxisKey: "y"
            },
            responsive: true,
            maintainAspectRatio: false,
            scales: {
                x: {
                    title: {
                        display: true,
                        text: xAxisLabel
                    },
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
                    title: {
                        display: true,
                        text: yAxisLabel
                    },
                    min: 0,
                    ticks: {
                        precision: 0
                    }
                }
            }
        }
    }

    return optConfig
})

</script>

<template>
    <main>          
        <div class="curr-loading" v-if="isLoading">
            <p>Loading Graph</p>
        </div>
        <div class="linegraph-div" v-if="props.timeFrame !== 0">
            <Line v-if="sortedData !== undefined" id="linegraph" :data="sortedData.data" :options="chartOptions.options">Cannot load chart</Line>
            <p class="no-graph" v-else>Nothing to show.</p>
        </div>
    </main>
</template>

<style scoped>

.linegraph-div {
  display: grid;
  gap: 20px;
  min-height: 225px;
  width: 100%;
} 

.no-graph {
    font-size: 1rem;
    color: #527b60;
    display: flex;
    justify-content: center;
    align-items: center;
}

</style>