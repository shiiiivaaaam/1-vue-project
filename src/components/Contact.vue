<template>

<div class='row bg-info rounded m-2 p-4'>

<div class="col-6 ">
    <h3>Name:{{props.name}}</h3>
    <p>Email:{{email}}</p>
    <p>Phone no:{{phone}}</p>
    
</div>
<div class="col-3">
        <button @click='togglefav();' :class="[props.isfav ? 'btn btn-success':'btn btn-danger']">
            {{props.isfav ? 'Add to Fav' : 'Remove from Fav'}}
            
        </button>
</div>
<p class='float-end small' v-if="ownername!=''">
        name of owner is {{ownername}}
    </p>

    <LuckyNumber></LuckyNumber>



</div>
    
</template>

<script setup>
    import {ref} from 'vue';
    import LuckyNumber from "./LuckyNumber.vue"
    const props = defineProps({name:String , phone:Number , email:String
        ,isfav : Boolean,ownername:String
    });

    const emit = defineEmits(['toggle-fav']);

    function togglefav(){
        emit('toggle-fav',{
            'fav':props.isfav
        });
    }
</script>