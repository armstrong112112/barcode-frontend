<template>
  <NuxtLayout name="main">
    <div class="pt-2 h-full flex flex-col w-full mx-auto">
      <!-- Header -->
      <div class="flex justify-between items-center">
        <h1 class="font-hector text-3xl font-semibold">
          {{ $t("mrz.title") }}
        </h1>
        <Button
          color="white"
          text-color="dark"
          class="px-6 py-2 text-sm font-semibold"
          :on-click="handleCreateNew"
        >
          {{ $t("mrz.create_new") }}
        </Button>
      </div>

      <!-- Sort By -->
      <Select
        :options="[t('mrz.sort_by')]"
        class="max-w-[270px] w-full mt-9"
      />

      <!-- MRZ Items Groups -->
      <div class="mt-9">
        <MRZDateGroup
          v-for="(group, date) in groupedMRZItems"
          :key="date"
          :date="date"
          :items="group"
        />
      </div>
    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
import Select from "~/shared/ui/Select.vue";
import Button from "~/shared/ui/Button.vue";
import MRZDateGroup from "~/features/mrz/MRZDateGroup.vue";

const { t } = useI18n();
const router = useRouter();
const localePath = useLocalePath();

const handleCreateNew = () => {
  console.log("Create new MRZ");
  // Navigate to create MRZ page or open modal
};

// Mock MRZ items data
const mrzItems = ref([
  {
    id: "1",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    // icon: "/_nuxt/assets/svg/white/mrz.svg",
  },
  {
    id: "2",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
  {
    id: "3",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
  {
    id: "4",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
  {
    id: "5",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
  {
    id: "6",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
  {
    id: "7",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
  {
    id: "8",
    identifier: "MRZ #958185_SMITH_MA",
    time: "12:28 AM",
    date: "2025-04-15",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
  },
]);

const groupedMRZItems = computed(() => {
  const groups: Record<string, any[]> = {};
  
  mrzItems.value.forEach((item) => {
    const date = item.date;
    if (!groups[date]) {
      groups[date] = [];
    }
    groups[date].push({
      identifier: item.identifier,
      time: item.time,
      icon: item.icon,
      onClick: () => {
        router.push(localePath('/mrz/details'));
      },
    });
  });

  return groups;
});
</script>
