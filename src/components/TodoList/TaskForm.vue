<template>
  <form class="task-form" @submit.prevent="$emit('AddTask')">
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
</template>

<script lang="js" setup>
const props = defineProps(["newTask"]);
const emit = defineEmits(["AddTask"]);
</script>
