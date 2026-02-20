<script setup lang="ts">
import { ref } from 'vue'

const fileInput = ref<HTMLInputElement | null>(null)
const photo = ref<string | null>(null)

const triggerCamera = () => {
    // Simulates a click on the hidden file input
    fileInput.value?.click()
}

const handleCapture = (event: Event) => {
    const target = event.target as HTMLInputElement
    if (target.files && target.files[0]) {
        const file = target.files[0]

        // Convert the file to a URL for previewing
        photo.value = URL.createObjectURL(file)
    }
}

const confirm = () => {
    console.log('Confirmed file:', photo.value)
}
</script>
<template>
    <div class="container">
        <button @click="triggerCamera" class="open-camera">Open Device Camera</button>

        <input type="file" ref="fileInput" accept="image/*" capture="environment" style="display: none"
            @change="handleCapture" />

        <div v-if="photo" class="preview-container">
            <img :src="photo" class="preview-img" />
            <div class="preview-actions">
                <button @click="photo = null">Clear</button>
                <button @click="confirm">Confirm</button>
            </div>
        </div>
    </div>
</template>

<style scoped>
.container{
    height: 500px;
    width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}
/* Full-screen dark overlay */
.preview-container {
    position: fixed;
    inset: 0;
    /* Shorthand for top, left, right, bottom: 0 */
    background-color: #000000;
    display: flex;
    flex-direction: column;
    z-index: 9999;
    /* Ensure it stays above everything */
    animation: fadeIn 0.3s ease;
}

/* Image styling - ensures it fits without stretching */
.preview-img {
    flex: 1;
    width: 100%;
    object-fit: contain;
    /* Shows the whole image without cropping */
    background: #000;
}

/* Bottom actions bar */
.preview-actions {
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 30px 20px;
    background: rgba(20, 20, 20, 0.8);
    backdrop-filter: blur(10px);
    /* Modern glass effect */
}

/* Button styling */
.preview-actions button {
    padding: 12px 24px;
    border-radius: 30px;
    border: none;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.2s active;
}

/* Specific button colors */
.preview-actions button:first-child {
    background: #333;
    color: white;
}

.preview-actions button:last-child {
    background: #ffffff;
    color: #000;
}

/* Slight press effect */
.preview-actions button:active {
    transform: scale(0.95);
}

/* Smooth entry animation */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}
</style>