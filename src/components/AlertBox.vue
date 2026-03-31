<script setup>
import { Icon } from '@iconify/vue';

const props = defineProps({
  mensaje: {
    type: String,
    required: true
  },
  tipo: {
    type: String,
    required: true,
    validator(value, props) {
      if (['success', 'error', 'info'].includes(value)) {
        return true
      } else {
        console.warn('Prop "tipo" no válida:', value)
        console.log(props)
        return false
      }
    }
  }
})

const getIcon = (tipo) => {
  switch (tipo) {
    case 'success':
      return 'lucide:circle-check'
    case 'error':
      return 'lucide:circle-x'
    case 'info':
      return 'lucide:search-alert'
  }
}
</script>

<template>
  <div class="alert" :class="`alert--${tipo}`">
    <div class="alert__header">
      <Icon class="alert__icon" :icon="getIcon(tipo)" />
      <h2 class="alert__title">{{ mensaje }}</h2>
    </div>
  </div>
</template>

<style scoped>
.alert {
  padding: 0.4rem 1rem;
  margin: 10px;
  border-radius: 10px;
}

.alert__header {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.alert__icon {
  width: 30px;
  height: 30px;
}

.alert__title {
  font-size: 1.3rem;
  font-weight: 500;
}

.alert--success {
  background-color: rgba(0, 128, 0, 0.2);
  color: rgb(0, 80, 0);
  border: 3px solid rgb(0, 80, 0)
}

.alert--error {
  background-color: rgba(255, 0, 0, 0.2);
  color: rgb(106, 0, 0);
  border: 3px solid rgb(106, 0, 0);
}

.alert--info {
  background-color: rgba(0, 255, 255, 0.2);
  color: rgb(0, 72, 72);
  border: 3px solid rgb(0, 72, 72);
}
</style>