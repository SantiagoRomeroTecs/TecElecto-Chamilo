<script setup>
import BaseAppLink from "../basecomponents/BaseAppLink.vue"
import { useSecurityStore } from "../../store/securityStore"

const securityStore = useSecurityStore()
const brandName = "Tec-Study"
const brandLogo = "/img/icons/TecStudyCropped.png"
</script>
<template>
  <div class="platform-logo">
    <BaseAppLink
      :aria-label="brandName"
      :title="brandName"
      :to="securityStore.user ? { name: 'Home' } : { name: 'Index' }"
    >
      <img
        class="platform-logo__image"
        :src="brandLogo"
        :alt="brandName"
      >
    </BaseAppLink>
  </div>
</template>
