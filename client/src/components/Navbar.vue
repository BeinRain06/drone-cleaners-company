<script lang="ts">
import { defineComponent } from "vue";
import router from "../router/router.ts";

export default defineComponent({
  name: "Navbar",
  methods: {
    goToHome() {
      router.push("/");
    },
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
  <nav
    id="navbar"
    class="navbar w-full pl-[3%] pr-[5%] py-[1.375rem] flex flex-row justify-between bg-[var(--bg-primary)]"
  >
    <div class="navbar__brand flex flex-row gap-[0.45rem]">
      <div class="navbar__brand-logo flex flex-col items-center">
        <img
          class="navbar__img-logo"
          src="../assets/drone-logo.jpg"
          alt="Drone Cleaners Logo"
        />
      </div>
      <div class="navbar__brand-name pt-[5%]">Drone Cleaners</div>
    </div>
    <ul class="navbar_links flex flex-row gap-[1.35rem]">
      <li class="navbar__link">
        <a id="home__link" class="nav__link cursor-pointer" @click="goToHome"
          >Home</a
        >
      </li>
      <li class="navbar__link">
        <a
          id="mission__link"
          class="nav__link cursor-pointer"
          @click="goToMission"
          >Mission</a
        >
      </li>
      <li class="navbar__link">
        <a
          id="contact__link"
          class="nav__link cursor-pointer"
          @click="goToContact"
          >Contact</a
        >
      </li>
    </ul>
  </nav>
</template>
<style scoped>
/*utilities*/
ul {
  list-style: none;
}

#navbar {
  box-shadow: 0px 0px 2px hsl(from var(--text-secondary) h s l/0.65);
}

.navbar__img-logo {
  width: 4.05rem;
  aspect-ratio: 16/12;
}
</style>
