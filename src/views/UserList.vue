<script setup>
import { ref } from 'vue'

// Data dummy pengguna
const users = ref([
  { id: 1, name: 'Ahmad Fauzi', email: 'ahmad@example.com', role: 'Admin' },
  { id: 2, name: 'Siti Rahma', email: 'siti@example.com', role: 'User' },
  { id: 3, name: 'Budi Santoso', email: 'budi@example.com', role: 'User' }
])

const deleteUser = (id) => {
  users.value = users.value.filter(user => user.id !== id)
}
</script>

<template>
  <div class="bg-white p-6 rounded-xl shadow-md">
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-xl font-bold text-gray-800">Daftar Pengguna</h2>
      <router-link 
        to="/add" 
        class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg text-sm font-medium transition"
      >
        + Tambah User Baru
      </router-link>
    </div>

    <!-- Tabel User -->
    <div class="overflow-x-auto">
      <table class="w-full text-left border-collapse">
        <thead>
          <tr class="bg-gray-100 border-b text-gray-600 text-sm">
            <th class="p-3">ID</th>
            <th class="p-3">Nama</th>
            <th class="p-3">Email</th>
            <th class="p-3">Role</th>
            <th class="p-3 text-center">Aksi</th>
          </tr>
        </thead>
        <tbody>
          <tr 
            v-for="user in users" 
            :key="user.id" 
            class="border-b hover:bg-gray-50 text-sm text-gray-700"
          >
            <td class="p-3 font-semibold">{{ user.id }}</td>
            <td class="p-3">{{ user.name }}</td>
            <td class="p-3">{{ user.email }}</td>
            <td class="p-3">
              <span 
                :class="user.role === 'Admin' ? 'bg-purple-100 text-purple-700' : 'bg-green-100 text-green-700'"
                class="px-2 py-1 rounded-full text-xs font-semibold"
              >
                {{ user.role }}
              </span>
            </td>
            <td class="p-3 text-center">
              <button 
                @click="deleteUser(user.id)" 
                class="bg-red-500 hover:bg-red-600 text-white px-3 py-1 rounded text-xs transition"
              >
                Hapus
              </button>
            </td>
          </tr>
          <tr v-if="users.length === 0">
            <td colspan="5" class="text-center p-4 text-gray-500">
              Belum ada data pengguna.
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>