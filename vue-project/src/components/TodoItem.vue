<template>
    <li>
        <fieldset class="todo-item">
        <span
            :class="{done: todo.done}"
            @click="$emit('toggle-todo', index)"
        >
            {{ todo.text }}
        </span>

        <button @click="$emit('delete-todo', index)">
            삭제
        </button>
        </fieldset>
    </li>
</template>

<script>
    export default{
        props:{todo:Object,
            index:Number}
    }
</script>

<style>
.todo-item{
    display:flex;
    justify-content:space-between;
    align-items:center;

    border:1px solid #ddd;
    border-radius:8px;

    padding:15px;
    margin-bottom:15px;

    width: 100%;
    box-sizing: border-box;
}

li button{
    width:80px;
    height: 50px;
}

.done{text-decoration: line-through; color: gray;}
</style>