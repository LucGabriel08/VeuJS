<template>
<div class="input-field">
    <label>{{ label }}</label>
    <input type="number" v-model="internalValue" />
</div>
</template>

<script>
export default {
    name: 'NumberInput',
    props: ['modelValue', 'label'],
    computed: {
        internalValue: {
        get() {
            return this.modelValue
        },
        set(value) {
            this.$emit('update:modelValue', value)
        }
        }
    }
}
</script>

<style>
.input-field {
    margin: 10px 0;
    text-align: left;
}
input {
    width: 100%;
    padding: 5px;
    font-size: 16px;
}
</style>
