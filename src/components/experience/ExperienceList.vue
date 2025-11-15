<template>
  <div class="experiences">
    <h2>Top experienes in {{ countryName }}</h2>
    <div class="cards">
      <div class="card" v-for="exp in experiences" :key="exp.slug">
        <RouterLink :to="experienceLink(exp.slug)">
          <img :src="imageUrl(exp.image)" :alt="exp.name" />
          <div class="card__text">{{ exp.name }}</div>
        </RouterLink>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ExperienceList',
  props: {
    experiences: {
      type: Array,
      required: true
    },
    countrySlug: {
      type: String,
      required: true
    },
    countryName: {
      type: String,
      required: true
    }
  },
  methods: {
    experienceLink(expSlug) {
      return `/destination/${this.countrySlug}/${expSlug}`
    },
    imageUrl(image) {
      return `/images/${image}`
    }
  }
}
</script>

