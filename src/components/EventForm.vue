<script setup>
import { ref } from 'vue'

const field = ref('')
const name = ref('')
const studentId = ref('')
const email = ref('')
const event = ref('')
const attendanceType = ref('')
const confirmation = ref('')
const purpose = ref('')

function submitForm() {
    alert(`EventForm Registration Successful

   Field: ${field.value}
   Name: ${name.value}
   Student ID: ${studentId.value}
   Email: ${email.value}
   Event: ${event.value}
   Attendance Type: ${attendanceType.value}
   Confirmation: ${confirmation.value}
   Purpose: ${purpose.value}
`);
}


</script>

<template>
  
    <h1>EventForm Registration</h1>

    <form @submit.prevent="submitForm">
      <div>
        <label for="field">Field:</label>
        <input type="text" id="field" v-model="field" required />
      </div>
      <div>
        <label for="name">Name:</label>
        <input type="text" id="name" v-model="name" required />
      </div>
      <div>
        <label for="studentId">Student ID:</label>
        <input type="text" id="studentId" v-model="studentId" required />
      </div>
      <div>
        <label for="email">Email:</label>
        <input type="email" id="email" v-model="email" required />
      </div>
      <div>
        <label for="event">Event:</label>
        <input type="text" id="event" v-model="event" required />
      </div>
      <div>
        <label for="attendanceType">Attendance Type:</label>
        <select id="attendanceType" v-model="attendanceType" required>
          <option value="">Select</option>
          <option value="On-site">On-Site</option>
          <option value="Online">Online</option>
        </select>
      </div>
      <div>
        <label for="confirmation">Confirmation:</label>
        <input type="checkbox" id="confirmation" v-model="confirmation" />
      </div>
      <div>
        <label for="purpose">Purpose:</label>
        <textarea type="textarea" id="purpose" v-model="purpose"></textarea>
      </div>
      <button type="submit">Submit</button>
    </form>
<div>
    <p>Field: {{ field }}</p>
    <p>Name: {{ name }}</p>
    <p>Student ID: {{ studentId }}</p>
    <p>Email: {{ email }}</p>
    <p>Event: {{ event }}</p>
    <p>Attendance Type: {{ attendanceType }}</p>
    <p>Confirmation: {{ confirmation }}</p>
    <p>Purpose: {{ purpose }}</p>
</div>

</template>