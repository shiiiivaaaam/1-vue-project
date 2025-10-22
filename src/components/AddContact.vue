<template>
    <div class='container border rounded p-2 bg-black'>
        <div class='text-center text-white'>
            Add new Contact
        </div>
        <form @submit.prevent="addcontact">
            <div class='row' >
                <div class='col-4'>
                    <input type="text"
                        class="form-control"
                        v-model="contact.name"
                        placeholder="name"
                    >
                </div>
                <div class='col-4'>
                    <input type="text"
                        class="form-control"
                        v-model="contact.email"
                        placeholder="email"
                    >
                </div>
                <div class='col-4'>
                    <input type="text"
                        class="form-control"
                        v-model.number="contact.phone"
                        placeholder="phone"
                    >
                </div>
                <div class='col-6 p-2 offset-3'>
                   <button type="submit"  class="btn btn-secondary w-100">
                    Add Contact
                   </button>
                </div>
            </div>
        </form>
    </div>
    
</template>

<script setup>
    import {reactive} from 'vue';

    const contact = reactive({
        name : '',
        email : '',
        phone : ''
    });

    const emit = defineEmits(['add-contact'])

    function addcontact(){
        emit('add-contact',{...contact});
        contact.name="";
        contact.email="";
        contact.phone="";
    }
   


</script>