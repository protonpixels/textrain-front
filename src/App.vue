<template>
  <Kalama />
</template>

<script>
import Kalama from './components/Kalama.vue'

export default {
  name: 'App',
  components: {
    Kalama,
  },
}
</script>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  max-width: 100%;
  overflow-x: hidden;
  margin: 0;
  padding: 0;
}
</style>
