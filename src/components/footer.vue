<!--
 * @FileDescription: 
 * @Author: jianguo Wang
 * @Date: 2023-12-14 15:29:31
 * @LastEditors: jianguo Wang
 * @LastEditTime: 2025-08-19 10:48:41
-->
<template>
  <div class="page-contain">
    <!-- <div class="footer-logo">
      <svg width="30" height="30" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M50 15L85 85H15L50 15Z" stroke="#00f2ff" stroke-width="8" stroke-linejoin="round"/>
        <path d="M50 35L70 75H30L50 35Z" fill="#00f2ff"/>
      </svg>
      <span class="logo-text">APEXIS</span>
    </div> -->
    <div class="footer-contain">
      <span class="footer-tip">©2025Apexis . All rights reserved.</span>
      <!-- <span class="footer-tip" @click="toyingsi" style="cursor: pointer">{{ $t("components.footer.342292-0") }}</span> -->
      <!-- <span class="footer-tip">{{ $t("components.footer.342292-1") }}</span> -->
    </div>
  </div>
</template>

<script>
export default {
  name: "headerPart",
  props: {
    msg: String,
  },
  methods: {
    toyingsi() {
      this.$router.push({ name: "agreement" });
    },
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style src="./footerCss/max.css" scoped></style>
<style src="./footerCss/middle.css" scoped></style>
<style src="./footerCss/flat.css" scoped></style>
<style src="./footerCss/min.css" scoped></style>
<style scoped>
.footer-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  opacity: 0.8;
}
.logo-text {
  margin-left: 10px;
  font-size: 20px;
  font-weight: 800;
  color: #fff;
  letter-spacing: 2px;
}
</style>
