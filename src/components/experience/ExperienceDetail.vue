<template>
  <div class="experience-details" v-if="experience">
    <img v-if="experience.image" :src="imageUrl(experience.image)" :alt="experience.name"/>
    <h2>{{ experience.name }}</h2>
    <p>{{ experience.description }}</p>
  </div>
  <div v-else>
    <p>Experience not found.</p>
  </div>
</template>

<script>
import countries from '@/data.json'

export default {
  name: 'ExperienceDetail',
  props: {
    countrySlug: {
      type: String,
      required: true
    },
    experienceSlug: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      experience: null
    }
  },
  created() {
    this.loadExperience()
  },
  watch: {
    countrySlug: 'loadExperience',
    experienceSlug: 'loadExperience'
  },
  methods: {
    loadExperience() {
      const country = countries.destinations.find(country => country.slug === this.countrySlug)
      if (country && country.experiences) {
        this.experience = country.experiences.find(experience => experience.slug === this.experienceSlug)
      }
    },
    imageUrl(image) {
      return `/images/${image}`
    }
  }
}
</script>
