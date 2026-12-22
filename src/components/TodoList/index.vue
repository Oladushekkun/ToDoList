<template>
  <div class="todo-list__container">
    <header class="todo-list__header">
      <h1 class="todo-list__title">Мои задачи</h1>

      <p class="todo-list__description">Планируйте. Делайте. Отмечайте.</p>
    </header>

    <task-form @add-task="handleAddTask" :newTask="newTask" />

    <task-list :tasks="tasks" @delete-task="handleDeleteTask" />
  </div>
</template>

<script lang="js" setup>
import { ref } from "vue";
import TaskForm from "./TaskForm.vue";
import TaskList from "./TaskList.vue";

const tasks = ref([]);

const newTask = ref({
  name: "",
  description: "",
  priority: "Низкий",
});

const handleAddTask = () => {
  if (newTask.value.name.trim() === "") {
    alert("Введите название задачи");
    return;
  }

  const id =
    tasks.value.length === 0 ? 1 : tasks.value[tasks.value.length - 1].id + 1;

  tasks.value.push({
    id,
    name: newTask.value.name,
    description: newTask.value.description,
    priority: newTask.value.priority,
    completed: false,
  });

  newTask.value = {
    name: "",
    description: "",
    priority: "Низкий",
  };
}

const handleDeleteTask = (id) => {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}
</script>

<style lang="scss" scoped>
.todo-list__title {
  font-weight: 400;
  padding-top: 15px;
  padding-bottom: 10px;
}

.todo-list__header {
  padding-bottom: 26px;
}

@media (max-width: 768px) {
  .container {
    display: flex;
    flex-direction: column;
    padding: 24px 16px;
    margin: 0 auto;
  }

  .header__title {
    padding-top: 0;
    font-size: 28px;
  }
}
</style>
