<script>

  let name = '';
  let email = '';
  let message = '';

  let success = '';
  let loading = false;

  async function submitForm() {
    // validation
    if (!name || !email || !message) {
      success = "Please fill in all fields";
      return;
    }

    loading = true;
    success = "";

    try {
      const res = await fetch("/api/contact", {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({ name, email, message })
      });

      const data = await res.json();

      if (data.success) {
        success = "Message sent successfully!";
        name = '';
        email = '';
        message = '';
      } else {
        success = "Failed to send message";
      }

    } catch (error) {
      success = " Server error. Try again later.";
      console.error(error);
    }

    loading = false;
  }
</script>

<svelte:head>
  <title>Contact - Angel Makena </title>
</svelte:head>

<section class="contact-page">
  <div class="container">
    <h1>Contact Us</h1>
    <p>Book an appointment or send us a message.</p>

    {#if success}
      <p class="message">{success}</p>
    {/if}

    <form on:submit|preventDefault={submitForm}>
      <input
        type="text"
        placeholder="Your Name"
        bind:value={name}
      />

      <input
        type="email"
        placeholder="Your Email"
        bind:value={email}
      />

      <textarea
        placeholder="Your Message"
        bind:value={message}
      ></textarea>

      <button type="submit" disabled={loading}>
        {loading ? "Sending..." : "Send Message"}
      </button>
    </form>
  </div>
</section>

<section class="contact-info">
  <h2>Reach Us</h2>
  <p> +254 799 137 866</p>
  <p> makenaa293@gmail.com</p>
</section>

<style>
  .contact-page {
    min-height: 100vh;
    padding: 120px 20px 60px;
    display: flex;
    justify-content: center;
    background: bisque;
  }

  .container {
    width: 100%;
    max-width: 600px;
    background: aqua;
    padding: 40px;
    border-radius: 12px;
    text-align: center;
  }

  h1 {
    margin-bottom: 10px;
  }

  p {
    margin-bottom: 15px;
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

  button:disabled {
    background: gray;
    cursor: not-allowed;
  }

  .message {
    font-weight: bold;
    margin-bottom: 10px;
  }

  .contact-info {
    background: #faf2f2;
    color: #0b0a0a;
    text-align: center;
    padding: 50px 20px;
  }
</style>
