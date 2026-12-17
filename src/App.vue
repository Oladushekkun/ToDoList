<template>
  <div class="container">
    <header class="header">
      <h1 class="header__title">Мои задачи</h1>
      <p class="header__description">Планируйте. Делайте. Отмечайте.</p>
    </header>

    <form class="task-form" @submit.prevent="addTask">
      <div class="task-form__fields">
        <div class="task-form__group">
          <label class="task-form__label" for="task-name">Название*</label>
          <input
            class="task-form__input"
            type="text"
            id="task-name"
            v-model="newTask.name"
            placeholder="Например, сверстать форму"
          />
        </div>

        <div class="task-form__group">
          <label class="task-form__label" for="task-desc">
            Описание
            <span class="task-form__description-note">· необязательно</span>
          </label>
          <textarea
            class="task-form__textarea"
            id="task-desc"
            v-model="newTask.description"
            placeholder="Что нужно сделать?"
          ></textarea>
        </div>

        <div class="task-form__group">
          <label class="task-form__label" for="task-priority">Приоритет</label>
          <select
            id="task-priority"
            class="task-form__select"
            v-model="newTask.priority"
          >
            <option>Низкий</option>
            <option>Средний</option>
            <option>Высокий</option>
          </select>
        </div>
      </div>

      <div class="task-form__footer">
        <p class="task-form__footer-note">*Обязательное поле</p>
        <button class="task-form__button">Добавить</button>
      </div>
    </form>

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
              <p class="task-card__description">{{ task.description }}</p>
            </div>
          </label>

          <div :class="getPriorityClass(task.priority)">
            {{ task.priority }}
          </div>

          <button class="task-card__button" @click="deleteTask(task.id)">
            Удалить
          </button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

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

function addTask() {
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

function deleteTask(id) {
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

<style>
.header__title {
  font-weight: 400;
  padding-top: 15px;
  padding-bottom: 10px;
}

.task-form {
  display: flex;
  flex-direction: column;
  background-color: white;
  border: 1px solid gainsboro;
  border-radius: 15px;
  padding: 15px;
}

.task-form__fields {
  display: grid;
  grid-template-columns: 11fr 16fr 6fr;
  gap: 16px;
  padding-bottom: 2px;
}

.task-form__description-note,
.task-form__footer-note {
  color: grey;
  font-size: 14px;
}

.task-form__button {
  background-color: rgb(85, 85, 210);
  width: 160px;
  height: 45px;
  color: white;
  border-radius: 10px;
  text-align: center;
  font-size: 16px;
  font-weight: 600;
  border: none;
  cursor: pointer;
}

.task-form__select {
  padding: 8px 0px 10px 14px;
  border: 1px solid grey;
  border-radius: 10px;
  font-size: 16px;
  font-weight: 400;
  background-color: transparent;
  appearance: none;
  height: 100%;
  cursor: pointer;
  background-repeat: no-repeat;
  background-position: right 14px center;
}

.task-form__select:hover,
.task-form__select:focus {
  outline: none;
  border-color: #5555d2;
}

.task-form__label {
  padding-bottom: 10px;
  font-size: 14px;
}

.task-form__input {
  padding-left: 11px;
  border: 1px solid grey;
  border-radius: 10px;
  font-size: 16px;
  letter-spacing: 0;
  height: 44px;
}

.task-form__textarea {
  padding-left: 14px;
  border: 1px solid grey;
  border-radius: 10px;
  font-size: 16px;
  letter-spacing: 0;
  resize: none;
  align-content: center;
}

.task-form__group {
  display: flex;
  flex-direction: column;
}

.task-form__footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 10px;
}

.header {
  padding-bottom: 26px;
}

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

  .task-form__group {
    gap: 12px;
  }

  .task-form__label {
    padding: 0;
  }

  .task-form__input {
    letter-spacing: 0;
    padding-left: 11px;
  }

  .task-form__fields {
    grid-template-columns: 1fr;
  }

  .task-form__select {
    height: 44px;
    padding: 2px 0px 0px 11px;
  }

  .task-form__footer-note {
    display: none;
  }

  .task-form__button {
    width: 100%;
    margin-top: 4px;
  }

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
