<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

defineProps({
    products: Array,
});

const deleteProduct = (id) => {
    if (confirm('Are you sure you want to delete this product?')) {
        useForm({}).delete(route('products.destroy', id));
    }
};
</script>

<template>
    <Head title="Products" />

    <AuthenticatedLayout>
        <template #header>
            <div class="flex justify-between items-center">
                <h2 class="font-semibold text-xl text-gray-800 leading-tight">My Products</h2>
                <Link
                    :href="route('products.create')"
                    class="inline-flex items-center px-4 py-2 bg-green-600 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest hover:bg-green-700"
                >
                    Add New Product
                </Link>
            </div>
        </template>

        <div class="py-12">
            <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
                <div class="bg-white overflow-hidden shadow-sm sm:rounded-lg">
                    <div class="p-6 text-gray-900">
                        <div v-if="products.length === 0" class="text-center py-8">
                            <p class="text-gray-500">No products yet. Create your first product!</p>
                        </div>

                        <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                            <div
                                v-for="product in products"
                                :key="product.id"
                                class="border rounded-lg p-4 shadow hover:shadow-lg transition"
                            >
                                <div v-if="product.image_url" class="mb-4">
                                    <img :src="product.image_url" :alt="product.name" class="w-full h-48 object-cover rounded">
                                </div>
                                <h3 class="text-lg font-bold mb-2">{{ product.name }}</h3>
                                <p class="text-gray-600 mb-2 text-sm">{{ product.description }}</p>
                                <div class="mb-2">
                                    <span class="text-sm text-gray-500">Category: </span>
                                    <span class="text-sm font-semibold">{{ product.category }}</span>
                                </div>
                                <div class="mb-2">
                                    <span class="text-sm text-gray-500">Price: </span>
                                    <span class="text-lg font-bold text-green-600">${{ product.price }}</span>
                                </div>
                                <div class="mb-4">
                                    <span class="text-sm text-gray-500">Stock: </span>
                                    <span class="text-sm font-semibold">{{ product.stock }} units</span>
                                </div>
                                <div class="flex gap-2">
                                    <Link
                                        :href="route('products.edit', product.id)"
                                        class="flex-1 text-center px-3 py-2 bg-blue-600 text-white text-sm rounded hover:bg-blue-700"
                                    >
                                        Edit
                                    </Link>
                                    <button
                                        @click="deleteProduct(product.id)"
                                        class="flex-1 px-3 py-2 bg-red-600 text-white text-sm rounded hover:bg-red-700"
                                    >
                                        Delete
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
