<svelte:head>
	<title>Parcheggio Custodito Aeroporto Reggio Calabria | Area Recintata</title>
	<meta name="description" content="Parcheggio custodito a 200m dall'Aeroporto di Reggio Calabria Tito Minniti. Area recintata, posti auto sicuri. Tariffe da €10/giorno con navetta inclusa." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/servizi/custodito" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Parcheggio Custodito</h1>
		<p class="page__lead">Lascia la tua auto in un'area recintata e protetta a 200 metri dal terminal.</p>
		<p class="page__desc">Il nostro parcheggio custodito offre posti auto in un'area completamente recintata e sorvegliata. Ideale per soste brevi e lunghe. Con navetta gratuita inclusa in fascia diurna.</p>

		<section class="section">
			<h2>Caratteristiche del parcheggio</h2>
			<div class="features-grid">
				<div class="feature">
					<h3>200 metri dal terminal</h3>
					<p>La posizione più vicina all'Aeroporto di Reggio Calabria. Solo 5 minuti di navetta per raggiungere il check-in.</p>
				</div>
				<div class="feature">
					<h3>Area recintata</h3>
					<p>Parcheggio completamente recintato con accesso riservato. Nessun estraneo può accedere all'area.</p>
				</div>
				<div class="feature">
					<h3>Posti auto ampi</h3>
					<p>Spazi di parcheggio generosi, adatti a qualsiasi tipo di veicolo. Manovre facili anche con auto di grandi dimensioni.</p>
				</div>
				<div class="feature">
					<h3>Tariffe scalari</h3>
					<p>Più giorni prenoti, meno paghi al giorno. Da €10 per 1 giorno fino a €45 per 7 giorni. Ogni giorno extra solo €5.</p>
				</div>
				<div class="feature">
					<h3>Copertura assicurativa</h3>
					<p>L'area del parcheggio è coperta da assicurazione per la massima tranquillità durante il tuo viaggio.</p>
				</div>
				<div class="feature">
					<h3>Aperto 24/7</h3>
					<p>Accesso possibile a qualsiasi ora del giorno e della notte. Ci adattiamo all'orario del tuo volo.</p>
				</div>
			</div>
		</section>

		<section class="section cta">
			<h2>Prenota il tuo posto</h2>
			<p>Chiamaci per assicurarti un posto. Prenotazione semplice e veloce, nessuna app richiesta.</p>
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
	@media (min-width: 768px) {
		.features-grid {
			grid-template-columns: 1fr 1fr 1fr;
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
