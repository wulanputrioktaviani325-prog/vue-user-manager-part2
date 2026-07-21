<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const name = ref('')
const email = ref('')
const role = ref('User')

const handleSubmit = () => {
  // Sementara tampilkan alert, nanti bisa dihubungkan ke API/State
  alert(`User "${name.value}" berhasil ditambahkan!`)
  
  // Kembali ke halaman daftar user
  router.push('/')
}
</script>

<template>
  <div class="max-w-md mx-auto bg-white p-6 rounded-xl shadow-md">
    <h2 class="text-xl font-bold text-gray-800 mb-6">Tambah Pengguna Baru</h2>

    <form @submit.prevent="handleSubmit" class="space-y-4">
      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Nama Lengkap</label>
        <input 
          v-model="name" 
          type="text" 
          required 
          placeholder="Masukkan nama" 
          class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none text-sm"
        />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
        <input 
          v-model="email" 
          type="email" 
          required 
          placeholder="nama@example.com" 
          class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none text-sm"
        />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Role</label>
        <select 
          v-model="role" 
          class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none text-sm bg-white"
        >
          <option value="User">User</option>
          <option value="Admin">Admin</option>
        </select>
      </div>

      <div class="flex justify-end gap-2 pt-4">
        <router-link 
          to="/" 
          class="px-4 py-2 border rounded-lg text-sm text-gray-600 hover:bg-gray-100 transition"
        >
          Batal
        </router-link>
        <button 
          type="submit" 
          class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded-lg text-sm font-medium transition"
        >
          Simpan
        </button>
      </div>
    </form>
  </div>
</template>