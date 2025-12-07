<template>
  <div class="class-item">
    <div v-if="!isEditing">
      <p><strong>{{ session.name }}</strong></p>
      <p>Coach: {{ session.coach }}</p>
      <p>Date: {{ session.date }}</p>
      <p>Time: {{ session.time }}</p>
      <p>Capacity: {{ session.capacity }}</p>

      <button @click="isEditing = true">Edit</button>
      <button @click="$emit('delete')">Delete</button>
    </div>

    <div v-else>
      <input v-model="editName" placeholder="Class Name" />
      <input v-model="editCoach" placeholder="Coach" />
      <input v-model="editDate" type="date" />
      <input v-model="editTime" type="time" />
      <input v-model="editCapacity" type="number" min="1" placeholder="Capacity" />

      <button @click="saveEdit">Save</button>
      <button @click="cancelEdit">Cancel</button>
    </div>
  </div>
</template>

<script>
export default {
  name: "ClassItem",
  props: ["session"],

  data() {
    return {
      isEditing: false,
      editName: this.session.name,
      editCoach: this.session.coach,
      editDate: this.session.date,
      editTime: this.session.time,
      editCapacity: this.session.capacity,
    };
  },

  methods: {
    saveEdit() {
      const updatedSession = {
        name: this.editName,
        coach: this.editCoach,
        date: this.editDate,
        time: this.editTime,
        capacity: this.editCapacity,
      };

      this.$emit("update", updatedSession);
      this.isEditing = false;
    },

    cancelEdit() {
      // Reset edit fields
      this.editName = this.session.name;
      this.editCoach = this.session.coach;
      this.editDate = this.session.date;
      this.editTime = this.session.time;
      this.editCapacity = this.session.capacity;
      this.isEditing = false;
    },
  },
};
</script>
<style>
.class-item {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
}
.class-item button {
  margin-right: 5px;
}
.class-item input {
  display: block;
  margin-bottom: 5px;
}
</style>
