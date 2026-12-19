<template>
  <section class="postframe post">
    <h1 class="textarea">Tags</h1>

    <v-layout
      column
    >
      <v-container>
        <v-row>
          <v-col
             cols="12" 
             align="center"
          >
          <v-chip
            v-for="(t, index) in tag"
            :key="index"
            :to="'/tags/' + t.id + '/'"
            label
            prepend-icon="mdi-tag-outline"
          >
            {{ t.name }}
          </v-chip>

          </v-col>
        </v-row>
      </v-container>
    </v-layout>

    <v-breadcrumbs :items="(breadcrumbs)" style="padding:30px 5px 30px 5px;"></v-breadcrumbs>
  </section>
</template>

<script setup lang="ts">
interface Props{
  tag : any
}

const { tag } = defineProps<Props>();

const breadcrumbs: any = [
  {
    title: "Home",
    disabled: false,
    href: "/"
  },
  {
    title: "Tags",
    disabled: true,
    href: ""
  },
]
</script>