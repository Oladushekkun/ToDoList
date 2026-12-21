<template>
  <div class="todo-list__container">
    <header class="todo-listheader">
      <h1 class="todo-list__header__title">Мои задачи</h1>
      <p class="todo-list__header__description">
        Планируйте. Делайте. Отмечайте.
      </p>
    </header>

    <task-form @add-task="handleAddTask" :newTask="newTask" />

    <task-list
      :tasks="tasks"
      :tasksCountText="tasksCountText"
      :completedCount="completedCount"
      :getPriorityClass="getPriorityClass"
      @delete-task="handleDeleteTask"
    ></task-list>
  </div>
</template>

<script lang="js" setup>
import { ref, computed } from "vue";
import TaskForm from "./TaskForm.vue";
import TaskList from "./TaskList.vue";

const tasks = ref([]);

const newTask = ref({
  name: "",
  description: "",
  priority: "Низкий",
});

const completedCount = computed(() => {
  return tasks.value.filter((t) => t.completed).length;
});

const tasksCountText = computed(() => {
  const count = tasks.value.length;
  const rule = new Intl.PluralRules("ru").select(count);
  const forms = {
    one: "задача",
    few: "задачи",
    many: "задач",
    other: "задач",
  };
  return `${count} ${forms[rule]}`;
});

function handleAddTask() {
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

function handleDeleteTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}

function getPriorityClass(priority) {
  const base = "task-card__priority";
  if (priority === "Низкий") return `${base} task-card__priority-low`;
  if (priority === "Средний") return `${base} task-card__priority-medium`;
  if (priority === "Высокий") return `${base} task-card__priority-high`;
  return base;
}
</script>

<style lang="scss" scoped>
.header__title {
  font-weight: 400;
  padding-top: 15px;
  padding-bottom: 10px;
}



.header {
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
