<script setup>
import { IconBrandGithub, IconBrandInstagram } from "@tabler/icons-vue";

defineProps([
  "profileImg",
  "name",
  "background",
  "subHeading",
  "followers",
  "following",
  "projects",
  "socials",
]);
</script>

<template>
  <div class="bg-white shadow-lg rounded-2xl w-115 text-center overflow-hidden hover:-translate-y-5 transition ease-linear">
    <div
      class="relative min-h-38 bg-cover bg-center"
      :style="'background-image: url(' + background + ')'"
    >
      <img
        :src="profileImg"
        alt="profile"
        class="size-32 absolute top-1/2 left-1/2 rounded-full object-cover object-center -translate-x-1/2 border-6 border-white"
      />
    </div>
    <div class="px-6 pt-20 pb-6">
      <h2 class="font-bold text-gray-800 text-2xl mb-2">{{ name }}</h2>
      <h3 class="text-gray-500 text-lg">{{ subHeading }}</h3>
    </div>
    <div
      class="p-6 border-y border-gray-200 flex text-center justify-center items-center"
    >
      <div class="px-5">
        <p class="text-sm text-gray-500 mb-2">Followers</p>
        <p class="font-bold text-3xl">{{ followers }}</p>
      </div>
      <div class="px-5">
        <p class="text-sm text-gray-500 mb-2">Following</p>
        <p class="font-bold text-3xl">{{ following }}</p>
      </div>
      <div class="px-5">
        <p class="text-sm text-gray-500 mb-2">Project</p>
        <p class="font-bold text-3xl">{{ projects }}</p>
      </div>
    </div>
    <div
      class="p-6 flex text-center justify-center items-center gap-2"
    >
      <a
        class="p-1 hover:text-blue-500 transition"
        v-for="social in socials"
        :href="social.link"
        target="_blank"
      >
        <IconBrandInstagram
          size="32"
          v-if="social.name.toLowerCase() === 'ig'"
        />
        <IconBrandGithub
          size="32"
          v-if="social.name.toLowerCase() === 'github'"
        />
      </a>
    </div>
  </div>
</template>
