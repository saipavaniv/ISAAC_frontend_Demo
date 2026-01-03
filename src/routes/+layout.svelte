<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import Navbar from '$lib/components/Navbar.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import { page } from '$app/state';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>ISAAC - Indian Synergy of Astronomy and Astrophysics Clubs</title>
	<meta
		name="description"
		content="A pan-India initiative connecting student astronomy clubs, sharing knowledge, and making astronomy education accessible across India."
	/>
	<meta name="theme-color" content="#030712" />
</svelte:head>

<div class="min-h-screen flex flex-col bg-cosmic-bg">
	<Navbar currentPath={page.url.pathname} />

	<main class="flex-1 pt-24">
		{@render children()}
	</main>

	<Footer />
</div>
