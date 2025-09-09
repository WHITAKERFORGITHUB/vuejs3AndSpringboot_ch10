<script setup>
import Header from '@/components/Header.vue';
import Footer from '@/components/Footer.vue';
import { useAccountStore } from '@/stores/account';
import { useRoute } from 'vue-router';
import { watch } from 'vue';
import {check} from "@/services/accountService";

// 계정스토어
const accouontStore = useAccountStore();
// 라우트객체
const route = useRoute();

// 로그인 여부확인
const checkAccount = async () => {
  // 395p
  const res = await check();

  if(res.status === 200) {
    accouontStore.setChecked(true);
    accouontStore.setLoggedIn(res.data === true);
  } else {
    accouontStore.setChecked(false)
  }
};

// 커스텀 생성 훅 
(async function onCreated() {
  await checkAccount();
})();
// 라우트 경로가 바뀔 때마다 로그인 여부를 확인
watch(()=> route.path, () => {
  checkAccount();
});

</script>

<template>
  <Header/>
  <main>
    <router-view/>  
  </main>
  <Footer/>
</template>


