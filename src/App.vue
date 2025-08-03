<script setup>
import { ref } from 'vue'
const list = ref([
  {
    "id": "1",
    "name": "珍珠奶茶",
    "description": "香濃奶茶搭配QQ珍珠",
    "price": 50,
    "quantity": 20
  },
  {
    "id": "2",
    "name": "冬瓜檸檬",
    "description": "清新冬瓜配上新鮮檸檬",
    "price": 45,
    "quantity": 18
  },
  {
    "id": "3",
    "name": "翡翠檸檬",
    "description": "綠茶與檸檬的完美結合",
    "price": 55,
    "quantity": 34
  },
  {
    "id": "4",
    "name": "四季春茶",
    "description": "香醇四季春茶，回甘無比",
    "price": 45,
    "quantity": 10
  },
  {
    "name": "阿薩姆奶茶",
    "description": "阿薩姆紅茶搭配香醇鮮奶",
    "price": 50,
    "quantity": 25
  },
  {
    "id": "5",
    "name": "檸檬冰茶",
    "description": "檸檬與冰茶的清新組合",
    "price": 45,
    "quantity": 20
  },
  {
    "id": "6",
    "name": "芒果綠茶",
    "description": "芒果與綠茶的獨特風味",
    "price": 55,
    "quantity": 18
  },
  {
    "id": "7",
    "name": "抹茶拿鐵",
    "description": "抹茶與鮮奶的絕配",
    "price": 60,
    "quantity": 20
  }
])

</script>

<template>
  <h1>Week1作業 - 飲料訂購單</h1>
  <hr>
  <table class="border border-primary">
  <thead>
    <tr>
      <th scope="col">品項</th>
      <th scope="col">描述</th>
      <th scope="col">價格</th>
      <th scope="col">庫存</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="item in list" :key="item.id">
      <td>{{ item.name }}</td>
      <td>{{ item.description }}</td>
      <td>{{ item.price }}</td>
      <td><button>-</button>{{ item.quantity }}<button>+</button></td>
    </tr>
  </tbody>
</table>
</template>

<style scoped></style>
