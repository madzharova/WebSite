<script>
	// Временен превключвател на палитрата – за да се покажат трите варианта на живия сайт.
	// Изборът се пази в localStorage('palitra') и важи и за игрите (същият адрес).
	import { onMount } from 'svelte';

	const PAL = [
		{ id: 'maslina', name: 'Маслина и теракота', a: '#56613f', b: '#a85a40' },
		{ id: 'tyurkoaz', name: 'Приглушен тюркоаз', a: '#356669', b: '#a9706f' },
		{ id: 'mastilo', name: 'Мастило и пудра', a: '#3d4a63', b: '#a8696e' }
	];
	let cur = $state('maslina');

	onMount(() => {
		try {
			cur = localStorage.getItem('palitra') || 'maslina';
		} catch (e) {}
	});

	function pick(id) {
		cur = id;
		try {
			localStorage.setItem('palitra', id);
		} catch (e) {}
		if (id === 'maslina') delete document.documentElement.dataset.palitra;
		else document.documentElement.dataset.palitra = id;
		// игрите в страницата четат избора при зареждане – презареждаме ги
		document.querySelectorAll('iframe').forEach((f) => (f.src = f.src));
	}
</script>

<div class="pal" role="group" aria-label="Цветова палитра">
	{#each PAL as p (p.id)}
		<button
			class:on={cur === p.id}
			title={p.name}
			aria-label={p.name}
			aria-pressed={cur === p.id}
			onclick={() => pick(p.id)}
			style="--a:{p.a};--b:{p.b}"
		></button>
	{/each}
</div>

<style>
	.pal {
		position: fixed;
		left: 14px;
		bottom: 14px;
		z-index: 60;
		display: flex;
		gap: 6px;
		padding: 6px;
		border-radius: 999px;
		background: rgb(255 255 255 / 0.85);
		border: 1px solid var(--line);
		box-shadow: var(--shadow-soft);
		backdrop-filter: blur(6px);
	}
	button {
		width: 26px;
		height: 26px;
		padding: 0;
		border-radius: 50%;
		border: 2px solid #fff;
		background: linear-gradient(135deg, var(--a) 0 55%, var(--b) 55% 100%);
		cursor: pointer;
		box-shadow: 0 0 0 1px var(--line);
	}
	button.on {
		box-shadow: 0 0 0 2px var(--ink);
	}
	@media print {
		.pal {
			display: none;
		}
	}
</style>
