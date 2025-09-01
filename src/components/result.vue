<template>
    <div class="result">
        <h2>Resultado: {{ value }}</h2>
    </div>
</template>

<script>
export default {
    name: 'Result',
    props: ['value']
}
</script>

<style>
.result {
    margin-top: 20px;
    font-size: 20px;
    font-weight: bold;
    color: #000;
}
</style>
