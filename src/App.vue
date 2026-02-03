<script setup>
import ProfileCard from "./components/ProfileCard.vue";

import banner from "./assets/me/banner.png";
import profile from "./assets/me/profile.png";

import chayanonProfile from "./assets/chayanon/profile.png";
import chayanonBanner from "./assets/chayanon/banner.png"

import sakdichotProfile from "./assets/sakdichot/profile.png";
import sakdichotBanner from "./assets/sakdichot/banner.png";


const profiles = [
  {
    name: "Chayanon Maksarakarm",
    profileImg: chayanonProfile,
    banner: chayanonBanner,
    followers: "10",
    following: "100M",
    projects: "10+",
    description: "I love Shrimp 🦐",
    socials: [
      {
        name: "ig",
        link: "https://www.instagram.com/x7matt",
      },
    ],
  },
  {
    name: "Kittihengcharoen Chaemprasert",
    profileImg: profile,
    banner: banner,
    followers: "-1",
    following: "100M",
    projects: "10+",
    description: "KMUTT, BKK",
    socials: [
      {
        name: "ig",
        link: "https://www.instagram.com/kinnom_1",
      },
      {
        name: "github",
        link: "https://github.com/kittihengcharoen-064",
      },
    ],
  },
  {
    name: "Sakdichot Hanruangdej",
    profileImg: sakdichotProfile,
    banner: sakdichotBanner,
    followers: "10B",
    following: "100M",
    projects: "10+",
    description: "IT - 67130500038",
    socials: [
      {
        name: "ig",
        link: "https://www.instagram.com/pxn_hxn",
      },
    ],
  },
];
</script>

<template>
  <div
    class="flex items-center flex-wrap justify-center gap-8 p-12 min-h-screen bg-linear-to-br from-blue-800 to-gray-800"
  >
    <ProfileCard
      v-for="profile in profiles"
      :background="profile.banner"
      :profile-img="profile.profileImg"
      :name="profile.name"
      :sub-heading="profile.description"
      :followers="profile.followers"
      :following="profile.following"
      :projects="profile.projects"
      :socials="profile.socials"
    />
  </div>
</template>

<style scoped></style>
