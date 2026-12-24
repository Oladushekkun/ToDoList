<template>
  <div class="todo-list__container">
    <header class="todo-list__header">
      <h1 class="todo-list__title">Мои задачи</h1>

      <p class="todo-list__description">Планируйте. Делайте. Отмечайте.</p>
    </header>

    <task-form @add-task="handleAddTask" />

    <task-list :tasks="tasks" @delete-task="handleDeleteTask" />
  </div>
</template>

<script lang="js" setup>
import { ref } from "vue";
import TaskForm from "./TaskForm.vue";
import TaskList from "./TaskList.vue";

const tasks = ref([]);

const handleAddTask = (task) => {
  const id =
    tasks.value.length === 0 ? 1 : tasks.value[tasks.value.length - 1].id + 1;

  tasks.value.push({
    id,
    name: task.name,
    description: task.description,
    priority: task.priority,
    completed: false,
  });
};

const handleDeleteTask = (id) => {
  tasks.value = tasks.value.filter((task) => task.id !== id);
};
</script>

<style lang="scss" scoped>
.todo-list {
  &__container {
    max-width: 800px;
    margin: 0 auto;
    padding: 40 px 20px;

    @media (max-width: 768px) {
      display: flex;
      flex-direction: column;
      padding: 24px 16px;
      margin: 0 auto;
    }
  }

  &__header {
    padding-bottom: 26px;

    @media (max-width: 768px) {
      padding-bottom: 18px;
    }
  }

  &__title {
    font-weight: 400;
    padding: 15px;
    padding-bottom: 10px;

    @media (max-width: 768px) {
      padding-top: 0;
      font-size: 28px;
    }
  }
}
</style>
