<template>
  <div class="body">
    <h3 v-if="showList">Student List:</h3>
    <ul v-if="showList">
      <li
        v-for="student in students"
        :key="student.name"
        :class="{ highlight: student.score >= 90 }"
      >
        {{ student.name }} - {{ student.score }}
      </li>
    </ul>
    <p class="para">Passing Students: {{ passingStudents }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showList: true,
      students: [
        { name: 'Alice', score: 85 },
        { name: 'Bob', score: 92 },
        { name: 'Charlie', score: 67 },
        { name: 'Diana', score: 90 },
        { name: 'Joshua', score: 75 }
      ]
    };
  },
  computed: {
    passingStudents() {
      return this.students.filter(student => student.score >= 70).length;
    }
  }
};
</script>

<style>
.highlight {
  color: green;
  font-weight: bold;
}
.body{
    display: grid;
    text-align: center;
    justify-content: center;
    
}

</style>