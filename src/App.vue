<script setup>
// import HelloWorld from './components/HelloWorld.vue'
import EnrollmentForm from './components/EnrollmentForm.vue'
import EnrollmentDisplay from './components/EnrollmentDisplay.vue'
import { ref } from 'vue';

const enrollmentData = ref(null);

function handleEnrollment(data) {
    enrollmentData.value = data;
}
</script>

<template>
    <EnrollmentForm @enrollmentSubmitted="handleEnrollment" />
    <EnrollmentDisplay :enrollmentData="enrollmentData" />
</template>