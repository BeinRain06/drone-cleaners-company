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
<section id="hero">
  <div class="hero__container">
    <div class="hero__content relative">
      <div class="hero__desc w-[70%]">
        <h1 class="hero__value opacity-95">
          Nettoyage des <div class="text-[var(--accent-color-1)] opacity-90">revêtements extérieurs</div> de bâtiments, hôtels et entreprises. 
        </h1>
        <h3 class="hero__subvalue pb-[var(--spacing3)] text-[var(--bg-primary)] opacity-70">
          Restaurez l'image de votre construction et suscitez la curiosité des grands investisseurs et du public envers votre activité.
        </h3>
        <div class="hero__profile-2"></div>

        <div class="hero__btn w-full pt-[var(--spacing8)] pb-[var(--spacing3)] pl-[var(--spacing9)] flex flex-row justify-left gap-[var(--spacing6)]">
            <a class="button__primary text-[var(--text-link-big)] ">Essayez Notre Solution</a>
            <a class="button__secondary text-[var(--text-link-big)]">&#8594 Contactez Nous</a>
          </div>
      </div>
    </div>
  </div>
</section>

    <section id="mission__home">
      <div class="mission__container">
        <h3 class="mission__gen-title font-title italic font-light text-[var(--text-title)]">Notre Particularité...</h3>
        <div class="mission__content pt-[5.4rem] px-[var(--spacing9)] flex flex-row justify-between gap-[var(--spacing6)]">
        <div class="mission__profile relative w-[50%] p-[var(--spacing2)]">

          <div class="mission__profile-shadow"></div>
          <div class="mission__profile-img">
            
          </div>
        </div>
        <div class="mission__desc w-[46%] pt-[var(--spacing4)] text-left">
          <h2 class="mission__title text-[var(--text-title)] tracking-wider">MISSION</h2>
          <div class="mission_talk pt-[var(--spacing6)]">
            <h4 class="mission__desc-resume pb-[var(--spacing8)] opacity-85">Vos façades extérieures représentent l'un des premiers signaux que des acteurs de diverses secteurs utilisent pour juger de la légitimité de ce qui s'y passe à l'intérieur.</h4>
          <p class="mission__desc-hook pb-[var(--spacing8)] text-[var(--text-secondary)]">Notre mission est d'aider les nouveaux publics, visiteurs et futurs partenaires à prendre votre offre au sérieux — avant même qu'un mot ne soit échangé.</p>
          <div class="mission__btn pt-[var(--spacing4)] pb-[var(--spacing4)]">
            <a class="button__secondary text-[var(--text-link-medium)]">&#8594 Plus à Propos de Nous</a>
          </div>
          </div>
        </div>
      </div>
      </div>
    </section>

    <section id="services">
      <div class="services__container py-[var(--spacing9)]">
        <div class="services__content w-[80%] pb-[var(--spacing4)] mx-auto">
          <div class="services__labelling text-center">
            <h4 class="service__opening text-[var(--text-title)]">WHAT WE DO</h4>
            <h2 class="service__title">Our Services</h2>

            <p class="service_tagline opacity-80">Soyez Sérein et Comfortable quelque soit l'espace de travail</p>
          </div>
          <div class="service__cards w-full h-max pt-[var(--spacing7)]">
              <div class="service__card pt-[var(--spacing1)]">
                <div id="service__picture-one" class="service__picture"></div>
                <div class="service__text w-full flex flex-col items-start justify-center">
                  <p class="service__text-title pt-[var(--spacing4)] pl-[var(--spacing2)] font-bold text-left"> Façades extérieures</p>
                  <div class="service__text-desc  w-[96%] px-[var(--spacing3)] py-[var(--spacing4)] text-left text-[var(--text-secondary)]">Les bâtiments utilisent différents types de matériaux de revêtement. Nous évaluons et analysons chacun d'eux pour garantir que les produits utilisés correspondent à votre surface spécifique.</div>
                </div>
              </div>

              <div class="service__card pt-[var(--spacing1)]">
                <div id="service__picture-two" class="service__picture"></div>
                <div class="service__text w-full flex flex-col items-start justify-center">
                  <p class="service__text-title pt-[var(--spacing4)] pl-[var(--spacing2)]  font-semibold text-left">Entrepôts</p>
                  <span class="service__text-desc  w-[96%] px-[var(--spacing3)] py-[var(--spacing4)] text-left text-[var(--text-secondary)]">
                    Les entrepôts stockent souvent des matériaux sensibles et des machines en fonctionnement. Notre technologie nous permet d'accéder en toute sécurité aux espaces étroits, protégeant à la fois les biens et les personnes.
                  </span>
                </div>
              </div>

              <div class="service__card pt-[var(--spacing1)]">
                <div id="service__picture-three" class="service__picture"></div>
                <div class="service__text w-full flex flex-col items-start justify-center gap-[var(--2)]">
                  <h5 class="service__text-title pt-[var(--spacing4)] pl-[var(--spacing2)] font-bold text-left">Cage d'escaliers </h5>
                  <span class="service__text-desc  w-[96%] px-[var(--spacing3)] py-[var(--spacing4)] text-left text-[var(--text-secondary)]"> Nous transformons cet espace restreint en un lieu qui inspire et redynamise les personnes avant qu'elles n'atteignent leur bureau ou ne quittent le bâtiment.</span>
                </div>
              </div>
            </div>
            <div class="service__btn w-full pt-[var(--spacing9)] pb-[var(--3)]">
            <a class="button__secondary text-[var(--text-link-medium)]">&#8594 Plus à Propos de Nous</a>
          </div>
        </div>
      </div>
    </section>

<section id="testimonials">
  <div class="testimonials__container">
    <div class="testimonials__content py-[var(--spacing8)] px-[var(--spacing9)]">

      <div class="testimonials__presentation">
        <h2 class="testimonials__title">Testimonials</h2>
        <h3 class="testimonials__subtitle text-[var(--text-secondary)] opacity-65">Ce que les autres disent de nous...</h3>
      </div>

      <div class="testimonial__cards w-full h-max my-[var(--spacing9)]">
        <div class="testimonial__card w-full h-[16.2rem] p-[var(--spacing3)]">
        <div class="icon__quote w-[2.925rem] h-[2.925rem] grid place-items-center">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24" fill="currentColor">
  <path d="M14.017 21v-7.391c0-5.704 3.731-9.57 8.983-10.609l.995 2.151c-2.432.917-3.995 3.638-3.995 5.849h4v10h-9.983zm-14.017 0v-7.391c0-5.704 3.748-9.57 9-10.609l.996 2.151c-2.433.917-3.996 3.638-3.996 5.849h3.983v10h-9.983z"/>
</svg>
        </div>
        <p class="testimonial__text small__p font-title italic opacity-70">Mon mari et moi avons construit ce bâtiment il y a 12 ans, mais avec le temps il s'est dégradé et les gens ont commencé à s'en détourner en le voyant vieillir. Une connaissance nous a parlé de Drone Cleaners, et dès le premier appel, ils ont compris exactement ce qu'il fallait faire. Je ne souhaite qu'une chose : qu'ils continuent sur cette voie.</p>
        <div class="testimonial__author w-full">
          <h5 class="author__name  font-bold text-center">Martha Ngo KONDE</h5>
          <span class="author__position text-right">Cliente</span>
        </div>
      </div>
      <div class="testimonial__card w-full h-full p-[var(--spacing3)]">
        <div class="icon__quote w-[2.925rem] h-[2.925rem] grid place-items-center">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24" fill="currentColor">
  <path d="M14.017 21v-7.391c0-5.704 3.731-9.57 8.983-10.609l.995 2.151c-2.432.917-3.995 3.638-3.995 5.849h4v10h-9.983zm-14.017 0v-7.391c0-5.704 3.748-9.57 9-10.609l.996 2.151c-2.433.917-3.996 3.638-3.996 5.849h3.983v10h-9.983z"/>
</svg>
        </div>
        <p class="testimonial__text small__p font-title italic opacity-70">J'ai toujours négligé le nettoyage de mon entrepôt. On m'a recommandé Drone Cleaners par le biais d'un partenariat, et voir à quel point mes locaux ont été rajeunis m'a sincèrement marqué. Ils ne sont pas seulement efficaces — ils sont aussi fiables, et à un coût maîtrisé.</p>
        <div class="testimonial__author w-full">
          <h5 class="author__name  font-bold text-center">Damian Theodore KENFACK</h5>
          <span class="author__position text-right">Client</span>
        </div>
      </div>
      <div class="testimonial__card w-full h-full p-[var(--spacing3)]">
        <div class="icon__quote w-[2.925rem] h-[2.925rem] grid place-items-center">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24" fill="currentColor">
  <path d="M14.017 21v-7.391c0-5.704 3.731-9.57 8.983-10.609l.995 2.151c-2.432.917-3.995 3.638-3.995 5.849h4v10h-9.983zm-14.017 0v-7.391c0-5.704 3.748-9.57 9-10.609l.996 2.151c-2.433.917-3.996 3.638-3.996 5.849h3.983v10h-9.983z"/>
</svg>
        </div>
        <p class="testimonial__text small__p font-title italic opacity-70">Les entrepreneurs demandaient toujours des sommes considérables pour nettoyer l'extérieur des trois immeubles commerciaux que je possède. J'ai fait appel à Drone Cleaners : ils ont nettoyé les bâtiments en profondeur, y compris les parties sensibles, tout en restant rapides et économiques.</p>
        <div class="testimonial__author w-full">
          <h5 class="author__name  font-bold text-center">Frederick Michel SIKATI </h5>
          <span class="author__position w-full text-right">Client</span>
        </div>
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

     <!-- trust -->
    <section id="trust" class="trust">
      <div
        class="trust__container"
      >

      <div class="trust__content">
        <h3 class="trust__gen-title pb-[var(--spacing3)] font-subtitle font-medium text-[var(--accent-color-1)] italic">
          Pourquoi Nous...?
        </h3>

        <div class="trust__benefits w-full pt-[var(--spacing6)]">
          <div class="trust__grid w-[86%] mx-auto">
            <div
              id="benefit__item1"
              class="trust__item relative md:pr-[var(--spacing5)] w-full flex max-[520px]:flex-col flex-row items-center justify-center md:justify-start lg:justify-center gap-[var(--spacing5)] max-[520px]:pb-[var(--spacing8)]"
            >
              <div class="trust__icon text-[var(--accent-color-1)]">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  width="32"
                  height="32"
                  viewBox="0 0 24 24"
                >
                  <path
                    fill="currentColor"
                    d="M21.45 7.5H9.99A2 2 0 0 0 8.06 6h-1a2 2 0 0 0-1.93 1.5H2.55a.5.5 0 0 0-.5.5a.51.51 0 0 0 .5.5h2.58A2 2 0 0 0 7.06 10h1a2 2 0 0 0 1.93-1.5h11.46a.5.5 0 0 0 0-1M8.06 9h-1a1.006 1.006 0 0 1-1-.98V8a1 1 0 0 1 1-1h1a1 1 0 1 1 0 2m13.39 6.5h-2.58a2 2 0 0 0-1.93-1.5h-1a2 2 0 0 0-1.93 1.5H2.55a.5.5 0 0 0 0 1h11.46a2 2 0 0 0 1.93 1.5h1a2 2 0 0 0 1.93-1.5h2.58a.5.5 0 0 0 .5-.5a.51.51 0 0 0-.5-.5m-3.51.5a1 1 0 0 1-1 1h-1a1 1 0 1 1 0-2h1a1.006 1.006 0 0 1 1 .98Z"
                  />
                </svg>
              </div>
              <div
                class="trust__text w-[80%] lg:w-[75%] max-[520px]:items-center max-[520px]:gap-[var(--spacing4)] flex flex-col gap-[var(--spacing6)]"
              >
                <h5 class="trust__title font-subtitle font-semibold text-[var(--accent-color-2)]">Sécurité maximale</h5>
                <p class="trust__desc small__p opacity-75">
                  Ni nacelle, ni échafaudage — pour une sécurité maximale des propriétaires, des biens et de notre équipe, grâce à des drones équipés de caméras pouvant atteindre 100 m de hauteur.
                </p>
              </div>
            </div>
            <div
              id="benefit__item2"
              class="trust__item relative md:pr-[var(--spacing8)] lg:pr-[var(--spacing5)] w-full flex max-[520px]:flex-col flex-row items-center justify-center gap-[var(--spacing6)] md:border-r-4 md:border-solid md:border-[var(--accent-color-1)] rounded-sm max-[520px]:pb-[var(--spacing8)]"
            >
              <div class="trust__icon text-[var(--accent-color-1)]">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  width="32"
                  height="32"
                  viewBox="0 0 24 24"
                >
                  <path
                    fill="currentColor"
                    d="M4.415 7.22a.76.76 0 0 0-.35.64v9.67a1.54 1.54 0 0 0 .88 1.38l5.96 2.82a2.62 2.62 0 0 0 2.19 0l5.96-2.82a1.54 1.54 0 0 0 .88-1.38V7.86a.74.74 0 0 0-.36-.64l-2.23-1.15v-1a1 1 0 0 0-.15-.52l-1.33-2.16a.75.75 0 0 0-1.28 0L13.3 4.5l-.66-1.07a.76.76 0 0 0-.64-.35a.79.79 0 0 0-.64.36l-.65 1.06L9.4 2.39a.75.75 0 0 0-1.28 0L6.805 4.55a1 1 0 0 0-.15.52v1Zm12.93-.01l.7.35l-.7.33Zm-2.44-3.43h.64l.5.81h-1.64Zm1.44 1.81v2.77l-.61.29V5.59Zm-2.23 0h.62v3.53l-.62.3Zm-5.67-1.81h.64l.5.81h-1.64Zm1.44 1.81v3.82l-.61-.29V5.59Zm-2.23 0h.62v3.06l-.62-.29Zm-1 1.62v.68l-.7-.33ZM5.365 18a.52.52 0 0 1-.3-.47V8.24l6.43 3.04v9.59Zm6.13-7.83l-.61-.29V6.64h.61Zm-.32-4.53l.51-.82h.62l.51.82Zm1.94 1v3.25l-.62.29V6.64ZM12.5 20.88v-9.59l6.44-3.05v9.29a.51.51 0 0 1-.31.47Z"
                  />
                </svg>
              </div>
              <div
                class="trust__text w-[75%] max-[520px]:items-center max-[520px]:gap-[var(--spacing4)] flex flex-col gap-[var(--spacing6)]"
              >
                <h5 class="trust__title font-subtitle font-semibold text-[var(--accent-color-2)]">
                  Abordable
                </h5>

                <p  class="trust__desc small__p opacity-75">
                  Un système qui réduit considérablement les coûts tout en améliorant la qualité du nettoyage, même dans les espaces étroits et encombrés.
                </p>
              </div>
            </div>
            <div
              id="benefit__item3"
              class="trust__item relative md:pr-[var(--spacing5)] lg:pr-[var(--spacing5)] w-full flex max-[520px]:flex-col flex-row items-center justify-center gap-[var(--spacing6)] md:border-r-4 md:border-solid md:border-[var(--accent-color-1)] rounded-sm max-[520px]:pb-[var(--spacing8)]"
            >
              <div class="trust__icon text-[var(--accent-color-1)]">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  width="32"
                  height="32"
                  viewBox="0 0 24 24"
                >
                  <path
                    fill="currentColor"
                    d="M12.6 20.936h-1.3a.88.88 0 0 1-.852-.654l-.774-2.833l-2.5 1.435a.886.886 0 0 1-1.06-.138l-.925-.919a.884.884 0 0 1-.143-1.066l1.469-2.545l-.006-.016l-2.787-.747a.88.88 0 0 1-.654-.851V11.3a.88.88 0 0 1 .652-.85l2.839-.777L5.12 7.171a.885.885 0 0 1 .141-1.062l.918-.918a.885.885 0 0 1 1.061-.142l2.552 1.465h.012l.745-2.79a.88.88 0 0 1 .851-.655h1.3a.88.88 0 0 1 .852.655l.762 2.838l2.509-1.441a.885.885 0 0 1 1.059.138l.926.919a.88.88 0 0 1 .141 1.067l-1.466 2.532l.008.022l2.786.746a.88.88 0 0 1 .653.851v1.3a.88.88 0 0 1-.654.852l-2.837.774l1.439 2.505a.88.88 0 0 1-.141 1.063l-.917.917a.89.89 0 0 1-1.063.141l-2.539-1.462l-.018.014l-.745 2.785a.885.885 0 0 1-.855.651m-1.21-1h1.119l.738-2.756a.89.89 0 0 1 .528-.592l.134-.052a.87.87 0 0 1 .76.057l2.51 1.445l.789-.789l-1.423-2.478a.88.88 0 0 1-.048-.78l.052-.125a.88.88 0 0 1 .584-.51l2.8-.749v-1.12l-2.755-.737a.89.89 0 0 1-.592-.529l-.052-.132a.88.88 0 0 1 .057-.763l1.449-2.508l-.8-.79l-2.48 1.425a.88.88 0 0 1-.772.052l-.115-.047a.89.89 0 0 1-.518-.588l-.748-2.806h-1.115l-.738 2.762a.88.88 0 0 1-.539.6l-.12.045a.87.87 0 0 1-.751-.058L6.822 5.962l-.789.789l1.422 2.476a.89.89 0 0 1 .046.785l-.051.12a.88.88 0 0 1-.579.5l-2.8.758v1.121l2.757.738a.89.89 0 0 1 .591.525l.048.121a.87.87 0 0 1-.055.77l-1.454 2.516l.8.791l2.47-1.419a.88.88 0 0 1 .787-.045l.106.044a.87.87 0 0 1 .526.591Zm-1.64-2.454h.008Zm-.15-.061h.007Zm4.655-10.885"
                  />
                  <path
                    fill="currentColor"
                    d="M12 15a3 3 0 1 1 3-3a3 3 0 0 1-3 3m0-5a2 2 0 1 0 2 2a2 2 0 0 0-2-2"
                  />
                </svg>
              </div>
              <div
                class="trust__text w-[75%] max-[520px]:items-center max-[520px]:gap-[var(--spacing4)] flex flex-col gap-[var(--spacing6)]"
              >
                <h5 class="trust__title font-subtitle font-semibold text-[var(--accent-color-2)]">
                  Rapidité
                </h5>

                <p  class="trust__desc small__p opacity-75">
                  Nous savons à quel point votre temps est précieux. Notre processus privilégie un délai d'exécution efficace — un travail rapide sur site, laissant derrière lui un espace frais et stimulant, propice à la concentration et à la productivité.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
                
        <div class="trust__btn pt-[var(--spacing8)] px-[var(--spacing3)]  pb-[var(--spacing3)]">            <a
              href="
        #"
              class="button__primary text-[var(--text-link-medium)]"
              >Nous Joindre</a
            >
          </div>
      </div>
    </section>

    <section id="breathe__b">
      <div class="breathe__b-container">
        <div class="breathe__b-content px-[var(--spacing8)] py-[var(--spacing9)] flex flex-row justify-end">
          <div class="breathe__b-card w-5/12 px-[var(--spacing3)] py-[var(--spacing6)] flex flex-col justify-center items-start">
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
/* utilities */
h1 {
  color: hsl(211, 67%, 35%);
}

.hero__btn {
  a.button__primary {
    background-color: hsl(54, 60%, 36%);
  }

  a.button__secondary {
    border: 1px solid transparent;
  }
}

/* hero section */
.hero__container {
  width: 100%;
  height: 41.625rem;
}

.hero__content {
  width: 100%;
  height: 100%;
  padding : var(--spacing1) var(--spacing7) 0; 
  background: url("../assets/images/hero-drone-cleaning-1.jpg") no-repeat -40% 30%/cover;

  .hero__profile-2  {
  position:absolute;
  top: 14.5%;
  right: -11.5%;
  width:80%;
  height:85%;
  background: url("../assets/images/hero-image-without-background.png") no-repeat  center 28%/cover;
}
}

.hero__profile-2  {
  position:absolute;
  width:60%;
  height:100%;
}

/* mission section */
.mission__container {
  width: 100%;
  height: max-content;
  padding: 5.85rem 0 5.5125rem;
}

.mission__profile  {
  z-index: 2;

  .mission__profile-shadow {
    position: absolute;
    top: 2.5rem;
    left: 0rem;
    width: 100%;
    height: 90%;
    background-color: hsl(15, 23%, 42%);
    border-radius: 24px;
    opacity: 1;
    z-index: -1;
  }

  .mission__profile-img {
  width: 100%;
  aspect-ratio: 16/14;
  background: url("../assets/images/joergelman-secretary-338561_1280.jpg")
    no-repeat center/cover;
    border-radius: 16px;
}
}



/* services */
.services__container {
  width: 100%;
  height: max-content;
  padding-top : 5.4rem;
  background-color: var(--bg-tertiary);
}

.service__cards {
 display: grid;
 grid-template-columns: repeat(3, minmax(280px, 1fr));
 grid-template-rows: 19.35rem 12.15rem;
 gap: var(--spacing6);

 .service__card {
  width: 100%;
  height: 100%;
  border-radius: 16px;
  box-shadow: 0px 0px 3px hsl(0, 0%, 60%);  

  .service__picture {
    width: 100%;
    height: 100%;
    border-top-left-radius: 16px;
    border-top-right-radius: 16px;
    background: url("../assets/images/surprising_media-building-9192241_1920.jpg") no-repeat center/cover;
  }
  #service__picture-one {
    background: url("../assets/images/surprising_media-building-9192241_1920.jpg") no-repeat center/cover;
  }
  #service__picture-two {
    background: url("../assets/images/jotoler-steel-4395773_1280.jpg") no-repeat center/cover;
  }
  #service__picture-three {
    background: url("../assets/images/jsgarnerauthor-stairwell-2421782_1920.jpg") no-repeat center/cover;
  }
 }
}

/* testimonials */

.testimonials__container {
width: 100%;
height: max-content;
padding-top : 5.4rem;
}

.testimonial__cards {
  display: grid;
  /* grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); */
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 2.7rem 25.65rem 7.65rem;
  grid-auto-rows: auto auto auto;
  gap: var(--spacing6);
  /*border: 1px solid var(--text-secondary);*/
  box-shadow : 0px 0px 2px var(--bg-secondary);
  border-radius: 16px;

  .testimonial__card {
    padding: var(--spacing3);
    display: grid;
    grid-template-rows: subgrid;
    grid-row: 1/ span 3;
  }
}

/* breathe a section */
.breathe__a-container  {
  width: 100%;
  height: 20.25rem;
     background-color:var(--bg-secondary);
}

/* trust */
.trust__container {
  width: 100%;
  height: max-content;
  padding-top : 6.3rem;
  padding-bottom: 5.85rem;
}

.trust__grid {
    margin: 0 auto;
    display: grid;
    grid-template-areas:
      "benefit-1 benefit-1 benefit-2 benefit-2"
      "benefit-1 benefit-1 benefit-3 benefit-3";
    gap: 1.35rem;
    grid-template-columns: 22% 22% 24% 24%;
    grid-template-rows: auto auto;
    place-content: center center;
  }

  #benefit__item1 {
    grid-column: 1 / span 2;
    grid-row: 1 / span 2;
  }

  #benefit__item2 {
    grid-column: 3 / span 2;
    grid-row: 1 / span 1;
  }

  #benefit__item3 {
    grid-column: 3 / span 2;
    grid-row: 2 / span 1;
  }

/* breathe b section */
.breathe__b-container {
  width: 100%;
  height: 38.7rem;
  


  .breathe__b-content {
    width: 100%;
    height:100%;
    background-image: url("../assets/images/drone-tall-building-1.jpg")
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
  background: url("../assets/images/team-cleaned-building.jpg")
    no-repeat center/cover;
    border-radius: 24px;
}

.reinforcement__desc {
  width: 96%;
  text-align: left;
}
</style>
