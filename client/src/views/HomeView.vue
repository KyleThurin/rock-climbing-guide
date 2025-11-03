<template>
  <div class="home">
    <!--Welcome section-->
    <section id="welcome-section">
      <h1>Welcome to Cliff's Climbing Hub</h1>
      <p>Explore climbing areas, faces, and routes from around MY world!</p>
    </section>
    <!--Facts section-->
    <section id="facts-section">
      <loading-spinner id="spinner" v-bind:spin="isLoading" />
      <!--Area fact card-->
      <div class="fact-card">
        <h3>Climbing Area (Crag)</h3>
        <p class="fact-description">A larger geographical location where climbers gather...</p>
        <ul class="fact-details">
          <li>Diverse routes and opportunities</li>
          <li>Includes cliffs, formations, indoor walls</li>
        </ul>
      </div>
      <!--Face fact card-->
      <div class="fact-card">
        <h3>Face</h3>
        <p class="fact-description">The actual rock wall that climbers ascend...</p>
        <ul class="fact-details">
          <li>Vertical, overhanging, or slab</li>
          <li>Features like cracks and holds</li>
        </ul>
      </div>
      <!--Route fact card-->
      <div class="fact-card">
        <h3>Route</h3>
        <p class="fact-description">A specific path a climber follows on a face...</p>
        <ul class="fact-details">
          <li>Short or multi-pitch</li>
          <li>Rated by difficulty</li>
          <li>Sport, trad, or bouldering</li>
        </ul>
      </div>
    </section>

    <!--Navigation section
    TODO: Remove and replace filler content-->
    <!--Areas nav section-->
    <section id="navigation-section">
      <div id="area" class="nav-card">
        <i class="fas fa-map-marked-alt nav-icon"></i>
        <h2>Climbing Areas</h2>
        <p class="nav-description">Discover amazing climbing destinations.</p>
        <!--Button linking to areas page-->
        <button class="btn-primary" v-on:click="$router.push({ name: 'areas' })">Explore Areas</button>
      </div>

      <!--Faces nav section-->
      <div id="face" class="nav-card">
        <i class="fas fa-mountain nav-icon"></i>
        <h2>Climbing Faces</h2>
        <p class="nav-description">Learn about different rock formations.</p>
        <div class="loading-indicator">
          <input type="checkbox" name="loading" id="loading" v-model="isLoading" />
          <label for="loading">Simulate Loading</label>
        </div>
        <p id="login-message" v-if="!isLoggedIn">
          <router-link v-bind:to="{ name: 'login' }">Login</router-link> to unlock all features!
        </p>
        <!--Button linking to faces page-->
        <button class="btn-primary" v-on:click="$router.push({ name: 'faces' })">View Faces</button>
      </div>

      <!--Routes nav section-->
      <div id="route" class="nav-card">
        <i class="fas fa-hiking nav-icon"></i>
        <h2>Climbing Routes</h2>
        <p class="nav-description">Find your next challenging ascent.</p>
        <div class="view-options">
          <font-awesome-icon
            v-bind:class="{ 'view-icon': true, active: cardView }"
            v-on:click="cardView = true"
            icon="fa-solid fa-grip"
            title="View tiles"
          />
          <font-awesome-icon
            v-bind:class="{ 'view-icon': true, active: !cardView }"
            v-on:click="cardView = false"
            icon="fa-solid fa-table"
            title="View table"
          />
          <span>View: {{ cardView ? 'Tiles' : 'Table' }}</span>
        </div>
        <!--Button linking to routes page-->
        <button class="btn-primary" v-on:click="$router.push({ name: 'routes' })">See Routes</button>
      </div>
    </section>
  </div>
</template>

<script>
import LoadingSpinner from "../components/LoadingSpinner.vue";

export default {
  components: {
    LoadingSpinner,
  },
  data() {
    return {
      isLoading: false,
      cardView: true,
    };
  },
  computed: {
    isLoggedIn() {
      return this.$store.state.token.length > 0;
    },
  },
};
</script>

<style scoped>

/* */
.home {
  padding: 30px;
  background: linear-gradient(0deg, #585c5e,#6697BCff); /*Background transition between two colors from bottom up */
  min-height: 100vh; /*Sets the minimum height to 100% of the viewport height*/
  border-radius: 10px; /*Rounded corners to the background container*/
}
#welcome-section {
  text-align: center;
  padding: 50px 20px; /*Top & Bottom: 50px padding; Left & Right: 20px padding;*/
  margin-bottom: 40px; /*Adds a BOTTOM margin of 40px between it and the element below */
  background-color: white; 
  border-radius: 10px; /*Rounded corners to the background container*/
  box-shadow: 0 4px 8px black; /*Adds shadow effects of 4px along the y-axis, with a blur-radius of 8px */
}
#welcome-section h1 {
  font-size: 2.5rem; 
  margin-bottom: 15px; 
  color: #00639Aff; 
}
#welcome-section p {
  font-size: 1.1rem; 
  line-height: 1.6; /*Sets the height of the line box (spaces between lines of text)*/
}

/*Fact-section */
#facts-section {
  background-color: #f9f9f9; 
  padding: 30px; 
  margin-bottom: 40px; 
  border-radius: 10px; 
  box-shadow: 0 4px 8px black; /*Adds shadow effects of 4px along the y-axis, with a blur-radius of 8px */
  display: grid;

  /*Sets the width of the cards to 300px and wraps them into new rows if there are too many */
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); 
  gap: 25px; 
  
}
.fact-card {
  background-color: #979494; 
  padding: 20px; 
  border-radius: 8px; 
  border: 1px solid #a09696; 
  box-shadow: 0 2px 4px black; /*Adds shadow effects of 2px along the y-axis, with a blur-radius of 4px */
  /*When transforming the card, smoothly animate the change over a duration of 0.2 seconds*/
  transition: transform 0.2s ease-in-out; 
}
.fact-card:hover {
  /*When the mouse hovers over the fact-cards: */
  transform: translateY(-5px); /*Moves the card up by 5px along the y-axis*/
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.2); /*Adds shadow effects of 5px along the y-axis, with a blur-radius of 10px */
}
.fact-card h3 {
  color: #1976d2; 
  margin-top: 0; 
  margin-bottom: 15px; 
  font-size: 1.6rem; 
}
.fact-description {
  color: #424242; 
  line-height: 1.5; 
  margin-bottom: 10px; 
}
.fact-details {
  list-style: none; /*No list style used (removes the bullet points) */
  padding: 0;
  margin-left: 15px;
}
.fact-details li::before {
  content: "•";
  color: #1976d2; 
  display: inline-block;
  width: 1em;
  margin-left: -1em;
}

/*Navigation section*/
#navigation-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
}
.nav-card {
  background: linear-gradient(135deg, #bbdefb, #64b5f6); 
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  text-align: center;
  color: rgb(224, 15, 15);
  transition: transform 0.2s ease-in-out;
}
.nav-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.25);
}
.nav-icon {
  font-size: 2.5rem;
  margin-bottom: 20px;
  color: rgba(255, 255, 255, 0.8);
}
.nav-card h2 {
  font-size: 2rem;
  margin-top: 0;
  margin-bottom: 15px;
  color: #37474f;
}
.nav-description {
  font-size: 1.1rem;
  line-height: 1.6;
  margin-bottom: 25px;
  color: #37474f;
}
/*Button section*/
.btn-primary {
  background-color: #1976d2; 
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1.1rem;
  transition: background-color 0.3s ease, transform 0.2s ease-in-out;
}
.btn-primary:hover {
  background-color: #0d47a1; 
  transform: scale(1.05);
}

#spinner {
  color: #1976d2; 
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 100;
}
/*Playing with what's already there */
.loading-indicator {
  margin-bottom: 20px;
  color: white;
  opacity: 0.8;
}
#login-message {
  color: #37474f;
  margin-top: 15px;
}
#login-message a {
  color: #f44336;
  text-decoration: none;
  font-weight: bold;
}
#login-message a:hover {
  text-decoration: underline;
}
.view-options {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
}
.view-icon {
  font-size: 1.4rem;
  margin-right: 12px;
  padding: 10px;
  color: #e3f2fd;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.3s ease, color 0.3s ease, transform 0.2s ease-in-out;
}
.view-icon.active {
  background-color: #1976d2; 
  color: white;
}
.view-icon:not(.active):hover {
  background-color: rgba(255, 255, 255, 0.2);
  color: #fff;
  transform: scale(1.1);
}
.view-options span {
  color: #f44336;
  font-size: 1.1rem;
}
</style>