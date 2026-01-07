<template>
    <div class="min-h-screen flex flex-col items-center justify-center  text-center px-4" style="font-family: 'Prompt', sans-serif;">
   
    <!-- เนื้อหา -->
    <main class="w-full px-10 py-10 bg-white mt-6 pt-24 rounded-none shadow-none">
      <h2 class="text-xl font-semibold mb-4 text-gray-800">
        ยินดีต้อนรับเข้าสู่ระบบประเมินบุคลากร
      </h2>

      <p class="text-gray-600">
        ระบบนี้ถูกออกแบบมาเพื่อให้ผู้บริหารและบุคลากรสามารถประเมินผลการปฏิบัติงานได้อย่างสะดวก
        สามารถกรอกแบบประเมิน ดูรายงาน และสรุปผลคะแนนได้ในที่เดียว
      </p>
      <button @click="profile" 
        class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded transition duration-300 ease-in-out shadow-lg"
      >
        ไปที่หน้า Profile
      </button>


    </main>
  </div>
    </template>
<script>
import Profilepange from '../panges/ProfilePage.vue';

export default {
  name: "Main",
    methods: {
        profile() {
            this.$router.push('/profile'); 
        }
    }
};
</script>