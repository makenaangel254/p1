<script>
  import Navbar from '$lib/Navbar.svelte';
   let role = "Web developer";
</script>

<svelte:head>
  <title>Angel's portfolio</title>
  <meta
    name="description"
    content="Angel's portfolio"
  />
</svelte:head>

<Navbar />

<section class="Hero">
  <h1>Angel Makena</h1>
  <p>{role}</p>
  <h2>My Vision</h2>
      <p>To create digital solutions that combine creativity, performance, 
          and usability to deliver meaningful impact to users and businesses.
        </p>
   <h2>My Mission</h2>
      <p>to grow as a developer while building impactful solutions that
      solve real-world problems and improve everyday digital experiences.
        </p>      
        <div>
  <a href="/contact" class="btn">Get Started</a>
</div>
</section>
<section class="services">
  <div>
    <h2>My Services</h2>
    <p>front-end development</p>
    <p>Back-end development</p>
    <p>Posters & flyers making</p>
    <p>Sign language interpretation for your Events</p>
  </div>
</section>

<style>
  .hero {
    min-height: 100vh;
  }

  .services {
    min-height: 100vh;
    background: #a2d1fe;
  }

 .services h2 {
    font-size: 2.3rem;
  margin-bottom: 1rem;
  }
  .services p {
    font-size: 1.9rem;
  color: #160f16;
  }
  .btn {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.9rem 1.5rem;
  background: #38bdf8;
  color: #0f172a;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
}

.btn:hover {
  opacity: 0.9;
}
  
</style>
