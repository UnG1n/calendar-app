<template>
  <div>
    <AppCalendar :date="'2025-11-04'" @select="handleSelect" />
    <p>Выбрано: {{ selected }}</p>
  </div>
</template>

<script>
import AppCalendar from './components/Calendar.vue'

export default {
  components: {
    AppCalendar
  },
  data() {
    return {
      selected: ''
    }
  },
  methods: {
    handleSelect(date) {
      this.selected = date
    }
  }
}
</script>
