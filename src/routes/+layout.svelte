<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { Snippet } from 'svelte';

	import bgImage from '#lib/assets/background.png';

	let { children }: { children: Snippet } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<main class="min-h-screen flex flex-col bg-cover bg-center bg-no-repeat" 
	 style="background-image: url('{bgImage}');"
>
	{@render children()}
</main>