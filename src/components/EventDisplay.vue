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
    <p>StudentName: {{ props.enrollment.name }}</p>
    <p>StudentID: {{ props.enrollment.studentId }}</p>
    <p>Email: {{ props.enrollment.email }}</p>
    <p>Course: {{ props.enrollment.email }}</p>
    <p>YearLevel: {{ props.enrollment.event }}</p>
    <p>EnrollmentConfirmation: {{ props.enrollment.attendanceType }}</p>
    <p>ReasonForEnrollment: {{ props.enrollment.confirmation }}</p>
  </div>
</template>