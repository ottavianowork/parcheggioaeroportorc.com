<script>
	import Steps from '$lib/components/Steps.svelte';
</script>

<svelte:head>
	<title>Come Funziona il Parcheggio Aeroporto RC | 3 Semplici Passi</title>
	<meta name="description" content="Scopri come funziona il parcheggio per l'Aeroporto di Reggio Calabria: arrivi, parcheggi, navetta inclusa e riparti. In 3 semplici passi." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/come-funziona" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Come Funziona il Parcheggio Aeroporto Reggio Calabria</h1>
		<p class="page__lead">Tre semplici passi per parcheggiare e volare senza pensieri.</p>
		<p class="page__desc">Il nostro servizio è pensato per essere semplice e veloce. Non servono app, registrazioni o procedure complicate. Raggiungi il parcheggio, lascia l'auto, sali in navetta. Al rientro, chiamaci e ti veniamo a prendere.</p>
	</div>
	<Steps />
	<div class="container page__extra">
		<h2>Domande frequenti sulla procedura</h2>
		<div class="faq-grid">
			<div class="faq-item">
				<h3>Quanto tempo prima del volo devo arrivare?</h3>
				<p>Consigliamo di arrivare al parcheggio almeno 2 ore prima dell'orario del volo. La navetta impiega circa 5 minuti per raggiungere il terminal.</p>
			</div>
			<div class="faq-item">
				<h3>La navetta è disponibile per tutti i voli?</h3>
				<p>Sì, il servizio navetta copre tutti i voli. In fascia diurna (6:00-22:00) è incluso nel prezzo. Per voli notturni è previsto un costo aggiuntivo.</p>
			</div>
			<div class="faq-item">
				<h3>Posso lasciare le chiavi dell'auto?</h3>
				<p>No, le chiavi restano a te. Il parcheggio è custodito ma non necessitiamo di spostare i veicoli.</p>
			</div>
			<div class="faq-item">
				<h3>Cosa faccio al rientro se il volo atterra di notte?</h3>
				<p>Chiamaci al tuo arrivo. Se hai prenotato il servizio notturno, la navetta sarà disponibile. In caso contrario, potremo comunque organizzare il trasporto con un piccolo costo aggiuntivo.</p>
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
	.faq-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-4);
		max-width: 800px;
		margin: 0 auto;
	}
	@media (min-width: 640px) {
		.faq-grid {
			grid-template-columns: 1fr 1fr;
		}
	}
	.faq-item {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		padding: var(--space-5);
	}
	.faq-item h3 {
		font-family: var(--font-heading);
		font-size: 1rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-2);
	}
	.faq-item p {
		font-size: 0.92rem;
		color: var(--color-secondary);
		line-height: 1.6;
	}
</style>
