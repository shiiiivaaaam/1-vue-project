<template>
  <div class="text-center text-info mb-4"><H2>ContactOPedia</H2></div>
  <div>
    <div class="d-flex justify-content-between">
      <div>
        <span
          ><label for="">Contact Owner Name:</label>
          <input class="m-2" type="text" v-model="ownername"
        /></span>
      </div>
      <div>
       <span
          ><label for="">Input Max Number:</label>
          <input class="m-2" type="text" v-model.number="max_number"
        /></span>
      </div>
    </div>

    <AddContact @add-contact="add_contact($event)"></AddContact>
    <div class="row" v-for="contact in contacts" :key="contact.name">
      <div class="col-12">
        <Contact
          :name="contact.name"
          :phone="contact.phone"
          :email="contact.email"
          :isfav="contact.isfav"
          :ownername="ownername"
          @toggle-fav="contact.isfav = toggle($event)"
        ></Contact>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, provide } from "vue";

import Contact from "./components/Contact.vue";
import AddContact from "./components/AddContact.vue";

const ownername = ref("god");

function toggle(array) {
  return !array.fav;
}
let max_number = ref(0);

provide("max-number", max_number);

const contacts = reactive([
  {
    name: "shivam",
    phone: 45454554,
    email: "email1@gmail.com",
    isfav: true,
  },
  {
    name: "tron",
    phone: 45343434,
    email: "email2@gmail.com",
    isfav: true,
  },
  {
    name: "ares",
    phone: 4548989,
    email: "email3@gmail.com",
    isfav: false,
  },
  {
    name: "clu",
    phone: 45412121,
    email: "email4@gmail.com",
    isfav: false,
  },
]);
function add_contact(new_contact) {
  new_contact.isfav = false;
  contacts.push(new_contact);
}
</script>
