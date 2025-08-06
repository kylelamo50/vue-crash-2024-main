<script setup>
import Hero from '@/components/Hero.vue'
import HomeCards from '@/components/HomeCards.vue'
import JobListings from '@/components/JobListings.vue'

</script>

<template>
    <Hero title="Lamo First Vue" subtitle="Test"/>
    <HomeCards/>
    <JobListings :limit="3" :show-button="true"/>  <!-- Limit the number of jobs displayed. Since it is a number you need the colon : -->
</template>