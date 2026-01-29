<template>
  <div class="w-full">
    <Navbar />

    <section id="Home">
      <Hero />
    </section>

    <section id="About">
      <About />
    </section>

    <!-- <section id="Benefit">
      <Benefit />
    </section> -->

    <section id="Building">
      <Building />
    </section>

    <!-- <section id="Metrics">
      <Metrics />
    </section> -->

    <section id="ChooseUs">
      <ChooseUs />
    </section>

    <section id="Testimonials">
      <Testimonials />
    </section>

    <!-- <section id="Blog">
      <Blog />
    </section> -->

    <Footer />
  </div>
</template>

<script setup>
import Navbar from '~/components/Navbar.vue';
import Hero from '~/components/Hero.vue';
import About from '~/components/About.vue';
import Building from '~/components/Building.vue';
import Benefit from '~/components/Benefit.vue';
import Metrics from '~/components/Metric.vue';
import ChooseUs from '~/components/Choose.vue';
import Testimonials from '~/components/Testimonials.vue';
import Blog from '~/components/Blog.vue';
import Footer from '~/components/Footer.vue';
useHead({
  title: 'staco online',
})

</script>
