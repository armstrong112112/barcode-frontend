<template>
  <NuxtLayout name="main">
    <div class="pt-2 h-full flex flex-col w-full mx-auto">
      <!-- Header -->
      <div class="flex justify-between items-center">
        <h1 class="font-hector text-3xl font-semibold text-white">
          {{ $t("verification-test.title") }}
        </h1>
        <Button
          color="white"
          text-color="dark"
          class="px-6 py-2 text-sm font-semibold"
          :on-click="handleCreateNew"
        >
          {{ $t("verification-test.create_new") }}
        </Button>
      </div>

      <!-- Sort By -->
      <Select
        :options="[t('verification-test.sort_by')]"
        class="max-w-[270px] w-full mt-9"
      />

      <!-- Verification Items Groups -->
      <div class="mt-9">
        <PhotoGeneratorDateGroup
          v-for="(group, date) in groupedVerificationItems"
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
import PhotoGeneratorDateGroup from "~/features/photo-generator/PhotoGeneratorDateGroup.vue";

const { t } = useI18n();
const router = useRouter();
const localePath = useLocalePath();

const handleCreateNew = () => {
  router.push(localePath("/verification-test/create"));
};

// Mock verification test items data
const verificationItems = ref([
  {
    id: "1",
    title: "Verification ID",
    status: "Success",
    time: "12:28 AM",
    date: "2025-04-15",
  },
  {
    id: "2",
    title: "Verification ID",
    status: "Ready",
    time: "12:28 AM",
    date: "2025-04-15",
  },
  {
    id: "3",
    title: "Verification ID",
    status: "Error",
    time: "12:28 AM",
    date: "2025-04-15",
  },
  {
    id: "4",
    title: "Verification ID",
    status: "Success",
    time: "12:28 AM",
    date: "2025-04-15",
  },
  {
    id: "5",
    title: "Verification ID",
    status: "Ready",
    time: "12:28 AM",
    date: "2025-04-15",
  },
  {
    id: "6",
    title: "Verification ID",
    status: "Error",
    time: "12:28 AM",
    date: "2025-04-15",
  },
]);

const groupedVerificationItems = computed(() => {
  const groups: Record<string, any[]> = {};
  
  verificationItems.value.forEach((item) => {
    const date = item.date;
    if (!groups[date]) {
      groups[date] = [];
    }
    groups[date].push({
      title: item.title,
      status: item.status,
      time: item.time,
      // icon: "/_nuxt/assets/svg/dark/barcodes.svg", // Using existing icon, can be replaced with verification-specific icon if available
      icon: "/_nuxt/assets/svg/dark/user-scan-svgrepo-com.svg", // Using existing icon, can be replaced with verification-specific icon if available
      onClick: () => {
        console.log("Verification Test item clicked:", item.id);
        // Navigate to details page
      },
    });
  });

  return groups;
});
</script>