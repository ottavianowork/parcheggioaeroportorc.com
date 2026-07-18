<script>
	const faqs = [
		{
			q: 'Come funziona la navetta?',
			a: 'La navetta è inclusa nel prezzo in fascia diurna. Ti accompagna al terminal in circa 5 minuti. Per corse notturne è previsto un costo aggiuntivo da concordare in fase di prenotazione.'
		},
		{
			q: 'Il parcheggio è sicuro?',
			a: 'Sì. L\'area è completamente recintata, illuminata e videosorvegliata 24 ore su 24, 7 giorni su 7. La tua auto è al sicuro mentre sei in viaggio.'
		},
		{
			q: 'Come funzionano le tariffe?',
			a: 'Tariffe scalari: più giorni prenoti, più risparmi. Si parte da €10 per 1 giorno fino a €45 per 7 giorni. Ogni giorno extra costa solo €5. Nessun costo nascosto.'
		},
		{
			q: 'Devo prenotare o posso arrivare direttamente?',
			a: 'Consigliamo di prenotare chiamando il +39 392 055 7739 per garantirti il posto, specialmente nei periodi di alta stagione. La prenotazione è rapida: nessuna app, nessuna registrazione.'
		},
		{
			q: 'La navetta notturna è disponibile?',
			a: 'Sì, il servizio navetta è attivo anche in orario notturno con un costo aggiuntivo. Comunica l\'orario del tuo volo al momento della prenotazione e concorderemo il servizio.'
		},
		{
			q: 'Cosa succede se il mio volo è in ritardo?',
			a: 'Nessun problema. Monitoriamo i voli e ci adattiamo agli eventuali ritardi. Non ci sono costi extra per ritardi. Chiamaci appena atterri e la navetta ti verrà a prendere.'
		}
	];

	const faqSchema = JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'FAQPage',
		mainEntity: faqs.map(({ q, a }) => ({
			'@type': 'Question',
			name: q,
			acceptedAnswer: {
				'@type': 'Answer',
				text: a
			}
		}))
	});
</script>

<svelte:head>
	{@html `<script type="application/ld+json">${faqSchema}</script>`}
</svelte:head>

<section class="faq" aria-labelledby="faq-title">
	<div class="container">
		<h2 id="faq-title" class="section-title">Domande Frequenti</h2>
		<div class="faq__list">
			{#each faqs as { q, a }}
				<details class="faq__item">
					<summary class="faq__question">{q}</summary>
					<p class="faq__answer">{a}</p>
				</details>
			{/each}
		</div>
	</div>
</section>

<style>
	.faq {
		padding: var(--space-16) 0;
		background: var(--color-background);
	}
	.faq__list {
		max-width: 720px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: var(--space-3);
	}
	.faq__item {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		padding: var(--space-5) var(--space-6);
		transition: box-shadow 150ms ease;
	}
	.faq__item:hover {
		box-shadow: var(--shadow-sm);
	}
	.faq__item[open] {
		box-shadow: var(--shadow-sm);
	}
	.faq__question {
		font-family: var(--font-heading);
		font-weight: 600;
		font-size: 1.05rem;
		color: var(--color-primary);
		cursor: pointer;
		list-style: none;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: var(--space-3);
	}
	.faq__question::-webkit-details-marker {
		display: none;
	}
	.faq__question::after {
		content: '+';
		font-size: 1.5rem;
		font-weight: 400;
		color: var(--color-accent);
		flex-shrink: 0;
		transition: transform 200ms ease;
	}
	.faq__item[open] .faq__question::after {
		content: '−';
	}
	.faq__answer {
		margin-top: var(--space-4);
		color: var(--color-secondary);
		line-height: 1.7;
		font-size: 0.95rem;
	}
</style>
