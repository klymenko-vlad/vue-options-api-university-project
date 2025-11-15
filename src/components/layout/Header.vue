<template>
  <header>
    <nav id="nav">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink
        :class=" currentSlug === country.slug && 'router-link-active'"
        v-for="country in countries.destinations" :key="country.id"
        :to="`/destination/${country.slug}`">
        {{ country.name }}
      </RouterLink>
    </nav>
  </header>
</template>

<script>
import countries from '@/data.json'

export default {
  data() {
    return {
      countries
    }
  },
  computed: {
    currentSlug() {
      return this.$route.params.slug
    }
  }
}
</script>
