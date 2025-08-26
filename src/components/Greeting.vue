<template>
  <div>
    <p>Hello from Greeting Component</p>
    <p>Hello, {{ capitalizedUsername }}</p>
  </div>
</template>

<script>
import { capitalizer } from '../utils.js';

export default {
  props: ['username'],
  computed: {
    capitalizedUsername() {
      return capitalizer(this.username);
    }
  }
};
</script>
<style>
p{
  font-weight: bold;
  text-align: center;
  color: burlywood;
}
</style>
