<svelte:head>
	<title>Videosorveglianza Parcheggio Aeroporto RC | Sicurezza 24/7</title>
	<meta name="description" content="Parcheggio videosorvegliato 24 ore su 24, 7 giorni su 7 presso l'Aeroporto di Reggio Calabria. Area illuminata e monitorata. La tua auto è al sicuro." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/servizi/videosorveglianza" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Videosorveglianza e Sicurezza</h1>
		<p class="page__lead">La tua auto monitorata 24 ore su 24, 7 giorni su 7.</p>
		<p class="page__desc">La sicurezza del tuo veicolo è la nostra priorità. L'intera area del parcheggio è coperta da un sistema di videosorveglianza attivo giorno e notte, con illuminazione completa e recinzione perimetrale.</p>

		<section class="section">
			<h2>Cosa offriamo</h2>
			<div class="features-grid">
				<div class="feature">
					<h3>Telecamere di sorveglianza</h3>
					<p>Sistema di videosorveglianza con telecamere posizionate strategicamente per coprire ogni angolo del parcheggio. Registrazione continua 24/7.</p>
				</div>
				<div class="feature">
					<h3>Illuminazione completa</h3>
					<p>Area interamente illuminata con luci a LED per garantire visibilità perfetta in ogni momento del giorno e della notte.</p>
				</div>
				<div class="feature">
					<h3>Recinzione perimetrale</h3>
					<p>Parcheggio completamente recintato con accesso controllato. Solo il personale autorizzato può accedere all'area.</p>
				</div>
				<div class="feature">
					<h3>Monitoraggio costante</h3>
					<p>Il personale monitora l'area anche durante le ore notturne. Interventi immediati in caso di necessità.</p>
				</div>
			</div>
		</section>

		<section class="section cta">
			<h2>Prenota il tuo posto sicuro</h2>
			<p>Chiamaci per garantirti un posto nel parcheggio più sicuro vicino all'Aeroporto di Reggio Calabria.</p>
			<a href="tel:+393920557739" class="btn btn--primary">
				<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"></path></svg>
				Chiama per Prenotare
			</a>
		</section>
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
	.section {
		margin-top: var(--space-10);
	}
	.section h2 {
		font-family: var(--font-heading);
		font-size: 1.3rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-5);
	}
	.section p {
		font-size: 0.95rem;
		color: var(--color-secondary);
		line-height: 1.7;
	}
	.features-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-4);
	}
	@media (min-width: 640px) {
		.features-grid {
			grid-template-columns: 1fr 1fr;
		}
	}
	.feature {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		padding: var(--space-5);
	}
	.feature h3 {
		font-family: var(--font-heading);
		font-size: 1.05rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-2);
	}
	.feature p {
		font-size: 0.92rem;
		color: var(--color-secondary);
		line-height: 1.6;
	}
	.cta {
		text-align: center;
		background: var(--color-muted);
		border-radius: var(--radius-lg);
		padding: var(--space-8);
	}
	.cta h2 {
		margin-bottom: var(--space-3);
	}
	.cta p {
		margin-bottom: var(--space-5);
	}
</style>
