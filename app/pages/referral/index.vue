<template>
  <NuxtLayout name="main">
    <div class="pt-2 h-full flex flex-col w-full mx-auto relative">
      <h1 class="font-hector text-3xl font-semibold">
        {{ $t("referral.title") }}
      </h1>
      <div class="mt-[38px] w-full flex gap-4 mobile:flex-col">
        <ReferralBalanceBlock
          :top-section="topSection"
          :bottom-section="bottomSection"
          container-class="flex-1 w-full"
        />
        <ReferralStatsBlock
          :total-label="statsBlock.totalLabel"
          :total-count="statsBlock.totalCount"
          :levels="statsBlock.levels"
          container-class="flex-1 w-full"
        />
      </div>
      <div class="mt-4 w-full">
        <ReferralProgramCard
          :title="programCard.title"
          :commission-rules="programCard.commissionRules"
          :referral-link="programCard.referralLink"
          :copy-button-text="programCard.copyButtonText"
          container-class="w-full"
        />
      </div>
    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
import ReferralBalanceBlock from "~/features/referral/ReferralBalanceBlock.vue";
import ReferralStatsBlock from "~/features/referral/ReferralStatsBlock.vue";
import ReferralProgramCard from "~/features/referral/ReferralProgramCard.vue";
import { useMoneyFormatting } from "~/shared/composables/useMoneyFormatting";

const { t } = useI18n();
const router = useRouter();
const localePath = useLocalePath();
const { formatTotalBalance } = useMoneyFormatting();

// Mock data - в реальном приложении это будет приходить из API
const totallyEarned = 1000;
const unclaimedBalance = 600;

const topSection = {
  label: t("referral.totally_earned"),
  value: formatTotalBalance(totallyEarned, "USD"),
};

const bottomSection = {
  label: t("referral.unclaimed_balance"),
  value: formatTotalBalance(unclaimedBalance, "USD"),
  buttonText: t("referral.transfer"),
  buttonColor: "white" as const,
  buttonTextColor: "dark" as const,
  onButtonClick: () => {
    router.push(localePath("/referral/transfer"));
  },
};

// Mock data для статистики рефералов
const statsBlock = {
  totalLabel: t("referral.totally_invited"),
  totalCount: "321",
  levels: [
    {
      label: t("referral.level_1_referrals"),
      count: "100",
      showInfoIcon: true,
      infoText: "Level 1 referrals info",
    },
    {
      label: t("referral.level_2_referrals"),
      count: "100",
      showInfoIcon: true,
      infoText: "Level 2 referrals info",
    },
    {
      label: t("referral.level_3_referrals"),
      count: "121",
      showInfoIcon: true,
      infoText: "Level 3 referrals info",
    },
  ],
};

// Mock data для карточки реферальной программы
const programCard = {
  title: t("referral.program_title"),
  commissionRules: [
    t("referral.rule_1"),
    t("referral.rule_2"),
    t("referral.rule_3"),
  ],
  referralLink: "Https/:www.Linkhere2909302",
  copyButtonText: t("referral.copy"),
};
</script>
