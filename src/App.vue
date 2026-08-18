<script setup>
// import HelloWorld from './components/HelloWorld.vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue';
</script>

<template>
  <!-- <HelloWorld /> -->
  <EventForm />
  <EventDisplay :enrollment="enrollment"/>


</template>
