<template>
    <div class="input-field">
        <label>Operação:</label>
        <select v-model="internalValue">
            <option value="soma"> Soma</option>
            <option value="subtracao"> Subtração</option>
            <option value="multiplicacao"> Multiplicação</option>
            <option value="divisao"> Divisão</option>
        </select>
    </div>
</template>

<script>
export default {
    name: 'OperationSelect',
    props: ['modelValue'],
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
select {
    width: 100%;
    padding: 5px;
    font-size: 16px;
}
</style>
