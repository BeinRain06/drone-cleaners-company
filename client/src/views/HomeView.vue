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
    <section id="mission__home">
      <div class="mission__container flex flex-row gap-[var(--spacing8)]">
        <div class="mission__profile w-[48%] p-[var(--spacing2)]">
          <div class="mission__profile-img">
            
          </div>
        </div>
        <div class="mission__desc w-[52%] pt-[var(--spacing4)]">
          <h3 class="mission__title text-[var(--text-title)] tracking-wider">MISSION</h3>
          <div class="mission_talk pt-[var(--spacing6)]">
            <h4 class="mission__desc-resume pb-[var(--spacing8)] opacity-85">Vos façades extérieures représentent l'un des premiers signaux que des acteurs de diverses secteurs utilisent pour juger de la légitimité de ce qui s'y passe à l'intérieur.</h4>
          <p class="mission__desc-hook pb-[var(--spacing8)] text-[var(--text-secondary)]">Notre mission est d'aider les nouveaux publics, visiteurs et futurs partenaires à prendre votre offre au sérieux — avant même qu'un mot ne soit échangé.</p>
          <div class="mission__btn pt-[var(--spacing3)] pb-[var(--spacing4)]">
            <a class="button__secondary text-[var(--text-link-medium)]">&#8594 Plus à Propos de Nous</a>
          </div>
          </div>
        </div>
      </div>
    </section>

    <section id="breathe__a">
      <div class="breathe__a-container">
        <div class="breathe__a-content w-9/12 h-[90%] mx-auto p-[var(--spacing2)] flex flex-col justify-center items-start gap-[var(--spacing6)]">
          <div class="breathe__a-card">
<h2 class="breathe__a-text w-[98%] pb-[var(--spacing4)] text-left text-[var(--bg-primary)] opacity-75">Bénéficiez automatiquement de 20 % de réduction dès votre cinquième collaboration avec nous.</h2>
<div class="breathe__btn pt-[var(--spacing3)] px-[var(--spacing3)]  pb-[var(--spacing6)] text-right opacity-80">
            <a class="button__primary text-[var(--text-link-medium)]">Choisissez Nos Services</a>
          </div>

          </div>
        </div>
      </div>
    </section>

    <section id="breathe__b">
      <div class="breathe__b-container">
        <div class="breathe__b-content p-[var(--spacing8)] flex flex-row justify-end">
          <div class="breathe__b-card w-5/12 px-[var(--spacing3)] py-[var(--spacing8)] flex flex-col justify-center items-start">
            <h2 class="breathe__b-text pb-[var(--spacing8)] font-bold text-left text-[var(--bg-primary)]">Intervention jusqu'à 100 mètres de hauteur — idéale pour tout type de construction. </h2>
            <div class="breathe__btn pt-[var(--spacing3)] px-[var(--spacing3)]  pb-[var(--spacing6)]">
            <a class="button__primary text-[var(--text-link-medium)]">Choisissez Nos Services</a>
          </div>
          </div>
        </div>
      </div>
    </section>

    <section id="mission__reinforcement pb-[var(--spacing8)]">
      <div class="reinforcement__container flex flex-row-reverse gap-[var(--spacing9)]">
        <div class="reinforcement__profile w-[44%] p-[var(--spacing2)]">
          <div class="reinforcement__profile-img">
            
          </div>
        </div>
        <div class="reinforcement__desc w-[40%] pt-[var(--spacing6)]">
          <h3 class="reinforcement__title text-[var(--text-title)] tracking-wider">Une équipe hautement qualifiée pour votre nettoyage…</h3>
          <div class="reinforcement_talk pt-[var(--spacing6)]">
            <h4 class="reinforcement__desc-resume pb-[var(--spacing8)] opacity-85">Qualité et rapidité, de mises — de sorte que votre prochaine priorité, tâche ou meeting se déroule avec concentration et gaieté de coeurs.</h4>
          <p class="reinforcement__desc-hook pb-[var(--spacing8)] text-[var(--text-secondary)]">Hygiène et pollution réduites au minimum, grâce à des produits de nettoyage adaptés à chaque surface de votre bâtiment.</p>
          <div class="reinforcement__btn pt-[var(--spacing3)] pb-[var(--spacing4)]">
            <a class="button__primary text-[var(--text-link-medium)]">Voir Nos Services</a>
          </div>
          </div>
        </div>
      </div>
    </section>
    <Footer />
  </div>
</template>
<style scoped>
/* mission section */
.mission__container {
  width: 100%;
  height: max-content;
  padding: var(--spacing8) var(--spacing9);
}

.mission__profile .mission__profile-img {
  width: 100%;
  aspect-ratio: 16/11;
  background: url("../assets/images/joergelman-secretary-338561_1280.jpg")
    no-repeat center/cover;
    border-radius: 24px;
}

.mission__desc {
  width: 86%;
  text-align: left;
}

/* breathe a section */
.breathe__a-container  {
  width: 100%;
  height: 20.25rem;
     background-color:var(--bg-secondary);
}

/* breathe b section */
.breathe__b-container {
  width: 100%;
  height: 28.8rem;


  .breathe__b-content {
    width: 100%;
    height:100%;
    background-image: url("../assets/images/drone-tall-building.jpg")
     ;
    background-repeat: no-repeat;
    background-position: -50% center; 
    background-size: cover;
    backdrop-filter: blur(85px);

    

    .breathe__b-card {
      border: 1px solid var(--bg-primary);
      border-radius: 24px;
    }
  }

}

/* reinforcement section */

.reinforcement__container {
  width: 100%;
  height: max-content;
  padding: var(--spacing8) var(--spacing9);
}

.reinforcement__profile .reinforcement__profile-img {
  width: 100%;
  height: 105%;
  background: url("../assets/images/team-cleaned-building-1.jpg")
    no-repeat center/cover;
    border-radius: 24px;
}

.reinforcement__desc {
  width: 96%;
  text-align: left;
}
</style>
