<script setup >

import { ref } from 'vue';

const a=ref([]);

const B ="巧乐兹真好吃"
  const b=()=>{
a.value.push (B);

}
</script>

<template>
  <h1>张雪峰老师，我还记得你</h1>
  <button @click="b">你跑不过我你信吗</button>
<P v-for="(item, index) in a" :key="index" >{{ item}}</P>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentationcmd
  </p>
</template>

<style scoped></style>
