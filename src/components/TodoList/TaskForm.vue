<template>
  <form class="task-form" @submit.prevent="handleSubmit">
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
import { ref } from "vue";

const emit = defineEmits(["addTask"]);

const newTask = ref({
  name: "",
  description: "",
  priority: "Низкий",
});

const handleSubmit = () => {
  if (newTask.value.name.trim() === "") {
    alert("Введите название задачи");
    return;
  }

  emit("addTask", newTask.value);

  newTask.value = {
    name: "",
    description: "",
    priority: "Низкий",
  };
};
</script>

<style lang="scss" scoped>
.task-form {
  display: flex;
  flex-direction: column;
  background-color: white;
  border: 1px solid gainsboro;
  border-radius: 15px;
  padding: 15px;

  &__fields {
    display: grid;
    grid-template-columns: 11fr 16fr 6fr;
    gap: 16px;
    padding-bottom: 2px;

    @media (max-width: 768px) {
      grid-template-columns: 1fr;
    }
  }

  &__group {
    display: flex;
    flex-direction: column;

    @media (max-width: 768px) {
      gap: 12px;
    }
  }

  &__description-note,
  &__footer-note {
    color: grey;
    font-size: 14px;
  }

  &__footer-note {
    @media (max-width: 768px) {
      display: none;
    }
  }

  &__label {
    padding-bottom: 10px;
    font-size: 14px;

    @media (max-width: 768px) {
      padding: 0;
    }
  }

  &__input {
    padding-left: 11px;
    border: 1px solid grey;
    border-radius: 10px;
    font-size: 16px;
    letter-spacing: 0;
    height: 44px;

    @media (max-width: 768px) {
      letter-spacing: 0;
      padding-left: 11px;
    }
  }

  &__textarea {
    padding-left: 14px;
    border: 1px solid grey;
    border-radius: 10px;
    font-size: 16px;
    letter-spacing: 0;
    resize: none;
    align-content: center;
  }

  &__select {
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

    &:hover,
    &:focus {
      outline: none;
      border-color: #5555d2;
    }

    @media (max-width: 768px) {
      height: 44px;
      padding: 2px 0px 0px 11px;
    }
  }

  &__footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 10px;
  }

  &__button {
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

    @media (max-width: 768px) {
      width: 100%;
      margin-top: 4px;
    }
  }
}
</style>
