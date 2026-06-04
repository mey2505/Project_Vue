<template>
    <div>
        <h1>List of student</h1>
        <p>Student Name:{{ studentName }}</p>
        <p> Score:{{ score.join(', ') }}</p>
        
    <p>Average: {{ average }}</p>
    <p>Highest Score: {{ highest }}</p>
    <p>Lowest Score: {{ lowest }}</p>
    <p>Grade: {{ grade }}</p>
    <p>Passing: {{ isPassing }}</p>

    <h2>{{ summary }}</h2>

    </div>
</template>

<script setup>
import { ref,computed } from 'vue'
const studentName = ref('Lyly')
const score=ref([70,80,90])
const passMark=ref(60)

const average=computed(()=>{
    if (score.value.length===0) return 0
    const total =score.value.reduce((a,b)=>a+b,0)
    return total/score.value.length
})
const highest = computed(() => {
  if (scores.value.length === 0) return 0
  return Math.max(...scores.value)
})
const lowest = computed(() => {
  if (scores.value.length === 0) return 0
  return Math.min(...scores.value)
})
const grade = computed(() => {
  if (average.value >= 90) return 'A'
  if (average.value >= 80) return 'B'
  if (average.value >= 70) return 'C'
  if (average.value >= 60) return 'D'
  return 'F'
})
const isPassing = computed(() => {
  return average.value >= passMark.value
})

const summary = computed(() => {
  return `${studentName.value} | Avg: ${average.value} | Grade: ${grade.value} | ${
    isPassing.value ? 'PASSING' : 'FAILING'
  }`
})
</script>

<style lang="scss" scoped>

</style>