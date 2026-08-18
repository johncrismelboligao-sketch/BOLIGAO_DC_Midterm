<script setup>
import { ref } from 'vue'
const props = defineProps({
  enrollment: {
    type: Object,
    required: true
  }
})
</script>
<template>
  <div>
    <h2>Event Registration Details</h2>
    <p>Field: {{ props.enrollment.field }}</p>
    <p>Name: {{ props.enrollment.name }}</p>
    <p>Student ID: {{ props.enrollment.studentId }}</p>
    <p>Email: {{ props.enrollment.email }}</p>
    <p>Event: {{ props.enrollment.event }}</p>
    <p>Attendance Type: {{ props.enrollment.attendanceType }}</p>
    <p>Confirmation: {{ props.enrollment.confirmation }}</p>
    <p>Purpose: {{ props.enrollment.purpose }}</p>
  </div>
</template>