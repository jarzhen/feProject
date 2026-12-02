<template>
  <div id="app">
    <QueryFormTest />
  </div>
</template>

<script>
import QueryFormTest from '@/views/QueryFormTest/index.vue';

export default {
  name: 'App',
  components: {
    QueryFormTest
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Helvetica Neue', Helvetica, 'PingFang SC', 'Hiragino Sans GB',
    'Microsoft YaHei', Arial, sans-serif;
}
</style>
