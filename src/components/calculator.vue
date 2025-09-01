<template>
    <div>
    <NumberInput v-model="num1" label="Número 1:" />
    <NumberInput v-model="num2" label="Número 2:" />
    <OperationSelect v-model="operation" />

    <Result :value="calcularResultado" />
    </div>
</template>

<script>
import NumberInput from './numberInput.vue'
import OperationSelect from './operationSelect.vue'
import Result from './result.vue'

export default {
name: 'Calculator',
components: { NumberInput, OperationSelect, Result },
data() {
    return {
    num1: 0,
    num2: 0,
    operation: 'soma'
    }
},
computed: {
    calcularResultado() {
    const a = parseFloat(this.num1)
    const b = parseFloat(this.num2)
    switch (this.operation) {
        case 'soma': return a + b
        case 'subtracao': return a - b
        case 'multiplicacao': return a * b
        case 'divisao': return b !== 0 ? a / b : 'Erro (divisão por 0)'
        default: return 0
    }
    }
}
}
</script>
