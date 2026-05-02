<script>
  import Navbar from '$lib/Navbar.svelte';
</script>

<svelte:head>
  <title>Angel's portfolio</title>
  <meta
    name="description"
    content="Angel's portfolio"
  />
</svelte:head>

<Navbar />

<section class="services">
  <div>
    <h2>My Services</h2>
    <p>front-end development</p>
    <p>Back-end development</p>
    <p>Posters & flyers making</p>
    <p>Sign language interpretation for your Events</p>
  </div>
    <a href="/contact" class="hire-btn">Hire Me</a>
</section>

<style>
  .hero {
    min-height: 100vh;
  }
.hire-btn {
  display: inline-block;
  margin-top: 30px;
  padding: 12px 26px;
  background: #38bdf8;
  color: white;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
  transition: 0.3s;
}

.hire-btn:hover {
  background: #0ea5e9;
  transform: scale(1.05);
}
  .a{ 
  display: inline-block;
  margin-top: 1rem;
  padding: 0.9rem 1.5rem;
  background: #38bdf8;
  color: #0f172a;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
  }

.a:hover {
  opacity: 0.9;
}
  

  .services {
    min-height: 100vh;
    background: bisque;
  }

  h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
  }
</style>