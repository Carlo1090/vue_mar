<template>
  <div>
    <Greeting :username="'john'" />
    <Students />
  </div>
</template>

<script>
import Greeting from './components/Greeting.vue';
import Students from './components/Students.vue';

export default {
  components: {
    Greeting,
    Students
  }
};
</script>