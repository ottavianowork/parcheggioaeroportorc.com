<script>
	import Pricing from '$lib/components/Pricing.svelte';
</script>

<svelte:head>
	<title>Tariffe Parcheggio Aeroporto Reggio Calabria | Da €10/giorno</title>
	<meta name="description" content="Tariffe scalari del parcheggio aeroporto Reggio Calabria. Da €10 per 1 giorno a €45 per 7 giorni. Ogni giorno extra solo €5. Navetta inclusa." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/tariffe" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Tariffe Parcheggio Aeroporto Reggio Calabria</h1>
		<p class="page__lead">Tariffe trasparenti e scalari: più giorni prenoti, più risparmi. Nessun costo nascosto.</p>
		<p class="page__desc">Tutte le tariffe includono il servizio navetta gratuito in fascia diurna dal parcheggio al Terminal Tito Minniti. La navetta notturna è disponibile con un costo aggiuntivo da concordare in fase di prenotazione. Il parcheggio è aperto 24 ore su 24, 7 giorni su 7, completamente recintato e videosorvegliato.</p>
	</div>
	<Pricing />
	<div class="container page__extra">
		<h2>Cosa comprende la tariffa</h2>
		<ul>
			<li>Parcheggio in area recintata e videosorvegliata 24/7</li>
			<li>Navetta gratuita aeroporto ↔ parcheggio in fascia diurna</li>
			<li>Copertura assicurativa dell'area</li>
			<li>Assistenza telefonica sempre disponibile</li>
		</ul>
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
		margin-bottom: var(--space-4);
	}
	.page__extra ul {
		list-style: none;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: var(--space-2);
	}
	.page__extra li {
		padding: var(--space-3) var(--space-4);
		background: var(--color-muted);
		border-radius: var(--radius-md);
		font-size: 0.95rem;
		color: var(--color-secondary);
	}
	.page__extra li::before {
		content: '✓ ';
		color: var(--color-accent);
		font-weight: 700;
	}
</style>
