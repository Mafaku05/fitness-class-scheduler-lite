<template>
  <div>
    <ClassItem
      v-for="(item, index) in sessions"
      :key="index"
      :session="item"
      @delete="deleteItem(index)"
      @update="updateItem(index, $event)"
    />
  </div>
</template>

<script>
import ClassItem from "./ClassItem.vue";

export default {
  name: "ClassList",
  components: { ClassItem },
  props: ["sessions"],

  methods: {
    deleteItem(index) {
      this.$emit("delete-class", index);
    },

    updateItem(index, updatedSession) {
      this.$emit("update-class", { index, updatedSession });
    },
  },
};
</script>

<style> 
.class-list {
  margin-top: 20px;
}
</style>