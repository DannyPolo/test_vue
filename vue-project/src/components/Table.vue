<script setup>
import { ref } from "vue";

// form fields
const plate = ref("");
const make = ref("");
const model = ref("");
const year = ref("");
const color = ref("");

// table data
const cars = ref([
  { plate: "ABC123", make: "Toyota", model: "Camry", year: 2020, color: "Blue" },
  { plate: "XYZ789", make: "Honda", model: "Civic", year: 2019, color: "Red" }
]);

// selected row
const selectedCar = ref(null);

// click handler
function handleRowClick(car) {
  selectedCar.value = car;

  // fill form with row data
  plate.value = car.plate;
  make.value = car.make;
  model.value = car.model;
  year.value = car.year;
  color.value = car.color;
}
</script>

<template>
  <div>
    <form @submit.prevent>
      <input v-model="plate" type="text" placeholder="Plate">
      <input v-model="make" type="text" placeholder="Make">
      <input v-model="model" type="text" placeholder="Model">
      <input v-model="year" type="number" placeholder="Year">
      <input v-model="color" type="text" placeholder="Color">

      <button type="submit">Add Car</button>
      <button type="button">Edit Car</button>
      <button type="button">Delete Car</button>
    </form>

    <table>
      <thead>
        <tr>
          <th>Plate</th>
          <th>Make</th>
          <th>Model</th>
          <th>Year</th>
          <th>Color</th>
        </tr>
      </thead>

      <tbody>
        <tr 
          v-for="car in cars" 
          :key="car.plate" 
          @click="handleRowClick(car)"
          :class="{ selected: selectedCar === car }"
        >
          <td>{{ car.plate }}</td>
          <td>{{ car.make }}</td>
          <td>{{ car.model }}</td>
          <td>{{ car.year }}</td>
          <td>{{ car.color }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
table {
  width: 100%;
  table-layout: fixed;
  border-collapse: collapse;
  text-color: white;
}

th, td {
  padding: 0.75rem;
  text-align: left;
  border: 1px solid #ddd;
}

thead th {
  background: gray;
}

form {
  display: flex;
  flex-direction: row;
  align-items: center;
  background-color: gray;
  padding: 20px;
  justify-content: space-between;
}

/* 👇 highlight selected row */
tr {
  cursor: pointer;
}

tr.selected {
  background-color:black;
}
</style>