<template>
  <div class="app">

    <h1>Fitness Class Scheduler (Lite)</h1>
    <h2>Fill in the form below</h2>
   
    <AddClassForm @add-class="addClass" />

    <h3>Total Sessions: {{ totalSessions }}</h3>

    <div v-if="nextUpcoming">
  <h3>Next Upcoming Class:</h3>
  <p>
    <strong>{{ nextUpcoming.name }}</strong><br>
    Coach: {{ nextUpcoming.coach }}<br>
    Date: {{ nextUpcoming.date }}<br>
    Time: {{ nextUpcoming.time }}
  </p>
</div>

    <input 
      v-model="searchTerm"
      type="text"
      placeholder="Search by class or coach..."
      style="margin: 10px 0; padding: 8px; width: 250px;"
    >

    <div v-if="filteredSessions.length === 0">
      <p>No sessions scheduled.</p>
    </div>

    <ClassList
      v-else
      :sessions="filteredSessions"
      @delete-class="deleteClass"
      @update-class="updateClass"
    />
  </div>
</template>

<script>
import AddClassForm from "./components/AddClassForm.vue";
import ClassList from "./components/ClassList.vue";

export default {
  name: "App",

  components: {
    AddClassForm,
    ClassList,
  },
  data() {
  return {
    sessions: JSON.parse(localStorage.getItem("sessions")) || [],
    searchTerm: ""
  };
},
  watch: {
    sessions: {
      handler(newSessions) {
        localStorage.setItem("sessions", JSON.stringify(newSessions));
      },
      deep: true
    }
  },

  methods: {
    addClass(newClass) {
      this.sessions.push(newClass);
    },

    deleteClass(index) {
      this.sessions.splice(index, 1);
    },
     updateClass({ index, updatedSession }) {
    this.sessions.splice(index, 1, updatedSession);
  },
  },
  computed: {
  totalSessions() {
    return this.sessions.length;
  },

  filteredSessions() {
    return this.sessions.filter(s =>
      s.name.toLowerCase().includes(this.searchTerm.toLowerCase()) ||
      s.coach.toLowerCase().includes(this.searchTerm.toLowerCase())
    );
  },

  nextUpcoming() {
    if (this.sessions.length === 0) return null;

    const now = new Date();

    const upcoming = this.sessions
      .map(s => ({
        ...s,
        dateTime: new Date(s.date + " " + s.time)
      }))
      .filter(s => s.dateTime >= now)
      .sort((a, b) => a.dateTime - b.dateTime);

    return upcoming.length > 0 ? upcoming[0] : null;
  }
}

};
</script>

<style>
.app {
  padding: 20px;
  font-family: Arial, sans-serif;
}
h1 {
  text-align: left;
  color: #333;
}
h2 {
  text-align: left;
  color: #666;
  font-size: medium;
}
h3 {
  color: #444;
}
input {
  font-size: 14px;
}
button {
  padding: 6px 12px;
  margin-top: 10px;
  cursor: pointer;
  border: 1px solid #ccc;
  background-color: black;
  color: aquamarine;
}
button:hover {
  background-color: #eee;
}

</style>
