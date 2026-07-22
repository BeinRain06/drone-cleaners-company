<script lang="ts">
import { defineComponent } from "vue";
import router from "../router/router.ts";
import Footer from "../components/Footer.vue";

export default defineComponent({
  name: "Mission",
  components: {
    Footer,
  },
  methods: {
    goToHome() {
      router.push("/");
    },
    goToContact() {
      router.push("/contact");
    },
  },
});
</script>
<template>
  <div class="mission__container">
    <div>Mission Page</div>
    <Footer />
  </div>
</template>
<style scoped></style>
