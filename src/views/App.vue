<template>
  <v-app>
    <v-main>
      <AppComponent/>
      <HomeComponent/>
    </v-main>
  </v-app>
</template>

<script>
import AppComponent from '../components/AppComponent';
import HomeComponent from '../components/HomeComponent'

export default {
  name: 'App',

  components: {
    AppComponent,
    HomeComponent,
  },

  data: () => ({
    //
  }),
};
</script>
