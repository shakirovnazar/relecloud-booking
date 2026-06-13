<template>
  <div>
    <h1>Relecloud: Подорож на Місяць</h1>
    
    <BookingList :cabins="availableCabins" @select-cabin="handleCabinSelection" />

    <div v-if="selectedCabin">
      <hr>
      <h3>Бронювання: {{ selectedCabin.name }}</h3>
      <form @submit.prevent="confirmBooking">
        <input v-model="passengerName" placeholder="Ваше ім'я" required />
        <button type="submit">Підтвердити</button>
      </form>
    </div>

    <div v-if="isConfirmed" style="color: green; margin-top: 20px;">
      <b>Успіх!</b> {{ passengerName }}, каюту {{ selectedCabin.name }} заброньовано.
    </div>
  </div>
</template>

<script>
import BookingList from './BookingList.vue';

export default {
  name: 'RelecloudHost',
  components: {
    BookingList
  },
  data() {
    return {
      availableCabins: [
        { name: 'Стандарт', price: 150000, available: true },
        { name: 'Бізнес', price: 250000, available: true },
        { name: 'Люкс', price: 500000, available: false }
      ],
      selectedCabin: null,
      passengerName: '',
      isConfirmed: false
    }
  },
  methods: {
    handleCabinSelection(cabin) {
      this.selectedCabin = cabin;
      this.isConfirmed = false;
    },
    confirmBooking() {
      if (this.passengerName) {
        this.isConfirmed = true;
      }
    }
  }
}
</script>