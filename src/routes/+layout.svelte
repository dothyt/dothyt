<script>
	import '../app.css';
	import { name } from '#lib/site.js';

	let { children } = $props();
</script>

<svelte:head>
	<title>{name}</title>
</svelte:head>

<main class="container">
	{@render children()}
</main>

<footer class="container">
	&copy; {new Date().getFullYear()} {name}. Licensed under
	<a href="https://creativecommons.org/licenses/by-nc-nd/4.0/" rel="license" target="_blank">CC BY-NC-ND 4.0</a>
</footer>

<style>
	.container {
		margin: 0 auto;
		max-width: 800px;
		width: 80%;
	}

	@media (width < 600px) {
		.container {
			margin: 0 1rem;
			width: auto;
		}
	}

	footer {
		color: var(--muted);
		font-size: 0.875rem;
		padding: 2rem 0;
		text-align: center;

		a {
			white-space: nowrap;
		}
	}
</style>
