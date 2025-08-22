<template>
  <div
    class="w-screen h-screen bg-gradient-to-br from-gray-900 via-purple-900 to-violet-900"
  >
    <div class="flex justify-center pt-4">
      <Avatar />
    </div>

    <div class="text-center text-white text-xl font-medium mt-2 pb-4">
      <h1>Compugaming</h1>
      <h1>Gaming & Technology</h1>
    </div>

    <div class="flex flex-col items-center px-4">
      <div
        v-for="(link, idx) in links"
        :key="idx"
        class="bg-white flex items-center w-full mx-4 max-w-md p-4 rounded-full shadow-lg shadow-purple-500 cursor-pointer mt-6 hover:shadow-xl hover:scale-105 transition-all duration-200"
        @click="goToLink(link.link)"
      >
        <Icon
          :name="`mdi:${link.icon}`"
          class="mr-4"
          size="32"
          color="tomato"
        />
        <p class="font-bold flex-1 text-center">{{ link.text }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
useHead({
  title: "Compugaming - Gaming & Technology Links",
});

const links = [
  {
    link: "https://www.youtube.com",
    text: "YouTube Channel",
    icon: "youtube",
  },
  {
    link: "https://www.instagram.com",
    text: "Instagram",
    icon: "instagram",
  },
  {
    link: "https://www.linkedin.com",
    text: "LinkedIn",
    icon: "linkedin",
  },
  {
    link: "https://www.twitch.tv",
    text: "Twitch",
    icon: "twitch",
  },
  {
    link: "https://discord.com",
    text: "Discord Community",
    icon: "discord",
  },
];

const goToLink = (url) => {
  window.open(url, "_blank");
};
</script>
