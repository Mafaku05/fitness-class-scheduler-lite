<template>
  <form class="class-form" @submit.prevent="submitForm">
    <input v-model="name" type="text" placeholder="Class Name" />
    <input v-model="coach" type="text" placeholder="Coach Name" />
    <input v-model="date" type="date" />
    <input v-model="time" type="time" />
    <input v-model="capacity" type="number" placeholder="Capacity" min="1" />

    <button>Add Class</button>
  </form>
</template>

<script>
export default {
  name: "AddClassForm",
  data() {
    return {
      name: "",
      coach: "",
      date: "",
      time: "",
      capacity: "",
    };
  },
  methods: {
    submitForm() {
      if (
        !this.name ||
        !this.coach ||
        !this.date ||
        !this.time ||
        !this.capacity
      ) {
        alert("Please fill in all fields");
        return;
      }

      const newClass = {
        name: this.name,
        coach: this.coach,
        date: this.date,
        time: this.time,
        capacity: this.capacity,
      };

      this.$emit("add-class", newClass);

      // Reset form
      this.name = "";
      this.coach = "";
      this.date = "";
      this.time = "";
      this.capacity = "";
    },
  },
};
</script>

<style>
.class-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 300px;
}

.class-form input,
button {
  padding: 10px;
}

button {
  background: black;
  color: white;
  cursor: pointer;
}
</style>
