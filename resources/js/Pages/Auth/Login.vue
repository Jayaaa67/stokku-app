<script setup>
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';
import TextInput from '@/Components/TextInput.vue';
import { Head, useForm } from '@inertiajs/vue3';

defineProps({
    canResetPassword: {
        type: Boolean,
    },
    status: {
        type: String,
    },
});

const form = useForm({
    email: '',
    password: '',
    remember: false,
});

const submit = () => {
    form.post(route('login'), {
        onFinish: () => form.reset('password'),
    });
};
</script>

<template>
    <Head title="Log in" />

    <!-- 
      Struktur baru:
      1. Latar belakang biru yang memenuhi seluruh layar.
      2. Kartu login ditempatkan di tengah secara horizontal dan vertikal.
    -->
    <div class="flex min-h-screen items-center justify-center bg-blue-500 p-4">
        
        <!-- Kartu Login Utama dengan bayangan dan sudut membulat -->
        <div class="flex w-full max-w-4xl overflow-hidden rounded-2xl bg-white shadow-2xl">
            
            <!-- Kolom Kiri (Branding): Disembunyikan di layar kecil (mobile) -->
            <div class="hidden w-1/2 flex-col items-center justify-center bg-[#2E3A8A] p-12 text-white md:flex">
                <div class="text-center">
                    <!-- PENTING: Ganti 'src' dengan path logo Anda -->
                    <img 
                        src="https://placehold.co/150x150/FFFFFF/2E3A8A?text=BIP" 
                        alt="Company Logo" 
                        class="mx-auto mb-6 h-32 w-32 rounded-full"
                    />
                    <h1 class="text-3xl font-bold">Supplier - General Contractor - ICT</h1>
                    <p class="mt-2 text-lg">PT. Bhakti Inti Pratama</p>
                    <!-- Ikon Wrench (SVG) -->
                    <svg xmlns="http://www.w.org/2000/svg" class="mx-auto mt-8 h-12 w-12 text-gray-300" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                    </svg>
                </div>
            </div>

            <!-- Kolom Kanan (Form): Mengisi layar penuh di mobile, setengah di desktop -->
            <div class="w-full p-8 sm:p-12 md:w-1/2">
                <div class="mx-auto w-full max-w-sm">
                    <h2 class="mb-8 text-center text-4xl font-bold text-gray-800">Login</h2>

                    <div v-if="status" class="mb-4 text-sm font-medium text-green-600">
                        {{ status }}
                    </div>

                    <form @submit.prevent="submit">
                        <!-- Email Input -->
                        <div>
                            <InputLabel for="email" value="Email" class="text-left font-semibold text-gray-600" />
                            <TextInput
                                id="email"
                                type="email"
                                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500"
                                v-model="form.email"
                                required
                                autofocus
                                autocomplete="username"
                            />
                            <InputError class="mt-2" :message="form.errors.email" />
                        </div>

                        <!-- Password Input -->
                        <div class="mt-6">
                            <InputLabel for="password" value="Password" class="text-left font-semibold text-gray-600" />
                            <TextInput
                                id="password"
                                type="password"
                                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500"
                                v-model="form.password"
                                required
                                autocomplete="current-password"
                            />
                            <InputError class="mt-2" :message="form.errors.password" />
                        </div>

                        <!-- Tombol Masuk -->
                        <div class="mt-8">
                            <PrimaryButton
                                class="w-full justify-center bg-[#333333] py-3 text-lg hover:bg-gray-800 focus:bg-gray-800 active:bg-gray-900"
                                :class="{ 'opacity-25': form.processing }"
                                :disabled="form.processing"
                            >
                                Masuk
                            </PrimaryButton>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</template>

