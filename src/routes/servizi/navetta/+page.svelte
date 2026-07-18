<svelte:head>
	<title>Navetta Aeroporto Reggio Calabria | Servizio Gratuito Incluso</title>
	<meta name="description" content="Servizio navetta gratuito dal parcheggio al Terminal Tito Minniti dell'Aeroporto di Reggio Calabria. Solo 5 minuti. Disponibile anche notturno." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/servizi/navetta" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Servizio Navetta Aeroporto</h1>
		<p class="page__lead">Dal parcheggio al terminal in 5 minuti. Servizio incluso nella tariffa.</p>
		<p class="page__desc">La navetta è il cuore del nostro servizio. Ti accompagna dal parcheggio direttamente all'ingresso del Terminal Tito Minniti in circa 5 minuti. Zero stress, zero attese.</p>

		<section class="section">
			<h2>Come funziona</h2>
			<ol class="steps-list">
				<li><strong>Arrivo:</strong> Raggiungi il parcheggio e lasci l'auto nell'area custodita.</li>
				<li><strong>Imbarco navetta:</strong> La navetta è pronta per accompagnarti al terminal. Partenza immediata.</li>
				<li><strong>Arrivo al terminal:</strong> In 5 minuti sei al check-in. La navetta ti lascia direttamente all'ingresso partenze.</li>
				<li><strong>Rientro:</strong> Al tuo ritorno, chiama il numero +39 392 055 7739. La navetta ti viene a prendere al terminal.</li>
			</ol>
		</section>

		<section class="section">
			<h2>Orari del servizio</h2>
			<div class="schedule-grid">
				<div class="schedule-card">
					<h3>Fascia Diurna (6:00 – 22:00)</h3>
					<p>Servizio incluso nella tariffa del parcheggio. Nessun costo aggiuntivo.</p>
				</div>
				<div class="schedule-card">
					<h3>Fascia Notturna (22:00 – 6:00)</h3>
					<p>Servizio disponibile con un piccolo costo aggiuntivo da concordare in fase di prenotazione.</p>
				</div>
			</div>
		</section>

		<section class="section">
			<h2>Per ogni evenienza</h2>
			<p>Monitoriamo i voli in tempo reale. Se il tuo volo è in ritardo, la navetta si adatta ai nuovi orari senza costi aggiuntivi. Se atterri in orario notturno e hai prenotato il servizio, ti veniamo a prendere senza problemi.</p>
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
		margin-bottom: var(--space-4);
	}
	.section p {
		font-size: 0.95rem;
		color: var(--color-secondary);
		line-height: 1.7;
	}
	.steps-list {
		list-style: none;
		padding: 0;
		counter-reset: step;
		display: flex;
		flex-direction: column;
		gap: var(--space-3);
	}
	.steps-list li {
		counter-increment: step;
		padding: var(--space-4) var(--space-5);
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		font-size: 0.95rem;
		color: var(--color-secondary);
		line-height: 1.6;
	}
	.steps-list li::before {
		content: counter(step) '. ';
		font-weight: 700;
		color: var(--color-accent);
	}
	.schedule-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-4);
	}
	@media (min-width: 640px) {
		.schedule-grid {
			grid-template-columns: 1fr 1fr;
		}
	}
	.schedule-card {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		padding: var(--space-5);
	}
	.schedule-card h3 {
		font-family: var(--font-heading);
		font-size: 1rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-2);
	}
	.schedule-card p {
		font-size: 0.92rem;
		color: var(--color-secondary);
		line-height: 1.6;
	}
</style>
