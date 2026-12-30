<script setup lang="ts">
const {$listen} = useNuxtApp()
$listen('reload-spec', load)

const specs = ref()
async function load(){
  specs.value = await useNuxtApp().$GET(`/admin/specs`)
}
onMounted(load)
</script>

<template lang="pug">
  div(v-if='specs')
    table
      tbody
        tr
          th ID
          th Название
          th Дата
          th Cоздатель
        tr.cursor-pointer(v-for="spec in specs" @click="navigateTo(`/spec/${spec.id}`)")
          td {{ spec.id }}
          td {{ spec.name }}
          td {{ spec.date }}
          td {{ spec.user.email }}

</template>

<style scoped>

</style>