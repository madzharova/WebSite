<script>
	// Избор на тема: палитра (маслина / тюркоаз / мастило) и вид (автоматично / светла / тъмна).
	// Пази се в localStorage ('palitra', 'rejim'); атрибутите на <html> се слагат още в app.html,
	// за да няма премигване. Тук само ги сменяме и показваме менюто.
	import { onMount } from 'svelte';

	const PAL = [
		{ id: 'tyurkoaz', name: 'Тюркоаз', a: '#356669', b: '#a9706f' },
		{ id: 'maslina', name: 'Маслина', a: '#56613f', b: '#a85a40' },
		{ id: 'mastilo', name: 'Мастило', a: '#3d4a63', b: '#a8696e' }
	];
	const MODES = [
		{ id: 'auto', name: 'Автоматично', hint: 'като на устройството' },
		{ id: 'light', name: 'Светла' },
		{ id: 'dark', name: 'Тъмна' }
	];

	let open = $state(false);
	let pal = $state('tyurkoaz');
	let mode = $state('auto');
	let root;

	onMount(() => {
		try {
			pal = localStorage.getItem('palitra') || 'tyurkoaz';
			mode = localStorage.getItem('rejim') || 'auto';
		} catch (e) {}
		const close = (e) => {
			if (open && root && !root.contains(e.target)) open = false;
		};
		const esc = (e) => e.key === 'Escape' && (open = false);
		document.addEventListener('pointerdown', close);
		document.addEventListener('keydown', esc);
		return () => {
			document.removeEventListener('pointerdown', close);
			document.removeEventListener('keydown', esc);
		};
	});

	function apply() {
		try {
			localStorage.setItem('palitra', pal);
			localStorage.setItem('rejim', mode);
		} catch (e) {}
		window.__applyTheme?.();
		// вградените игри четат темата при зареждане – презареждаме ги
		document.querySelectorAll('iframe').forEach((f) => (f.src = f.src));
	}
	function setPal(id) {
		pal = id;
		apply();
	}
	function setMode(id) {
		mode = id;
		apply();
	}
</script>

<div class="tp" bind:this={root}>
	<button
		class="icon-btn"
		onclick={() => (open = !open)}
		aria-label="Тема на сайта"
		aria-expanded={open}
		aria-haspopup="true"
		title="Тема на сайта"
	>
		<svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true">
			<circle cx="12" cy="12" r="8" fill="none" stroke="currentColor" stroke-width="1.4" />
			<path d="M12 4a8 8 0 0 1 0 16z" fill="currentColor" />
		</svg>
	</button>
	{#if open}
		<div class="pop" role="dialog" aria-label="Тема на сайта">
			<p class="lbl">Цветове</p>
			<div class="pals">
				{#each PAL as p (p.id)}
					<button class="pal" class:on={pal === p.id} aria-pressed={pal === p.id} onclick={() => setPal(p.id)}>
						<span class="sw" style="--a:{p.a};--b:{p.b}"></span>{p.name}
					</button>
				{/each}
			</div>
			<p class="lbl">Вид</p>
			<div class="modes">
				{#each MODES as m (m.id)}
					<button class="mode" class:on={mode === m.id} aria-pressed={mode === m.id} onclick={() => setMode(m.id)}>
						{m.name}{#if m.hint}<small>{m.hint}</small>{/if}
					</button>
				{/each}
			</div>
		</div>
	{/if}
</div>

<style>
	.tp {
		position: relative;
	}
	.icon-btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 44px;
		height: 44px;
		padding: 0;
		border-radius: 999px;
		border: 1px solid var(--line);
		background: color-mix(in srgb, var(--card) 60%, transparent);
		color: var(--ink);
		cursor: pointer;
		transition: border-color 0.25s, background 0.25s;
	}
	.icon-btn:hover,
	.icon-btn[aria-expanded='true'] {
		border-color: var(--sea);
		background: var(--card);
	}
	.pop {
		position: absolute;
		right: 0;
		top: calc(100% + 10px);
		width: 270px;
		padding: 14px;
		border-radius: 16px;
		border: 1px solid var(--line);
		background: var(--card);
		box-shadow: var(--shadow-float);
		z-index: 70;
	}
	.lbl {
		margin: 0 0 8px;
		font-size: 11px;
		font-weight: 600;
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--ink-soft);
	}
	.pals {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 6px;
		margin-bottom: 14px;
	}
	.pal {
		display: grid;
		justify-items: center;
		gap: 6px;
		padding: 8px 4px;
		border-radius: 12px;
		border: 1px solid var(--line);
		background: transparent;
		color: var(--ink);
		font: 500 13px var(--sans);
		cursor: pointer;
	}
	.pal .sw {
		width: 28px;
		height: 28px;
		border-radius: 50%;
		background: linear-gradient(135deg, var(--a) 0 55%, var(--b) 55% 100%);
	}
	.modes {
		display: grid;
		gap: 4px;
	}
	.mode {
		display: flex;
		align-items: baseline;
		justify-content: space-between;
		gap: 8px;
		padding: 8px 12px;
		border-radius: 10px;
		border: 1px solid transparent;
		background: transparent;
		color: var(--ink);
		font: 500 14px var(--sans);
		text-align: left;
		cursor: pointer;
	}
	.mode small {
		font-size: 12px;
		color: var(--ink-soft);
		font-weight: 400;
	}
	.pal:hover,
	.mode:hover {
		border-color: var(--line-strong);
	}
	.pal.on,
	.mode.on {
		border-color: var(--sea);
		background: var(--sea-mist);
	}
	@media (max-width: 560px) {
		/* на телефон менюто е по цялата ширина, за да не излиза извън екрана */
		.pop {
			position: fixed;
			left: 12px;
			right: 12px;
			top: 84px;
			width: auto;
		}
	}
	@media print {
		.tp {
			display: none;
		}
	}
</style>
