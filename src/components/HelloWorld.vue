<script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})

const count = ref(0)
</script>

<template>
  <div class="hello">
    <h1>Лабораторна робота №3 (Vue.js)</h1>

    <h2>Інформація про студента</h2>
    <ul>
      <li><strong>ПІБ:</strong> Дмитро Сушко</li>
      <li><strong>Спеціальність:</strong> (Кібербезпека)</li>
      <li><strong>Курс:</strong> (4)</li>
      <li><strong>Група:</strong> (1БС-22б)</li>
    </ul>
  </div>
</template>


<style scoped>
.read-the-docs {
  color: #888;
}
</style>
