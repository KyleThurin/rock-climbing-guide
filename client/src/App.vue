<template>
  <div id="cart-app">
    <header class="app-header">
      <nav id="nav-bar">
        <!--Button navigation section-->
        <div id="btns">
          <!--If a token is present in '$store.state', display the 'Logout' button-->
          <button id="btn" v-if="$store.state.token" @click="$router.push({ name: 'logout' })">Logout</button>
          <!--If it is NOT present, display the 'Login' button-->
          <button id="btn" v-else @click="$router.push({ name: 'login' })">Login</button>
          <!--Displays the navigation buttons on top of the image only when NOT on home page-->
          <button id="btn" class="btn-home" v-if="$route.name !== 'home'" v-on:click="$router.push({ name: 'home' })"> Home</button>
          <button id="btn" class="btn-areas" v-if="$route.name !== 'home'" v-on:click="$router.push({ name: 'areas' })">Areas</button>
          <button id="btn" class="btn-faces" v-if="$route.name !== 'home'" v-on:click="$router.push({ name: 'faces' })">Faces</button>
          <button id="btn" class="btn-routes" v-if="$route.name !== 'home'" v-on:click="$router.push({ name: 'routes' })">Routes</button>
        </div>
        <!--TODO: Get search function working-->
        <div id="searchBar">
          <!--Search input-->
          <input type="text" id="searchInput" placeholder="Search...">
          <!--Search submit button-->
          <button id="btn" type="submit">Search</button>
        </div>
      </nav>
      <div id="cover-container">
        <!--Cover image-->
        <img src="https://cdn.mos.cms.futurecdn.net/XuvEg8dVRccxXJmgErqsSi-650-80.jpg.webp" alt="Cover Image">
        <!--Displays the app's name on top of the image only when NOT on home page-->
        <h1 id="app-name" v-if="$route.name !== 'home'">Cliff's Climbing Hub</h1>
      </div>
    </header>

    <!--Main/Body-->
    <main>
      <router-view />
    </main>

    <footer class="app-footer">
       &copy; 2025. All rights reserved.    
   </footer>
  </div>
</template>

<style scoped>

/* */
#cart-app{
  background-color: #6697BCff;
}
.app-header{
  padding: 25px;
  
}
#nav-bar{
  background-color: rgba(255, 255, 255, 0.85);
  display: flex;
  flex-wrap: nowrap; 
  justify-content: space-between; 
  width: 100%; 
  z-index: 10; 
  padding: 10px;
  border-radius: 10px; 
  /*list-style-type: none; */
}
#cover-container {
  width: 100%; 
  height: 350px; 
  position: relative; /*Needed for absolute positioning of the app-name */
  overflow: hidden; /*Keeps the image within the container bounds */
  padding-top: 35px;
  padding-bottom: 35px;
}
#cover-container img {
  width: 100%; 
  height: 100%; 
  object-fit: cover; 
  border-radius: 10px;
}
#app-name {
  display: flex;
  position: absolute; 
  bottom: 40px; 
  left: 40px; 
  color: white; 
  font-size: 2em; 
  text-align: left; 
  padding: 10px; 
  background-color: rgba(0, 0, 0, 0.445);
  border-radius: 5px; 
}
#btns {
  display: flex; 
  justify-content: space-between; 
  gap: 10px; 
}
#btn {
  background-color: #6697BCff;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  transition: transform 0.2s ease-in-out; 
}
#searchBar {
  display: flex; 
  justify-content: space-between; 
  gap: 10px; 
}
input {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  background-color: #6697BCff;
  transition: transform 0.2s ease-in-out;
}
.app-footer{
  background-color: #585c5e; 
}
</style>