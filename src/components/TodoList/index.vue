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

<script lang="ts" setup>
import { ref } from "vue";
import TaskForm from "./TaskForm.vue";
import TaskList from "./TaskList.vue";

export type Priority = "Низкий" | "Средний" | "Высокий";

export interface Task {
  id: number;
  name: string;
  description: string;
  priority: Priority;
  completed: boolean;
}

const tasks = ref<Task[]>([]);

const handleAddTask = (task: Omit<Task, "id" | "completed">) => {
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

const handleDeleteTask = (id: number) => {
  tasks.value = tasks.value.filter((task) => task.id !== id);
};
</script>

<style lang="scss" scoped>
.todo-list {
  &__container {
    max-width: 800px;
    margin: 0 auto;
    margin-bottom: 15px;
    padding: 40px 20px;

    @media (max-width: 768px) {
      display: flex;
      flex-direction: column;
      padding: 24px 16px;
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

    @media (max-width: 768px) {
      padding-top: 0;
      font-size: 28px;
    }
  }
}
</style>
