<script>
	let message = 'Hello World!';
</script>

<svelte:head>
	<title>SvelteKit Hello World</title>
</svelte:head>

<main>
	<h1>{message}</h1>
	<p>Welcome to your SvelteKit application.</p>
</main>

<style>
	main {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		min-height: 100vh;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		margin: 0;
	}

	h1 {
		font-size: 4rem;
		margin-bottom: 1rem;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
	}

	p {
		font-size: 1.5rem;
		opacity: 0.9;
	}
</style>
