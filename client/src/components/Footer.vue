<script lang="ts"></script>
<template>
  <div class="footer__container w-full">
    <div
      class="footer__content w-full h-full text-[var(--bg-primary)] bg-[var(--bg-secondary)]"
    >
      <div class="footer__upper-content w-full px-[5%] py-[7.5%]">
        <div class="footer__brand w-full">
          <div class="footer__brand-logo w-full flex flex-row justify-center">
            <img
              src="../assets/drone-logo.jpg"
              class="footer__brand-img"
              alt="Drone Cleaners Footer"
            />
          </div>
          <div class="footer_brand-desc">
            <div class="footer__brand-name flex flex-row gap-[var(--spacing3)]">
              <h2>Drone</h2>
              <h2>Cleaners</h2>
            </div>
            <div class="footer__brand-tagline">
              Nous réintégrons à vos cotés la clarté d'un espace qui revalorise
              l'attention clientèle...
            </div>
          </div>
        </div>
        <div
          class="footer__group-link flex flex-col items-start gap-[var(--spacing4)]"
        >
          <h3>Home</h3>
          <div class="footer__items flex flex-col items-start mx-[5%]">
            <a class="footer_item-link mt-[var(--spacing3)]">home</a>
            <a class="footer_item-link mt-[var(--spacing3)]">services</a>
            <a class="footer_item-link mt-[var(--spacing3)]">why us?</a>
          </div>
        </div>
        <div
          class="footer__group-link flex flex-col flex flex-col items-start gap-[var(--spacing4)]"
        >
          <h3>Mission</h3>
          <div class="footer__items flex flex-col items-start mx-[5%]">
            <a class="footer_item-link mt-[var(--spacing3)]">mission</a>
            <a class="footer_item-link mt-[var(--spacing3)]">FAQs</a>
          </div>
        </div>
        <div
          class="footer__group-link flex flex-col flex flex-col items-start gap-[var(--spacing4)]"
        >
          <h3>Contact</h3>
          <div class="footer__items flex flex-col items-start mx-[5%]">
            <div class="footer_item-link mt-[var(--spacing3)]">
              <div class="phone__number">
                <span>T</span> <span>+237 670 000 000 </span>
              </div>
              <div class="phone__number">
                <span>T</span> <span>+237 690 000 000 </span>
              </div>
            </div>
            <a
              class="footer_item-link flex flex-col items-start mt-[var(--spacing3)]"
              ><span>Email:</span> <span>example@yahoo.com</span></a
            >
            <div
              class="footer__media w-11/12 mt-[var(--spacing7)] flex flex-row justify-end gap-[var(--spacing6)]"
            >
              <div class="footer__social-media">
                <!--facebook icon-->
                <a
                  class="footer__social-link w-full h-full text-[var(--bg-primary)] opacity-65"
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
              </div>
              <div class="footer__social-media">
                <!--instagram icon-->
                <a
                  class="footer__social-link w-full h-full text-[var(--bg-primary)] opacity-65"
                  href="#"
                  target="_blank"
                  ><svg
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
                    <line x1="17.5" y1="6.5" x2="17.51" y2="6.5" /></svg
                ></a>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div
        class="footer__lower-content w-full px-[3%] pb-[var(--spacing4)] flex flex-row justify-between"
      >
        <div class="footer__copyright">
          &copy; 2026. Drone Cleaners, All right Reserved.
        </div>
        <div class="footer_privacy">Terms Of Confidentiality</div>
      </div>
    </div>
  </div>
</template>
<style scoped>
.footer__upper-content {
  display: grid;
  grid-template-columns: 40% 20% 20% 20%;
  grid-template-rows: auto;
  gap: var(--spacing4);
}

.footer__brand-name {
  > h2 {
    color: var(--bg-primary);
  }

  > h2 + h2 {
    color: var(--accent-color-1);
  }
}

.footer__brand-logo {
  width: 9rem;
  aspect-ratio: 16/7;

  img {
    object-fit: contain;
  }
}

.footer__brand-tagline {
  font-family: var(--ff-subtitle);
  opacity: 0.72;
}

.footer_item-link {
  opacity: 0.62;
}

.footer__social-media {
  display: grid;
  place-items: center;
  width: 1.575rem;
  height: 1.575rem;
  border-radius: 24px;
}

.footer__lower-content {
  font-family: var(--ff-subtitle);
  font-size: calc(0.7875rem + 0.1vw);
  opacity: 0.72;
}
</style>
