<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();

	import "../app.css";
	import Navbar from '$lib/Navbar.svelte';
	import Footer from '$lib/Footer.svelte';
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Navbar />

<main>
	{@render children()}
</main>

<Footer />