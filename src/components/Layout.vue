<template>
  <div class="min-h-screen bg-gray-100 font-sans">
    <!-- Navigation Bar -->
    <nav class="bg-blue-600 text-white shadow-md">
      <div class="max-w-4xl mx-auto px-4 py-4 flex justify-between items-center">
        <h1 class="text-xl font-bold flex items-center gap-2">
          👥 User Manager
        </h1>
        <div class="space-x-4">
          <router-link to="/" class="hover:underline font-medium">
            Daftar User
          </router-link>
          <router-link to="/add" class="hover:underline font-medium">
            + Tambah User
          </router-link>
        </div>
      </div>
    </nav>

    <!-- Main Content Area -->
    <main class="max-w-4xl mx-auto p-6">
      <slot />
    </main>
  </div>
</template>