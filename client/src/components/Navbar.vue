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
    class="navbar w-full pl-[3%] pr-[2.5%] py-[1.375rem] flex flex-row justify-between bg-[var(--bg-primary)]"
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
    <div class="navbar__reach m-w-max w-[28%]">
      <div
        class="navbar__contacts w-full flex flex-row justify-start gap-[var(--spacing7)]"
      >
        <p class="navbar__call">
          Questions? Appelez: <strong>+237 670 000 000</strong>
        </p>
        <div class="navbar__media flex flex-row gap-[var(--spacing3)]">
          <!--facebook icon-->
          <a
            class="navbar__social-link w-[0.9rem] h-[0.9rem] grid place-items-center"
            href="#"
            target="_blank"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="currentColor"
            >
              <path
                d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"
              />
            </svg>
          </a>

          <!--instagram icon-->
          <a
            class="navbar__social-link w-[0.9rem] h-[0.9rem] grid place-items-center"
            href="#"
            target="_blank"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <rect x="2" y="2" width="20" height="20" rx="5" ry="5" />
              <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z" />
              <line x1="17.5" y1="6.5" x2="17.51" y2="6.5" />
            </svg>
          </a>
        </div>
      </div>
      <ul
        class="navbar_links w-full mt-[var(--spacing4)] flex flex-row justify-end gap-[1.35rem]"
      >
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
    </div>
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

.navbar__reach .navbar__call {
  font-size: calc(0.7875rem + 0.068vw);
  color: var(--text-secondary);
  opacity: 0.74;
}
</style>
