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

const props = defineProps(["data", "goal"]);


// check user state?

const sortedData = computed(() => {
    if (props.data == null){
        return "No data to display";
    }

    const linedata = []
    for (const d of props.data) {
        if(d.Completion || d.Completed_At !== null){
            linedata.push(
                d
            )
        }
    }

    const chartConfig = {
        data: {
        datasets: [{
            label: "Workout Duration Over Time",
            data: linedata
        }],
        
        },
        options: {
            parsing: {
                xAxisKey: "Date",
                yAxisKey: "Duration"
            },
            responsive: true,
            maintainAspectRatio: true,
            scales: {
                x: {
                    min: props.goal.Start_Date,
                    max: props.goal.Target_Date,
                    type: "time",
                    time: {
                        unit: "day",
                        displayFormats:{
                            day: "MMM d"
                        }
                    }
                }
            }
        }
    
    }

    return chartConfig
})


</script>

<template>
    <main>
        <div class="linegraph-div">
            <Line id="linegraph" :data="sortedData.data" :options="sortedData.options">Cannot load chart</Line>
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