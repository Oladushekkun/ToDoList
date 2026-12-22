<template>
  <form class="task-form" @submit.prevent="$emit('addTask')">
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
        <label class="task-form__label" for="task-description">
          Описание
          <span class="task-form__description-note">· необязательно</span>
        </label>
        <textarea
          class="task-form__textarea"
          id="task-description"
          v-model="newTask.description"
          placeholder="Что нужно сделать?"
        />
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
</template>

<script lang="js" setup>
const props = defineProps(["newTask"]);
const emit = defineEmits(["addTask"]);
</script>

<style lang="scss" scoped>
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

@media (max-width: 768px) {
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
}
</style>
