<script lang="ts">
import { defineComponent } from "vue";
import router from "../router/router.ts";

export default defineComponent({
  name: "Contact",
  methods: {
    goToHome() {
      router.push("/");
    },
    goToMission() {
      router.push("/mission");
    },
  },
});
</script>
<template>
  <div class="contact__container">Contact Page</div>
</template>
<style scoped></style>
