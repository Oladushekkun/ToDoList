<template>
  <section class="task-list__section">
    <div class="task-list__container-header">
      <h2 class="task-list__title">Список задач</h2>
      <p class="task-list__info">
        <span>{{ tasksCountText }}</span>
        <span v-if="completedCount > 0" class="task-list__info_completed">
          · {{ completedCount }} выполнено
        </span>
      </p>
    </div>

    <div class="task-list">
      <div v-for="task in tasks" :key="task.id" class="task-card">
        <label class="task-card__label">
          <input
            class="task-card__checkbox"
            type="checkbox"
            v-model="task.completed"
          />
          <div class="task-card__content">
            <p class="task-card__title">{{ task.name }}</p>
            <p v-if="task.description" class="task-card__description">
              {{ task.description }}
            </p>
          </div>
        </label>

        <div :class="getPriorityClass(task.priority)">
          {{ task.priority }}
        </div>

        <button class="task-card__button" @click="$emit('deleteTask', task.id)">
          Удалить
        </button>
      </div>
    </div>
  </section>
</template>

<script lang="js" setup>
const props = defineProps([
  "tasks",
  "tasksCountText",
  "completedCount",
  "getPriorityClass",
]);

const emit = defineEmits(["DeleteTask"]);
</script>
