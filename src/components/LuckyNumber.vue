<template>
  <div class="float-end">
    <button class="btn btn-primary" @click="generateLnumber()">
      <span v-if="Lnumber === 0">
        Generate Lucky Number (1-{{ limit }})
      </span>
      <span v-else>
        {{ Lnumber }} Click to generate another Lucky Number (1-{{ limit }})
      </span>
    </button>
  </div>
</template>

<script setup>
import { inject, ref, computed } from "vue";

const Lnumber = ref(0);
const maxNumberRef = inject("max-number");   // ✅ store injected ref once

// 👇 dynamically compute the limit based on the injected value
const limit = computed(() => {
  return maxNumberRef.value === 0 ? 100 : maxNumberRef.value;
});

function generateLnumber() {
  Lnumber.value = Math.floor(Math.random() * limit.value) + 1;
}
</script>
