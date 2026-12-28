<template>
  <template v-if="data">
    <Post :post="(data)"></Post>
  </template>
</template>

<script setup>
const route = useRoute();

const data = ref(null);

onMounted(async () => {
  const postId = route.query.id;
  const draftKey = route.query.draftKey;

  const result = await $fetch(
     `https://${useRuntimeConfig().public.microCMS.serviceDomain}.microcms.io/api/v1/posts/${postId}`,
    {
      headers: {
        'X-MICROCMS-API-KEY': useRuntimeConfig().public.microCMS.apiKey
      },
      query: {
        draftKey
      }
    }
  );

  data.value = result;
});

</script>