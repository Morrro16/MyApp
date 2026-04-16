<template>
  <AppHeader />
  <Converter />
</template>

<script>
import axios from 'axios';
import { ref, onMounted } from 'vue';
import Converter from './components/ConverterValue.vue';
import AppHeader from './components/AppHeader.vue';

  export default {
    components: {
      Converter,
      AppHeader,
    }
  }
</script>

<style>
</style>