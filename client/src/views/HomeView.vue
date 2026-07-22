<script lang="ts">
import { defineComponent } from "vue";
import router from "../router/router.ts";
import Footer from "../components/Footer.vue";

export default defineComponent({
  name: "Home",
  components: {
    Footer,
  },
  methods: {
    goToMission() {
      router.push("/mission");
    },
    goToContact() {
      router.push("/contact");
    },
  },
});
</script>
<template>
  <div class="home__container">
    <div>HomePage</div>
    <Footer />
  </div>
</template>
<style scoped></style>
