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

<style lang="scss" scoped>
.task-list__section {
  background: transparent;
}

.task-list__container-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 10px;
}

.task-list__title {
  font-size: 18px;
  text-align: left;
  font-weight: 600;
}

.task-list__info {
  font-size: 14px;
  text-align: right;
  color: #667182;
  width: 155px;
  white-space: nowrap;
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.task-card__label {
  display: flex;
  gap: 4px;
  flex-grow: 1;
  align-items: center;
}

.task-card {
  display: flex;
  gap: 60px;
  align-items: center;
  padding: 14px;
  border: 1px solid gainsboro;
  border-radius: 15px;
  background-color: #ffffff;
}

.task-card__checkbox {
  width: 22px;
  height: 22px;
  margin-left: 8px;
  appearance: none;
  -webkit-appearance: none;
  border: 2px solid #ccc;
  border-radius: 4px;
  background-color: white;
  flex-shrink: 0;
  cursor: pointer;
}

.task-card__checkbox:checked {
  background-color: #4265cd;
  border-color: #4265cd;
}

.task-card__checkbox:checked ~ .task-card__content .task-card__title {
  color: #667182;
  text-decoration: line-through;
}

.task-card:has(.task-card__checkbox:checked) {
  background-color: #f9fafb;
}

.task-card:hover {
  background-color: rgb(234, 234, 241);
}

.task-card__content {
  display: flex;
  flex-direction: column;
  font-weight: 400;
  font-size: 16px;
  gap: 2px;
  margin-left: 15px;
}

.task-card__title {
  font-size: 16px;
  cursor: pointer;
  overflow-wrap: anywhere;
}

.task-card__description {
  font-size: 14px;
  color: #667182;
  font-weight: 400;
  cursor: pointer;
  overflow-wrap: anywhere;
}

.task-card__priority {
  padding: 6px 8px;
  border-radius: 5px;
  text-align: center;
  font-size: 14px;
  font-weight: 400;
}

.task-card__priority-low {
  color: green;
  background-color: #dcfce7;
}
.task-card__priority-medium {
  color: orange;
  background-color: #fef9c3;
}
.task-card__priority-high {
  color: #a14735;
  background-color: #fcf0eb;
}

.task-card__button {
  background: transparent;
  color: grey;
  border: none;
  font-size: 14px;
  font-weight: 400;
  margin-right: 4px;
  cursor: pointer;
}

.task-card__button:active {
  transform: scale(0.95);
  transition: transform 0.1s;
}

@media (max-width: 768px) {
  .task-list__container-header {
    padding: 25px 0px 18px 0px;
  }

  .task-list__title {
    margin: 0;
  }

  .task-list__info {
    width: auto;
  }

  .task-list__info_completed {
    display: none;
  }
  .task-card {
    flex-wrap: wrap;
    gap: 0px;
    padding-bottom: 20px;
    padding-top: 18px;
    row-gap: 14px;
  }

  .task-card__label {
    align-items: start;
    flex-basis: 100%;
  }

  .task-card__checkbox {
    margin: 8px 14px;
  }

  .task-card__content {
    margin-left: 0px;
    gap: 10px;
  }

  .task-card__description {
    font-size: 16px;
  }

  .task-card__button {
    margin-left: auto;
  }
}
</style>
