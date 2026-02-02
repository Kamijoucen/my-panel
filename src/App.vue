<template>
    <div class="container">
        <h1>💖 Hello Vue + Electron!</h1>
        <p>这是一个简单的 Vue 3 计数器示例</p>

        <div class="counter">
            <button @click="decrement">-</button>
            <span class="count">{{ count }}</span>
            <button @click="increment">+</button>
        </div>

        <p class="hint">点击按钮来增加或减少计数</p>

        <div class="file-section">
            <button class="file-btn" @click="handleSelectFile">📁 选择文件</button>
            <p v-if="selectedFile" class="file-path">已选择: {{ selectedFile }}</p>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const count = ref(0);
const selectedFile = ref<string | null>(null);

const increment = () => {
    count.value++;
};

const decrement = () => {
    count.value--;
};

const handleSelectFile = async () => {
    const filePath = await window.electronAPI.selectFile();
    if (filePath) {
        selectedFile.value = filePath;
        console.log('选择的文件:', filePath);
    }
};
</script>

<style scoped>
.container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

h1 {
    color: #42b883;
    margin-bottom: 0.5rem;
}

.counter {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin: 2rem 0;
}

button {
    width: 48px;
    height: 48px;
    font-size: 1.5rem;
    border: none;
    border-radius: 8px;
    background-color: #42b883;
    color: white;
    cursor: pointer;
    transition: background-color 0.2s;
}

button:hover {
    background-color: #35495e;
}

.count {
    font-size: 3rem;
    font-weight: bold;
    min-width: 80px;
    text-align: center;
    color: #35495e;
}

.hint {
    color: #888;
    font-size: 0.9rem;
}

.file-section {
    margin-top: 2rem;
    text-align: center;
}

.file-btn {
    width: auto;
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
}

.file-path {
    margin-top: 1rem;
    color: #42b883;
    font-size: 0.9rem;
    word-break: break-all;
    max-width: 400px;
}
</style>
