<script>
  import Navbar from '$lib/Navbar.svelte';

  let name = '';
  let email = '';
  let message = '';

  function submitForm() {
    if (!name || !email || !message) {
      alert("Please fill in all fields");
      return;
    }

    alert(`Thank you ${name}, we have received your message.`);

    name = '';
    email = '';
    message = '';
  }
</script>

<svelte:head>
  <title>Contact - Angel Technologies</title>
</svelte:head>

<Navbar />

<section class="contact-page">
  <div class="container">
    <h1>Contact Me</h1>
    <p>Have a question or want to work together? Send me a message.</p>

    <form on:submit|preventDefault={submitForm}>
      <input type="text" placeholder="Your Name" bind:value={name} required />
      <input type="email" placeholder="Your Email" bind:value={email} required />
      <textarea placeholder="Your Message" bind:value={message} required></textarea>

      <button type="submit">Send Message</button>
    </form>
  </div>
</section>

<section class="contact-info">
  <h2>Reach Me Directly</h2>
  <p>📞 +254 799 137 866</p>
  <p>📧 makenaa293@gmail.com</p>
</section>

<style>
.contact-page {
  min-height: 100vh;
  padding: 120px 20px 60px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: bisque;
}

.container {
  width: 100%;
  max-width: 600px;
  background: aqua;
  padding: 40px;
  border-radius: 12px;
  text-align: center;
  color: black;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

p {
  margin-bottom: 20px;
}

form {
  display: grid;
  gap: 15px;
}

input, textarea {
  padding: 12px;
  border: none;
  border-radius: 8px;
}

textarea {
  min-height: 120px;
}

button {
  padding: 12px;
  border: none;
  border-radius: 8px;
  background: #3f9251;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}

.contact-info {
  background: #faf2f2;
  color: rgb(11, 10, 10);
  text-align: center;
  padding: 50px 20px;
}
</style>