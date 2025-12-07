<template>
  <NuxtLayout name="main">
    <div class="h-screen flex flex-col overflow-hidden">
      <h1 class="font-hector text-3xl font-semibold text-white flex-shrink-0">
        {{ $t("notifications.title") }}
      </h1>
      <div class="pt-2 flex-1 flex overflow-hidden w-full mx-auto">
        <!-- Left Column - Categories -->
        <div class="w-[314px] flex-shrink-0 pr-2 border-r border-gray-700 overflow-y-auto">
          <NotificationCategories
            class="mt-6"
            :categories="categories"
            :active-category-id="activeCategoryId"
            @update:active-category-id="activeCategoryId = $event"
          />
        </div>

        <!-- Right Column - Notifications Content -->
        <div class="flex-1 flex flex-col min-w-0 pl-6 overflow-y-auto">
          <!-- Tabs -->
          <NotificationTabs
            :tabs="tabs"
            :active-tab="activeTab"
            @update:active-tab="activeTab = $event"
            class="flex-shrink-0"
          />

          <!-- Notifications Groups -->
          <div class="mt-6">
            <NotificationDateGroup
              v-for="(group, date) in groupedNotifications"
              :key="date"
              :date="date"
              :notifications="group"
            />
          </div>
        </div>
      </div>
    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
import NotificationTabs from "~/features/notifications/NotificationTabs.vue";
import NotificationDateGroup from "~/features/notifications/NotificationDateGroup.vue";
import NotificationCategories from "~/features/notifications/NotificationCategories.vue";

const { t } = useI18n();

const activeTab = ref("all");
const activeCategoryId = ref("barcode");

const tabs = [
  {
    id: "all",
    label: t("notifications.all"),
  },
  {
    id: "updates",
    label: t("notifications.updates"),
  },
  {
    id: "news",
    label: t("notifications.news"),
  },
];

// Categories
const categories = [
  {
    id: "barcode",
    label: t("sidebar.barcodes"),
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    email: "user@example.com",
    date: "03/22",
    rating: 5,
  },
  {
    id: "mrz",
    label: t("sidebar.mrz"),
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    email: "user@example.com",
    date: "03/22",
    rating: 4,
  },
  {
    id: "verification-test",
    label: "Verification Test",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    email: "user@example.com",
    date: "03/22",
    badgeCount: 4,
    rating: 5,
  },
  {
    id: "lookup",
    label: "Lookup",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    email: "user@example.com",
    date: "03/22",
    badgeCount: 4,
    rating: 3,
  },
  {
    id: "photo-generator",
    label: "Photo Generator",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    email: "user@example.com",
    date: "03/22",
    badgeCount: 4,
    rating: 4,
  },
  {
    id: "exif-removal",
    label: "EXIF Removal",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    email: "user@example.com",
    date: "03/22",
    rating: 5,
  },
  {
    id: "support",
    label: t("sidebar.help"),
    icon: "/_nuxt/assets/svg/dark/help.svg",
    email: "user@example.com",
    date: "03/22",
    rating: 4,
  },
  {
    id: "referral",
    label: t("sidebar.referral"),
    icon: "/_nuxt/assets/svg/dark/referral.svg",
    email: "user@example.com",
    date: "03/22",
    rating: 5,
  },
  {
    id: "store",
    label: t("sidebar.store_orders"),
    icon: "/_nuxt/assets/svg/dark/store-orders.svg",
    email: "user@example.com",
    date: "03/22",
    rating: 3,
  },
];

// Mock notifications data with multiple months and categories
const notifications = ref([
  // March 2025 - Barcode
  {
    id: "1",
    title: "Oracle Security Update: New Features Added",
    time: "12:03",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  {
    id: "2",
    title: "Special Promo: Complete Verification for Bonus",
    time: "11:45",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "barcode",
  },
  {
    id: "3",
    title: "New Barcode Generation Feature Available",
    time: "15:20",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "barcode",
  },
  {
    id: "4",
    title: "Barcode Scanner Performance Improvements",
    time: "09:30",
    date: "2025-03-18",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  {
    id: "5",
    title: "PDF417 Encoding Algorithm Updated",
    time: "14:15",
    date: "2025-03-15",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  {
    id: "6",
    title: "Barcode Validation System Enhanced",
    time: "16:45",
    date: "2025-03-12",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  {
    id: "7",
    title: "New Barcode Templates Released",
    time: "10:20",
    date: "2025-03-10",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "barcode",
  },
  
  // March 2025 - MRZ
  {
    id: "8",
    title: "MRZ Scanner Update: Improved Accuracy",
    time: "16:00",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  {
    id: "9",
    title: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
    time: "10:30",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  {
    id: "10",
    title: "MRZ Data Extraction Enhanced",
    time: "13:25",
    date: "2025-03-17",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  {
    id: "11",
    title: "New MRZ Format Support Added",
    time: "11:10",
    date: "2025-03-14",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "news",
    categoryId: "mrz",
  },
  {
    id: "12",
    title: "MRZ Verification System Updated",
    time: "15:40",
    date: "2025-03-11",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  
  // March 2025 - Verification Test
  {
    id: "13",
    title: "System Maintenance Scheduled",
    time: "09:15",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "verification-test",
  },
  {
    id: "14",
    title: "Verification Test Results Available",
    time: "08:45",
    date: "2025-03-19",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "verification-test",
  },
  {
    id: "15",
    title: "New Verification Protocols Implemented",
    time: "12:50",
    date: "2025-03-16",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "verification-test",
  },
  {
    id: "16",
    title: "Verification Test Framework Updated",
    time: "14:30",
    date: "2025-03-13",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "verification-test",
  },
  
  // March 2025 - Lookup
  {
    id: "17",
    title: "Wallet Update: Enhanced Security Features",
    time: "14:10",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "lookup",
  },
  {
    id: "18",
    title: "Lookup Database Expanded",
    time: "11:55",
    date: "2025-03-19",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "lookup",
  },
  {
    id: "19",
    title: "Advanced Lookup Features Released",
    time: "13:20",
    date: "2025-03-17",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "lookup",
  },
  
  // March 2025 - Photo Generator
  {
    id: "20",
    title: "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    time: "13:45",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "photo-generator",
  },
  {
    id: "21",
    title: "Photo Generator AI Improvements",
    time: "10:15",
    date: "2025-03-18",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "photo-generator",
  },
  {
    id: "22",
    title: "New Photo Templates Added",
    time: "15:00",
    date: "2025-03-16",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "photo-generator",
  },
  
  // March 2025 - EXIF Removal
  {
    id: "23",
    title: "EXIF Data Removal Tool Enhanced",
    time: "17:15",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "exif-removal",
  },
  {
    id: "24",
    title: "EXIF Removal Speed Improved",
    time: "09:20",
    date: "2025-03-19",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "exif-removal",
  },
  
  // March 2025 - Support
  {
    id: "25",
    title: "Support Team Availability Extended",
    time: "08:30",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/help.svg",
    type: "news",
    categoryId: "support",
  },
  {
    id: "26",
    title: "New Support Documentation Added",
    time: "12:00",
    date: "2025-03-18",
    icon: "/_nuxt/assets/svg/dark/help.svg",
    type: "news",
    categoryId: "support",
  },
  
  // March 2025 - Referral
  {
    id: "27",
    title: "Referral Program: Earn More Rewards",
    time: "12:30",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/referral.svg",
    type: "news",
    categoryId: "referral",
  },
  {
    id: "28",
    title: "Referral Bonus Campaign Started",
    time: "14:45",
    date: "2025-03-17",
    icon: "/_nuxt/assets/svg/dark/referral.svg",
    type: "news",
    categoryId: "referral",
  },
  {
    id: "29",
    title: "Referral Rewards System Updated",
    time: "11:30",
    date: "2025-03-15",
    icon: "/_nuxt/assets/svg/dark/referral.svg",
    type: "update",
    categoryId: "referral",
  },
  
  // March 2025 - Store
  {
    id: "30",
    title: "New Store Items Available",
    time: "16:20",
    date: "2025-03-20",
    icon: "/_nuxt/assets/svg/dark/store-orders.svg",
    type: "news",
    categoryId: "store",
  },
  {
    id: "31",
    title: "Store Order Processing Improved",
    time: "13:10",
    date: "2025-03-19",
    icon: "/_nuxt/assets/svg/dark/store-orders.svg",
    type: "update",
    categoryId: "store",
  },
  
  // February 2025 - Barcode
  {
    id: "32",
    title: "Barcode API Version 2.0 Released",
    time: "10:00",
    date: "2025-02-25",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "barcode",
  },
  {
    id: "33",
    title: "Barcode Generator Updates",
    time: "14:30",
    date: "2025-02-22",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  {
    id: "34",
    title: "New Barcode Formats Supported",
    time: "11:15",
    date: "2025-02-18",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  
  // February 2025 - MRZ
  {
    id: "35",
    title: "MRZ Scanner Accuracy Improvements",
    time: "09:45",
    date: "2025-02-24",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  {
    id: "36",
    title: "MRZ Data Processing Enhanced",
    time: "15:25",
    date: "2025-02-20",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  
  // February 2025 - Verification Test
  {
    id: "37",
    title: "Verification Test Suite Updated",
    time: "12:40",
    date: "2025-02-23",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "verification-test",
  },
  
  // February 2025 - Referral
  {
    id: "38",
    title: "Referral Program Launch",
    time: "10:50",
    date: "2025-02-19",
    icon: "/_nuxt/assets/svg/dark/referral.svg",
    type: "news",
    categoryId: "referral",
  },
  
  // January 2025 - Barcode
  {
    id: "39",
    title: "Barcode Generation System Overhaul",
    time: "13:20",
    date: "2025-01-28",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "update",
    categoryId: "barcode",
  },
  {
    id: "40",
    title: "Barcode Scanner Mobile App Released",
    time: "16:10",
    date: "2025-01-25",
    icon: "/_nuxt/assets/svg/dark/barcodes.svg",
    type: "news",
    categoryId: "barcode",
  },
  
  // January 2025 - MRZ
  {
    id: "41",
    title: "MRZ Support for New Countries",
    time: "11:40",
    date: "2025-01-22",
    icon: "/_nuxt/assets/svg/dark/mrz.svg",
    type: "update",
    categoryId: "mrz",
  },
  
  // January 2025 - Store
  {
    id: "42",
    title: "Store Platform Migration Complete",
    time: "14:00",
    date: "2025-01-20",
    icon: "/_nuxt/assets/svg/dark/store-orders.svg",
    type: "update",
    categoryId: "store",
  },
]);

const filteredNotifications = computed(() => {
  let filtered = notifications.value;

  // Filter by category
  filtered = filtered.filter(
    (n) => n.categoryId === activeCategoryId.value
  );

  // Filter by tab
  if (activeTab.value !== "all") {
    filtered = filtered.filter(
      (n) => n.type === activeTab.value
    );
  }

  return filtered;
});

const groupedNotifications = computed(() => {
  const groups: Record<string, any[]> = {};
  
  filteredNotifications.value.forEach((notification) => {
    const date = notification.date;
    if (!groups[date]) {
      groups[date] = [];
    }
    groups[date].push({
      title: notification.title,
      time: notification.time,
      icon: notification.icon,
      onClick: () => {
        console.log("Notification clicked:", notification.id);
      },
    });
  });

  return groups;
});
</script>