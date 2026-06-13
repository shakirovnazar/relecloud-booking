<template>
  <div class="booking-list">
    <h3>Список пропозицій:</h3>
    <ul>
      <li v-for="(cabin, index) in cabins" :key="index">
        {{ cabin.name }} - ${{ cabin.price }}
        <button v-if="cabin.available" @click="$emit('select-cabin', cabin)">Обрати</button>
        <span v-else> (Немає місць)</span>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'BookingList',
  props: {
    cabins: {
      type: Array,
      required: true
    }
  }
}
</script>