# VUE
Vue is a cool framework for building user interfaces. It is designed to be incrementally adoptable and since it is focused on the "view" layer, it is easy to integrate with existing libraries and projects. To start a Vue project, here are the initial steps you need to take:

1. Add the Vue script to your HTML file : <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
2. Create a div with id=app. This is your injection point for the Vue component.
3. Create a new Vue component let app = new Vue({el: #app, data:{component: value}})
4. The above data object can be used to inject values directly into the model using {{ component }} notation.  For example, if you include a {{ component }} within the #app div in the DOM, you would see the component value get rendered. 

Just like that you can create your basic 'hello world' app!

