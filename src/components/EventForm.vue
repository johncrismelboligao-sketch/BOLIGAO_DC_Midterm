<script setup>
import { ref } from 'vue';

 const StudentName = ref('');
 const StudentID = ref('');
 const Email = ref('');
 const Course = ref('');
 const YearLevel = ref('1st Year');
 const EnrollmentConfirmation = ref(false);
 const ReasonForEnrollment = ref('');

 const emit = defineEmits(['formSubmitted']);

    const submitForm = () => {
        const enrollmentData = {
            name: StudentName.value,
            studentId: StudentID.value,
            email: Email.value,
            course: Course.value,
            yearLevel: YearLevel.value,
            confirmation: EnrollmentConfirmation.value,
            reason: ReasonForEnrollment.value
        };
        emit('enrollmentSubmitted', enrollmentData);
    };


</script>

<template>
    <div>
        <h2>Enrollment Form</h2>
        <form @submit.prevent="submitForm">
            <div>
                <label for="studentName">Student Name:</label>
                <input type="text" id="studentName" v-model="StudentName" required>
            </div>
            <div>
                <label for="studentID">Student ID:</label>
                <input type="text" id="studentID" v-model="StudentID" required>
            </div>
            <div>
                <label for="email" >Email:</label>
                <input type="email" id="email" v-model="Email" required>
            </div>
            <div>
                <label for="course">Course:</label>
                <select type="dropdown" id="course" v-model="Course" required>
                    <option value="BSIT">BSIT</option>
                    <option value="BSCS">BSCS</option>
                    <option value="BSECE">BSIS</option>
                </select>
            </div>
            <div>
                <label for="yearLevel">Year Level: </label>
                <input type="radio" id="1stYear" value="1st Year" v-model="YearLevel" required>
                <label for="1stYear">1st</label>
                <input type="radio" id="2ndYear" value="2nd Year" v-model="YearLevel" required>
                <label for="2ndYear">2nd</label>
                <input type="radio" id="3rdYear" value="3rd Year" v-model="YearLevel" required>
                <label for="3rdYear">3rd</label>
                <input type="radio" id="4thYear" value="4th Year" v-model="YearLevel" required>
                <label for="4thYear">4th</label>
            </div>
            <div>
                <label for="enrollmentConfirmation" >Enrollment Confirmation:</label>
                <input type="checkbox" id="enrollmentConfirmation" v-model="EnrollmentConfirmation" required>
            </div>
            <div>
                <label for="reasonForEnrollment">Reason for Enrollment:</label>
                <textarea id="reasonForEnrollment" v-model="ReasonForEnrollment" required></textarea>
            </div>
            <button type="submit">Submit</button>
        </form>
    </div>
</template>