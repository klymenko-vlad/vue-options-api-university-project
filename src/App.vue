<template>
  <Header/>

  <div class="container">
    <RouterView/>
  </div>
</template>

<script>
import {defineComponent} from "vue";
import Header from "@/components/layout/Header.vue";

export default defineComponent({
  components: {Header}
})

</script>
