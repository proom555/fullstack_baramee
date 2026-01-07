<template>
  <div class="flex items-center justify-center min-h-screen bg-gray-100">
    <div class="w-full max-w-md p-8 bg-white rounded-lg shadow-md">
      <h2 class="text-2xl font-bold text-center mb-6">Login</h2>

      <form @submit.prevent="login" class="space-y-4">
        <div>
          <label for="username" class="block text-sm font-medium text-gray-700">Username</label>
          <input
            id="username"
            v-model="username"
            type="text"
            placeholder="Enter username"
            autocomplete="username"
            required
            class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
          />
        </div>

        <div>
          <label for="password" class="block text-sm font-medium text-gray-700">Password</label>
          <input
            id="password"
            v-model="password"
            type="password"
            placeholder="Enter password"
            autocomplete="current-password"
            required
            class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
          />
        </div>

        <button
          type="submit"
          class="w-full py-2 px-4 bg-blue-500 hover:bg-blue-600 text-white font-bold rounded-md shadow-sm transition-colors"
        >
          Login
        </button>
      </form>

      <p class="mt-4 text-center text-sm text-gray-600">
        ยังไม่มีบัญชี? 
        <router-link to="/signup" class="text-blue-500 hover:underline">สมัครสมาชิกที่นี่</router-link>
      </p>
    </div>
  </div>
</template>

<script>
import emitter from '../eventBus.js';

export default {
  name: "Login",
  data() {
    return {
      username: "",
      password: ""
    };
  },
  methods: {
    async login() {
      try {
        const res = await fetch("http://localhost:3000/login", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            username: this.username,
            password: this.password
          })
        });

        const data = await res.json();

        if (res.ok && data.token) {
          localStorage.setItem("token", data.token);
          localStorage.setItem("user", JSON.stringify(data.user));
          emitter.emit("userChanged", data.user); // แจ้ง parent component
          localStorage.setItem("username", data.user.username);
          localStorage.setItem("avatar", data.user.avatar);
          localStorage.setItem("role", data.user.role);

          if (data.user.role === "admin") {
            this.$router.push("/admin");
          } else if (data.user.role === "user") {
            this.$router.push("/");
          } else {
            alert("Unknown role");
          }
        } else {
          alert(data.error || "Login failed");
        }
      } catch (error) {
        console.error("Error during login:", error);
        alert("Something went wrong");
      }
    }
  }
};
</script>
