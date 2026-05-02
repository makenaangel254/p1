<script>
  import Navbar from '$lib/Navbar.svelte';

  let name = "Angel Makena";
</script>

<svelte:head>
  <title>About - {name}</title>
</svelte:head>

<Navbar />

<section class="about">
  <div class="container">

    <h1>About Me</h1>

    <p>
      Hi, I'm <strong>{name}</strong>, a passionate web developer who enjoys building clean,
      modern, and responsive websites that deliver great user experiences.
    </p>

    <p>
      I specialize in both front-end and back-end development and work with technologies like
      HTML, CSS, JavaScript, Svelte, Node.js, and MySQL to build full digital solutions.
    </p>

<p>
      Outside coding, I enjoy learning new technologies, improving my design skills,
      making Social media graphics, brochures, billboards,  email banners
      , Posters and flyers,Sign language interpretation for Events
      and exploring innovative ideas in software development.
    </p>
    
    <p>
      I enjoy transforming ideas into real digital experiences that are not only
      visually appealing but also fast, responsive, and accessible to users.
    </p>
<h2>My Mission</h2>
    <p>
       To grow as a developer while building impactful solutions that
      solve real-world problems and improve everyday digital experiences.
    </p>

    <h2>My Vision</h2>
    <p>
      To create digital solutions that combine creativity, performance, and usability
      to deliver meaningful impact to users and businesses.
    </p>

    <h2>Skills</h2>
    <ul class="skills">
      <li>HTML & CSS</li>
      <li>JavaScript</li>
      <li>Svelte</li>
      <li>Node.js</li>
      <li>MySQL</li>
      <li>Responsive Design</li>
    </ul>

    <a href="/contact" class="hire-btn">Hire Me</a>
<p>📞 +254 799 137 866</p>
  <p>📧 makenaa293@gmail.com</p>

  </div>
</section>

<style>
.about {
  min-height: 100vh;
  padding: 120px 20px;
  background: bisque;
  color: black;
  display: flex;
  justify-content: center;
}

.container {
  max-width: 850px;
  text-align: center;
}

h1 {
  font-size: 2.8rem;
  margin-bottom: 20px;
  color: #000507;
}

h2 {
  margin-top: 30px;
  color: #000709;
}

p {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #01060c;
  margin-bottom: 15px;
}

.skills {
  list-style: none;
  padding: 0;
  margin-top: 10px;
}

.skills li {
  background: rgba(255,255,255,0.05);
  margin: 8px auto;
  padding: 10px;
  border-radius: 6px;
  max-width: 300px;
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
</style>