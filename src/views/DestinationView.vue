<template>
  <div class="destination-view">
    <button @click="goBack">Go back</button>

    <h1>{{ country?.name }}</h1>
    <div class="destination-details">
      <p>{{ country?.description }}</p>
      <img v-if="country?.image" :src="imageUrl" :alt="country.name"/>
    </div>
    <ExperienceList
      v-if="country && country.experiences"
      :experiences="country.experiences"
      :countrySlug="$route.params.slug"
      :countryName="country.name"
    />
    <div v-if="!country">Destination not found.</div>
    <router-view v-if="$route.params.experienceSlug" :countrySlug="$route.params.slug" :experienceSlug="$route.params.experienceSlug"/>
  </div>
</template>

<script>
import countries from '@/data.json'
import ExperienceList from '@/components/experience/ExperienceList.vue'

export default {
  name: 'DestinationView',
  components: { ExperienceList },
  data() {
    return {
      country: null
    }
  },
  computed: {
    imageUrl() {
      return `/images/${this.country.image}`
    }
  },
  watch: {
    '$route.params.slug': {
      immediate: true,
      handler(newSlug) {
        this.country = countries.destinations.find(
          country => country.slug === newSlug
        )
      }
    }
  },
  methods: {
    goBack() {
      this.$router.back()
    }
  }
}
</script>
