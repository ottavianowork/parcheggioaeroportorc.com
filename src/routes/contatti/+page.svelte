<svelte:head>
	<title>Contatti | Parcheggio Aeroporto Reggio Calabria | Chiama Ora</title>
	<meta name="description" content="Contatta il parcheggio aeroporto Reggio Calabria. Chiama il +39 392 055 7739 per prenotare. Aperti 24 ore su 24, 7 giorni su 7." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/contatti" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Contatti</h1>
		<p class="page__lead">Siamo sempre disponibili. Chiamaci per prenotare o per qualsiasi informazione.</p>
		<div class="contact-grid">
			<div class="contact-card">
				<h2>Telefono</h2>
				<p>Chiama per prenotare il tuo posto o per ricevere assistenza.</p>
				<a href="tel:+393920557739" class="contact-link">+39 392 055 7739</a>
			</div>
			<div class="contact-card">
				<h2>Orari</h2>
				<p>Aperti 24 ore su 24, 7 giorni su 7. Assistenza telefonica sempre attiva.</p>
				<p class="contact-detail">Lun-Dom 00:00-23:59</p>
			</div>
			<div class="contact-card">
				<h2>Indirizzo</h2>
				<p>Vieni a trovarci o usa la mappa per raggiungerci.</p>
				<address class="contact-detail">
					Via Aeroporto, 200m dal Terminal Tito Minniti<br />
					Reggio Calabria (RC)
				</address>
			</div>
		</div>
		<div class="cta-section">
			<h2>Pronto a prenotare?</h2>
			<p>Chiamaci ora. Nessuna app, nessuna registrazione, nessuna complicazione. Solo una voce amica al telefono.</p>
			<a href="tel:+393920557739" class="btn btn--primary">
				<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"></path></svg>
				Chiama per Prenotare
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
		margin-bottom: var(--space-8);
	}
	.contact-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-4);
		margin-bottom: var(--space-10);
	}
	@media (min-width: 640px) {
		.contact-grid {
			grid-template-columns: repeat(3, 1fr);
		}
	}
	.contact-card {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-lg);
		padding: var(--space-6);
		text-align: center;
	}
	.contact-card h2 {
		font-family: var(--font-heading);
		font-size: 1.15rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-3);
	}
	.contact-card p {
		font-size: 0.92rem;
		color: var(--color-secondary);
		margin-bottom: var(--space-3);
		line-height: 1.6;
	}
	.contact-link {
		display: inline-block;
		font-size: 1.2rem;
		font-weight: 700;
		color: var(--color-accent);
		text-decoration: none;
	}
	.contact-detail {
		font-size: 0.95rem;
		font-weight: 600;
		color: var(--color-foreground);
		font-style: normal;
	}
	.cta-section {
		text-align: center;
		background: var(--color-muted);
		border-radius: var(--radius-lg);
		padding: var(--space-8);
	}
	.cta-section h2 {
		font-family: var(--font-heading);
		font-size: 1.3rem;
		font-weight: 700;
		color: var(--color-primary);
		margin-bottom: var(--space-3);
	}
	.cta-section p {
		font-size: 1rem;
		color: var(--color-secondary);
		margin-bottom: var(--space-5);
		max-width: 55ch;
		margin-left: auto;
		margin-right: auto;
	}
</style>
