<!-- eslint-disable vue/require-v-for-key -->
<script lang="ts">
export default {
    data() {
        return {
            ingredientes: ['Garlic', 'Butter', 'Oregano']
        }
    }
}
</script>

<template>
    <main class="conteudo-principal">
        <section>
            <span class="subtitulo-lg sua-lista-texto">
                Your List
            </span>
            <u class="ingredientes-sua-lista">
                <li v-for="ingrediente in ingredientes" class="ingrediente">
                    {{ ingrediente }}
                </li>
            </u>
        </section>
    </main>    
</template>

<style>
@import '../style/MainContent.css';
</style>