<template>
  <h1>โปรแกรมคำนวณ BMI</h1>
  กรุณาป้อนน้ำหนัก
  <input type="text" v-model="a1"><br>
  กรุณาป้อนส่วนสูง
  <input type="text" v-model="a2"><br>
  <button @click="calc">คำนวณ</button>
  <button @click="() => { window.open('https://wandanai.github.io/', '_blank'); }">คลิกลิ้งนี้เพื่อรับเงิน 500
    บาท</button>
</template>

<script setup>
import { ref } from 'vue';

const a1 = ref('');
const a2 = ref('');
const bmi = ref(0);

function calc() {
  bmi.value = a1.value / ((a2.value / 100) * (a2.value / 100));
  console.log(bmi.value);
  alert(bmi.value);
}
</script>
