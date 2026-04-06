<template>
    <header>
        <h1>Car Management Database</h1>
        <h2>Welcome to the Car Management Database</h2>
        <p>Here you can add, edit, and delete car records.</p>
    </header>
</template>

<script setup>
// Add your component logic here
</script>

<style scoped>
h1{
    color: white;
    position: fixed;
    left: 50%;
    top: 0;
    padding-top: 20px;
    transform: translateX(-50%);
}

h2{
    color: white;
    position: fixed;
    left: 50%;
    top: 60px;
    padding-top: 20px;
    transform: translateX(-50%);
}

p{
    color: white;
    position: fixed;
    left: 50%;
    top: 100px;
    padding-top: 20px;
    transform: translateX(-50%);
}

header {
    display: flex;
    flex-direction: column;
    align-items: center;
    
}
</style>