
<template>
    <form @submit.prevent ="save">
        <p> <input v-model="f.title" placeholder="Введите название"> </p>
        <p>      <input v-model="f.body" placeholder="Введите описание"></p>
        <p>    <input v-model="f.author" placeholder="Введите автора"></p>
        <p>  <select v-model="f.status">
            <option value="pending">new</option>
            <option value="completed">done</option>
        </select> </p>
        <button type="submit"> {{ id? 'Изменить' : 'Добавить'}}</button>
    </form>
    <p v-if="err" style="color:red">{{err}}</p>
    <div v-for="t in tasks" :key="t.id">

        <p> {{t.title}} ({{t.status}})
            <button @click="view(t.id)">Посмотрнеть</button>
            <button @click="edit(t)">изменгиь</button>
            <button @click="del(t.id)">Удалить</button>
        </p>


    </div>
    <div v-if="sel" class="modal" @click="sel=null">
        <div @click.stop class="box">

            <p> {{ sel.author }} </p> -----
            <p> {{ sel.body }}</p>
            <p> {{ sel.status }}</p>
            <p>{{ sel.created_at }}</p>
            <button @click="sel=null">OK</button>
        </div>

    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const API = 'http://localhost:8000/api/task'
const tasks = ref([])
const sel = ref(null)
const f = ref({title: '', body: '', status: 'pending', author: ''})
const id = ref(null)
const err = ref('')

const req = async (url, opts) =>{
    const r = await fetch(url, opts)
    return r.json()
}
const load = async () => {
    try {err.value = ''; tasks.value = (await req(API)).data || [] }
    catch(e) { err.value = e.message}
}
const view = async (i) => {
    try {err.value = ''; sel.value = (await req(`${API}/${i}`)).data || [] }
    catch(e) { err.value = e.message}
}
const save = async () => {
    try {
        err.value = '';
        await req(id.value? `${API}/${id.value}` : API, {
            method: id.value? 'PUT' : 'POST',
            headers: { 'Content-Type': 'application/json'},
            body: JSON.stringify(f.value)
        })
        reset(); load();
    }
    catch(e) { err.value = e.message}
}
const edit = async (t) => {
    id.value = t.id;
    f.value = { title: t.title, body: t.body, status: t.status, author: t.author }
}
const del = async i => {
    try {
        err.value = '';
        await req( `${API}/${i}`, {
            method: 'DELETE'})
        load();

    }    catch(e) { err.value = e.message}
}
const reset = () => {
    id.value = null
    f.value = { title: '', body: '', status: 'pending', author: ''}
}
onMounted(load)
</script>
