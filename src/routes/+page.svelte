<script lang="ts">
	/* ─────────────────────────────────────────────
	   smithing.dev — cold steel, warm hands.
	   The page rests matte and near-monochrome.
	   Whatever you touch heats instantly and cools
	   slowly: the name ignites letter by letter
	   under the cursor, links hold your warmth for
	   a moment after you leave.
	   ───────────────────────────────────────────── */

	/* ── Content ── */

	const NAME = 'smithing.dev';

	/* ── Heat ramp: cold steel → red → cherry → orange → amber → near-white ── */
	const RAMP: [number, [number, number, number]][] = [
		[0.0, [122, 112, 98]],
		[0.22, [124, 42, 16]],
		[0.45, [193, 63, 18]],
		[0.68, [236, 122, 38]],
		[0.86, [247, 181, 90]],
		[1.0, [252, 233, 196]]
	];

	function heatColor(h: number): string {
		for (let i = 0; i < RAMP.length - 1; i++) {
			const [a, ca] = RAMP[i];
			const [b, cb] = RAMP[i + 1];
			if (h >= a && h <= b) {
				const t = (h - a) / (b - a);
				const r = Math.round(ca[0] + (cb[0] - ca[0]) * t);
				const g = Math.round(ca[1] + (cb[1] - ca[1]) * t);
				const bl = Math.round(ca[2] + (cb[2] - ca[2]) * t);
				return `rgb(${r} ${g} ${bl})`;
			}
		}
		return 'rgb(122 112 98)';
	}

	/* ── Per-letter heat simulation — every .lt on the page is heatable steel ── */
	$effect(() => {
		if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;

		const letterEls = Array.from(document.querySelectorAll<HTMLElement>('.lt'));
		const heats = new Array<number>(letterEls.length).fill(0);
		let raf = 0;
		let last = 0;
		let active = false;

		/* Idle wave: when no hand is on the name, a band of heat drifts across
		   it and back. The band moves gradually, so each letter warms slow and
		   cools slow; a real cursor always takes over. */
		const hero = new Set(Array.from(document.querySelectorAll<HTMLElement>('.plate .lt')));
		const heroIdx = letterEls.flatMap((el, i) => (hero.has(el) ? [i] : []));
		const WAVE_MS = 9000; /* there and back */
		const WAVE_PEAK = 0.18; /* a faint warmth, well below a hand's fire */
		const WAVE_SIGMA = 1.5; /* in letters */
		let waveStart = -1;
		let wantWave = false;
		let lastHand = -Infinity;

		const wave = (t: number) => {
			if (wantWave) {
				waveStart = t;
				wantWave = false;
			}
			if (waveStart < 0) return false;
			const u = (t - waveStart) / WAVE_MS;
			if (u >= 1) {
				waveStart = -1;
				return false;
			}
			const x = u < 0.5 ? u * 2 : 2 - u * 2;
			const pos = -1.5 + x * (heroIdx.length + 2);
			for (let k = 0; k < heroIdx.length; k++) {
				const add = WAVE_PEAK * Math.exp(-((k - pos) ** 2) / (2 * WAVE_SIGMA ** 2));
				const i = heroIdx[k];
				if (add > heats[i]) heats[i] = add;
			}
			return true;
		};

		const apply = () => {
			for (let i = 0; i < letterEls.length; i++) {
				const el = letterEls[i];
				if (!el) continue;
				const h = heats[i];
				if (h < 0.01) {
					el.style.color = '';
					el.style.textShadow = '';
					el.style.transform = '';
				} else {
					el.style.color = heatColor(h);
					el.style.textShadow =
						h > 0.25 ? `0 0 ${Math.round(38 * h)}px rgba(236, 130, 50, ${(0.3 * h).toFixed(2)})` : '';
					el.style.transform = `translateY(${(-0.035 * h).toFixed(3)}em)`;
				}
			}
		};

		const loop = (t: number) => {
			const dt = last ? t - last : 16;
			last = t;
			const decay = Math.exp(-dt / 1600); // slow cool
			let any = wave(t);
			if (hand) warmAt(hand.x, hand.y); /* a resting hand keeps its heat */
			for (let i = 0; i < heats.length; i++) {
				heats[i] *= decay;
				if (heats[i] > 0.01) any = true;
				else heats[i] = 0;
			}
			apply();
			if (any) raf = requestAnimationFrame(loop);
			else {
				active = false;
				last = 0;
			}
		};

		const ignite = () => {
			if (!active) {
				active = true;
				last = 0;
				raf = requestAnimationFrame(loop);
			}
		};

		/* Last known cursor, so heat holds under a hand that stops moving */
		let hand: { x: number; y: number } | null = null;

		const plate = document.querySelector<HTMLElement>('.plate');

		const warmAt = (x: number, y: number) => {
			for (let i = 0; i < letterEls.length; i++) {
				const el = letterEls[i];
				if (!el) continue;
				const r = el.getBoundingClientRect();
				const dx = x - (r.left + r.width / 2);
				const dy = y - (r.top + r.height / 2);
				const s = Math.max(70, r.width); // heat radius scales with letter size
				const add = Math.exp(-(dx * dx + dy * dy) / (2 * s * s));
				if (add > heats[i]) heats[i] = Math.min(1, add);
			}
			/* only a hand actually on the name holds the wave back — heat
			   reaches well past the letters, so proximity isn't enough */
			const r = plate?.getBoundingClientRect();
			if (r && x >= r.left && x <= r.right && y >= r.top && y <= r.bottom) {
				lastHand = performance.now();
				waveStart = -1; /* the hand takes over */
			}
		};

		const onMove = (e: MouseEvent) => {
			hand = { x: e.clientX, y: e.clientY };
			warmAt(hand.x, hand.y);
			ignite();
		};
		const onLeave = () => (hand = null);

		const startWave = () => {
			if (performance.now() - lastHand < 6000) return;
			wantWave = true;
			ignite();
		};
		/* first pass once the hero has settled, then every few seconds */
		const first = setTimeout(startWave, 1400);
		const waveTimer = setInterval(startWave, WAVE_MS + 4000);

		window.addEventListener('mousemove', onMove, { passive: true });
		document.documentElement.addEventListener('mouseleave', onLeave);
		return () => {
			window.removeEventListener('mousemove', onMove);
			document.documentElement.removeEventListener('mouseleave', onLeave);
			clearTimeout(first);
			clearInterval(waveTimer);
			cancelAnimationFrame(raf);
		};
	});

</script>

<!-- ═══════════ GAMES ═══════════ -->
<nav class="games">
	<a href="https://lumbre.smithing.dev" aria-label="Tetris" title="Tetris">
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M3 5h18v6h-6v6H9v-6H3Z M9 5v6h6V5 M9 11h6" />
		</svg>
	</a>
	<a href="https://trazo.smithing.dev" aria-label="Trazo" title="Trazo">
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M3 3h18v18H3Z M9 3v18 M15 3v18 M3 9h18 M3 15h18" />
			<path class="cell" d="M4.5 4.5h3v3h-3Z M10.5 10.5h3v3h-3Z M16.5 16.5h3v3h-3Z" />
		</svg>
	</a>
	<a href="https://abisal.smithing.dev" aria-label="Abisal" title="Abisal">
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M12 6 a6 6 0 1 0 0.01 0 M12 3v3 M12 18v3 M3 12h3 M18 12h3 M5.6 5.6l2.2 2.2 M16.2 16.2l2.2 2.2 M18.4 5.6l-2.2 2.2 M7.8 16.2l-2.2 2.2" />
			<path class="cell" d="M9 9h2.5v2.5H9Z" />
		</svg>
	</a>
	<a href="https://deshielo.smithing.dev" aria-label="Deshielo" title="Deshielo">
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M3 3h8v3.5H3Z M13 3h8v3.5h-8Z M3 9h8v3.5H3Z M5 18.5h10V21H5Z" />
			<path class="cell" d="M15 12.5h3v3h-3Z" />
		</svg>
	</a>
	<a href="https://almacigo.smithing.dev" aria-label="Almácigo" title="Almácigo">
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M12 21v-9 M12 12C12 8 9 6 4 6c0 4 3 6 8 6 M12 12c0-5 3-8 8-8 0 5-3 8-8 8 M7 21h10" />
			<path class="cell" d="M10.5 15.5h3v3h-3Z" />
		</svg>
	</a>
	<a href="https://verbena.smithing.dev" aria-label="Verbena" title="Verbena">
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M12 2v3 M9 5h6 M12 5c-4.5 0-6.5 3-6.5 6.5S7.500 18 12 18s6.500-3 6.500-6.500S16.500 5 12 5 M9 18h6 M12 18v4" />
			<path class="cell" d="M12 9l2.5 2.5-2.5 2.5-2.5-2.5Z" />
		</svg>
	</a>
</nav>

<!-- ═══════════ HERO — the name is the material ═══════════ -->
<header class="hero">
	<h1 class="plate" aria-label={NAME}>
		{#each NAME.split('') as ch}
			<span class="lt" aria-hidden="true">{ch}</span>
		{/each}
	</h1>
</header>

<style>
	/* ═══════════ GAMES ═══════════ */
	.games {
		position: fixed;
		right: 2rem;
		bottom: 2rem;
		z-index: 80;
		display: flex;
		gap: 1.2rem;
	}
	/* heats fast, cools slow */
	.games a {
		display: inline-flex;
		color: var(--ink-2);
		transition: color 1.8s ease;
	}
	.games a:hover,
	.games a:focus-visible {
		color: var(--ember);
		transition: color 0.12s;
	}
	.games svg {
		width: 1.35rem;
		height: 1.35rem;
		fill: none;
		stroke: currentColor;
		stroke-width: 1.5;
		stroke-linecap: round;
		stroke-linejoin: round;
	}
	.games .cell {
		fill: currentColor;
		stroke: none;
	}

	/* ═══════════ HERO ═══════════ */
	.hero {
		min-height: 100vh;
		min-height: 100svh;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 2rem;
	}

	.plate {
		font-family: var(--font-display);
		font-weight: 900;
		font-stretch: 122%;
		font-size: clamp(2rem, 9.2vw, 8.5rem);
		line-height: 0.88;
		letter-spacing: -0.025em;
		text-transform: lowercase;
		text-align: center;
		user-select: none;
		opacity: 0;
		animation: settle 1s 0.3s ease-out forwards;
	}

	.lt {
		display: inline-block;
		color: var(--steel);
		will-change: color, transform;
	}

	/* ═══════════ MOTION ═══════════ */
	@keyframes settle {
		from {
			opacity: 0;
			transform: translateY(16px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.plate {
			opacity: 1;
			animation: none;
		}
	}

	/* ═══════════ RESPONSIVE ═══════════ */
	@media (max-width: 900px) {
		.hero {
			padding: 1.5rem;
		}
		.plate {
			font-stretch: 108%;
		}
	}

	@media (max-width: 560px) {
		.games {
			right: 1rem;
			bottom: 1rem;
		}
	}

	@media (max-width: 520px) {
		.plate {
			font-stretch: 100%;
			font-size: clamp(1.6rem, 10.5vw, 2.9rem);
		}
	}
</style>
