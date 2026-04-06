<script setup>
    import Table from '@/components/Table.vue';
</script>

<template>
    <div class="main">
        

        <Table />
        
    </div>
</template>

<style scoped>
.main {
    text-align: center;
    margin: 20px;
    position: fixed;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    display: flex;
    flex-direction: column;
    align-items: center;
}


</style>