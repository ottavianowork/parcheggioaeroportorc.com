<script>
	import MapSection from '$lib/components/MapSection.svelte';
</script>

<svelte:head>
	<title>Dove Siamo | Parcheggio Aeroporto Reggio Calabria | A 200m dal Terminal</title>
	<meta name="description" content="Il parcheggio si trova a 200 metri dal Terminal Tito Minniti dell'Aeroporto di Reggio Calabria. Mappa, indicazioni e orari. Navetta inclusa." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/dove-siamo" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Dove Siamo</h1>
		<p class="page__lead">A soli 200 metri dal Terminal Tito Minniti dell'Aeroporto di Reggio Calabria.</p>
		<p class="page__desc">Il nostro parcheggio si trova in Via Aeroporto, a 200 metri dall'ingresso del terminal. La posizione strategica ti permette di raggiungere il check-in in circa 5 minuti con la nostra navetta gratuita.</p>
	</div>
	<MapSection />
	<div class="container page__extra">
		<h2>Come raggiungerci</h2>
		<div class="directions-grid">
			<div class="dir-card">
				<h3>Dall'Autostrada A2</h3>
				<p>Prendi l'uscita Aeroporto e segui le indicazioni per il Terminal Tito Minniti. Il parcheggio si trova sulla sinistra, 200 metri prima dell'ingresso aeroporto.</p>
			</div>
			<div class="dir-card">
				<h3>Dal Centro di Reggio Calabria</h3>
				<p>Percorri Viale Calabria in direzione sud seguendo le indicazioni per l'aeroporto. Il parcheggio è a circa 5 km dal centro città.</p>
			</div>
			<div class="dir-card">
				<h3>Da Villa San Giovanni</h3>
				<p>Prendi l'A2 in direzione Reggio Calabria. Esci al casello Aeroporto. Segui le indicazioni per il terminal — siamo a 200 metri prima.</p>
			</div>
		</div>
	</div>
</article>

<style>
	.page {
		padding: var(--space-12) 0 var(--space-16);
	}
	h1 {
		font-family: var(--font-heading);
		font-size: clamp(1.6rem, 3vw, 2.2rem);
		font-weight: 700;
		color: var(--color-primary);
		text-align: center;
		margin-bottom: var(--space-4);
	}
	.page__lead {
		text-align: center;
		font-size: 1.1rem;
		color: var(--color-accent);
		font-weight: 600;
		margin-bottom: var(--space-4);
	}
	.page__desc {
		text-align: center;
		font-size: 1rem;
		color: var(--color-secondary);
		max-width: 65ch;
		margin: 0 auto var(--space-4);
		line-height: 1.7;
	}
	.page__extra {
		margin-top: var(--space-10);
	}
	.page__extra h2 {
		font-family: var(--font-heading);
		font-size: 1.3rem;
		font-weight: 600;
		color: var(--color-primary);
		text-align: center;
		margin-bottom: var(--space-8);
	}
	.directions-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-4);
		max-width: 900px;
		margin: 0 auto;
	}
	@media (min-width: 640px) {
		.directions-grid {
			grid-template-columns: repeat(3, 1fr);
		}
	}
	.dir-card {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		padding: var(--space-5);
	}
	.dir-card h3 {
		font-family: var(--font-heading);
		font-size: 1rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-2);
	}
	.dir-card p {
		font-size: 0.92rem;
		color: var(--color-secondary);
		line-height: 1.6;
	}
</style>
