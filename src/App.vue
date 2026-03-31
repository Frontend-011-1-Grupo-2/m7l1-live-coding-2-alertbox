<script setup>
import { ref } from 'vue'
import AlertBox from './components/AlertBox.vue';

const alerts = [
  {
    mensaje: 'Operación Exitosa',
    tipo: 'success'
  },
  {
    mensaje: 'Operación fallida',
    tipo: 'error'
  },
  {
    mensaje: 'Información importante',
    tipo: 'info'
  },
  {
    mensaje: 'Peligro',
    tipo: 'warning'
  }
]

const cantidadAMostrar = ref(1)

const alertsAMostrar = (cantidad) => {
  // 'cantidad' no inclusive. Ej:
  // slice(0,3) -> inlcuirá índices 0, 1 y 2
  return alerts.slice(0, cantidad)
}
</script>

<template>
  <main class="main">

    <template v-if="cantidadAMostrar">
      <h1>Alertas</h1>
      <TransitionGroup name="alert">
        <AlertBox v-for="alert in alertsAMostrar(cantidadAMostrar)" :key="alert.tipo" :mensaje="alert.mensaje"
          :tipo="alert.tipo" />
      </TransitionGroup>
    </template>

    <template v-else>
      <p class="muted">No hay alertas para mostrar</p>
    </template>

    <div class="buttons">
      <button @click="cantidadAMostrar++" :disabled="cantidadAMostrar >= alerts.length">Agregar alerta</button>
      <button @click="cantidadAMostrar--" :disabled="cantidadAMostrar < 1">Quitar alerta</button>
    </div>
  </main>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
}

.main {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
  height: calc(100vh - 1rem);
  width: 800px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  margin-bottom: 2rem;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 1rem;
}

button {
  padding: 0.5rem;
  border-radius: 5px;
  border: none;
  cursor: pointer;
  background-color: rgb(108, 108, 255);
  color: white;
  transition: all 0.3s ease-in;
}

button:hover {
  background-color: rgb(52, 52, 250);
  transform: scale(1.05);
}

button:disabled {
  background-color: gray;
  color: rgb(196, 196, 196);
  cursor: not-allowed;
}

.muted {
  text-align: center;
  color: gray;
  margin-bottom: 1rem;
}

/* TransitionGroup */
.alert-move,
/* apply transition to moving elements */
.alert-enter-active,
.alert-leave-active {
  transition: all 0.5s ease;
}

.alert-enter-from,
.alert-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
</style>
