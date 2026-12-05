<script>
	import '@fontsource/cormorant-garamond/cyrillic-500.css';
	import '@fontsource/cormorant-garamond/cyrillic-600.css';
	import '@fontsource/cormorant-garamond/cyrillic-500-italic.css';
	import '@fontsource/cormorant-garamond/latin-500.css';
	import '@fontsource/cormorant-garamond/latin-600.css';
	import '@fontsource/cormorant-garamond/latin-500-italic.css';
	import '@fontsource-variable/manrope/wght.css';
	import '../app.css';

	import { onMount } from 'svelte';
	import { onNavigate } from '$app/navigation';
	import { markHydrated } from '$lib/actions/reveal.js';
	import { page } from '$app/state';
	import { dev } from '$app/environment';
	import { SITE, ORIGIN, SITE_NAME, SITE_DESC } from '$lib/data/site.js';
	import Nav from '$lib/components/Nav.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import Search from '$lib/components/Search.svelte';
	import ScrollProgress from '$lib/components/ScrollProgress.svelte';
	import PaletteSwitch from '$lib/components/PaletteSwitch.svelte';

	let { children } = $props();

	// След първото монтиране use:reveal вече може да анимира и елементите в екрана
	onMount(markHydrated);
	let searchOpen = $state(false);

	// Плавен преход между страниците, където браузърът го поддържа
	onNavigate((navigation) => {
		if (!document.startViewTransition) return;
		if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		return new Promise((resolve) => {
			document.startViewTransition(async () => {
				resolve();
				await navigation.complete;
			});
		});
	});
</script>

<svelte:head>
	<link rel="canonical" href="{ORIGIN}{page.url.pathname}" />
	<meta property="og:site_name" content={SITE_NAME} />
	<meta property="og:type" content="website" />
	<meta property="og:locale" content="bg_BG" />
	<meta property="og:url" content="{ORIGIN}{page.url.pathname}" />
	<meta property="og:title" content={SITE_NAME} />
	<meta property="og:description" content={SITE_DESC} />
	<!-- Картинка за преглед на връзката (Viber, Messenger, Facebook…) -->
	<meta property="og:image" content="{SITE}/og.png" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:image:alt" content="Маргарита Маджарова – интерактивни уроци и ресурси за учители" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<a class="skip" href="#main">Към съдържанието</a>
<ScrollProgress />
<Nav onsearch={() => (searchOpen = true)} />
<Search bind:open={searchOpen} />
<PaletteSwitch />

<!-- show-fill: незавършените полета (.fill) се виждат само при npm run dev -->
<div class="shell" class:show-fill={dev}>
	<main id="main">
		{@render children()}
	</main>
	<Footer />
</div>

<style>
	.shell {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
	}
	main {
		flex: 1;
	}
	.skip {
		position: fixed;
		top: -100px;
		left: 16px;
		z-index: 100;
		padding: 10px 16px;
		background: var(--sea);
		color: #fff;
		border-radius: 8px;
	}
	.skip:focus {
		top: 16px;
	}
</style>
