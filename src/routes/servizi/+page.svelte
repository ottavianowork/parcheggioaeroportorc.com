<svelte:head>
	<title>Servizi Parcheggio Aeroporto Reggio Calabria | Navetta, Sicurezza, Parcheggio</title>
	<meta name="description" content="Scopri i servizi del parcheggio aeroporto Reggio Calabria: navetta gratuita, videosorveglianza 24/7, parcheggio custodito a 200m dal Terminal Tito Minniti." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/servizi" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>I Nostri Servizi</h1>
		<p class="page__lead">Tutto ciò che ti serve per parcheggiare e volare in tranquillità.</p>
		<p class="page__desc">Offriamo un servizio completo per chi parte dall'Aeroporto di Reggio Calabria. Dalla navetta gratuita alla videosorveglianza 24 ore su 24, pensiamo a tutto noi.</p>
		<div class="services-grid">
			<a href="/servizi/navetta" class="service-card">
				<h2>Navetta Aeroporto</h2>
				<p>Servizio navetta gratuito incluso in fascia diurna. Ti accompagniamo al terminal in 5 minuti. Disponibile anche in orario notturno.</p>
				<span class="service-link">Scopri di più →</span>
			</a>
			<a href="/servizi/videosorveglianza" class="service-card">
				<h2>Videosorveglianza 24/7</h2>
				<p>Area completamente videosorvegliata e illuminata 24 ore su 24. La tua auto è monitorata costantemente mentre sei in viaggio.</p>
				<span class="service-link">Scopri di più →</span>
			</a>
			<a href="/servizi/custodito" class="service-card">
				<h2>Parcheggio Custodito</h2>
				<p>Area recintata e custodita. Posti auto sicuri a soli 200 metri dal Terminal Tito Minniti. Tariffe scalari da €10 al giorno.</p>
				<span class="service-link">Scopri di più →</span>
			</a>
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
		margin: 0 auto var(--space-8);
		line-height: 1.7;
	}
	.services-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-4);
	}
	@media (min-width: 640px) {
		.services-grid {
			grid-template-columns: repeat(3, 1fr);
		}
	}
	.service-card {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-lg);
		padding: var(--space-6);
		text-decoration: none;
		transition: transform 200ms ease, box-shadow 200ms ease;
		display: flex;
		flex-direction: column;
	}
	.service-card:hover {
		transform: translateY(-4px);
		box-shadow: var(--shadow-md);
	}
	.service-card h2 {
		font-family: var(--font-heading);
		font-size: 1.15rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-3);
	}
	.service-card p {
		font-size: 0.92rem;
		color: var(--color-secondary);
		line-height: 1.6;
		flex: 1;
		margin-bottom: var(--space-3);
	}
	.service-link {
		font-size: 0.9rem;
		font-weight: 600;
		color: var(--color-accent);
	}
</style>
