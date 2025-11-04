<template>
  <div class="calendar">
    <div class="calendar-header">
      <button @click="prevMonth">&lt;</button>
      <span>{{ monthName }} {{ currentYear }}</span>
      <button @click="nextMonth">&gt;</button>
    </div>
    <div class="calendar-days">
      <div v-for="d in daysOfWeek" :key="d" class="calendar-day-header">{{ d }}</div>
      <div
        v-for="cell in calendarCells"
        :key="cell.key"
        :class="['calendar-cell', { today: cell.isToday, selected: cell.isSelected }]"
        @click="selectDate(cell)"
      >
        {{ cell.display }}
      </div>
    </div>
    <div class="calendar-controls">
      <select v-model="currentLang">
        <option value="ru">Русский</option>
        <option value="en">English</option>
      </select>
    </div>
  </div>
</template>

<script>
import locales from '../locales'

export default {
  name: 'AppCalendar',
  props: {
    date: {
      type: String,
      default: null
    }
  },
  data() {
    let now
    if (this.date) {
      now = new Date(this.date)
    } else {
      now = new Date()
    }
    return {
      currentYear: now.getFullYear(),
      currentMonth: now.getMonth(),
      selectedDate: now,
      currentLang: 'ru'
    }
  },
  computed: {
    monthName() {
      return locales[this.currentLang].months[this.currentMonth]
    },
    daysOfWeek() {
      return locales[this.currentLang].days
    },
    calendarCells() {
      const firstDay = new Date(this.currentYear, this.currentMonth, 1)
      const firstDayIdx = firstDay.getDay()
      const lastDay = new Date(this.currentYear, this.currentMonth + 1, 0)
      const daysInMonth = lastDay.getDate()
      const cells = []
      
      for (let i = 0; i < firstDayIdx; i++) {
        cells.push({ key: 'empty' + i, display: '', isToday: false, isSelected: false })
      }
      
      for (let day = 1; day <= daysInMonth; day++) {
        const cellDate = new Date(this.currentYear, this.currentMonth, day)
        const today = new Date()
        const isToday = cellDate.toDateString() === today.toDateString()
        const isSelected = cellDate.toDateString() === this.selectedDate.toDateString()
        
        cells.push({
          key: day,
          display: day,
          isToday: isToday,
          isSelected: isSelected,
          date: cellDate
        })
      }
      
      return cells
    }
  },
  methods: {
    prevMonth() {
      if (this.currentMonth === 0) {
        this.currentMonth = 11
        this.currentYear--
      } else {
        this.currentMonth--
      }
    },
    nextMonth() {
      if (this.currentMonth === 11) {
        this.currentMonth = 0
        this.currentYear++
      } else {
        this.currentMonth++
      }
    },
    selectDate(cell) {
      if (!cell.display) return
      this.selectedDate = cell.date
      this.$emit('select', this.formatDate(cell.date))
    },
    formatDate(date) {
      const year = date.getFullYear()
      const month = date.getMonth() + 1
      const day = date.getDate()
      const monthStr = month < 10 ? '0' + month : month
      const dayStr = day < 10 ? '0' + day : day
      return year + '-' + monthStr + '-' + dayStr
    }
  }
}
</script>

<style scoped>
.calendar {
  border: 1px solid #ccc;
  width: 300px;
  font-family: Arial, sans-serif;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #eee;
  padding: 7px;
}

.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  padding: 8px;
}

.calendar-day-header {
  font-weight: bold;
  text-align: center;
  margin-bottom: 6px;
}

.calendar-cell {
  padding: 8px 0;
  text-align: center;
  cursor: pointer;
}

.calendar-cell.today {
  border: 1px solid #1976d2;
  color: #1976d2;
  background: #f5faff;
  border-radius: 5px;
}

.calendar-cell.selected {
  background: #d8ecff;
  border-radius: 5px;
}

.calendar-controls {
  padding: 8px;
  text-align: center;
}
</style>
