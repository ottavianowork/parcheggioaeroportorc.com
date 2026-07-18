<section class="value-props" aria-labelledby="vp-title">
	<div class="container">
		<h2 id="vp-title" class="section-title">Perché scegliere il nostro parcheggio</h2>
		<div class="value-props__inner">
			<article class="vp-card">
				<div class="vp-card__icon" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
				</div>
				<h3 class="vp-card__title">Navetta Inclusa</h3>
				<p class="vp-card__desc">Servizio navetta incluso nel prezzo in fascia diurna. Per corse in orario notturno è richiesto un costo aggiuntivo da concordare in fase di prenotazione.</p>
			</article>
			<article class="vp-card">
				<div class="vp-card__icon" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path></svg>
				</div>
				<h3 class="vp-card__title">Area Sicura e Monitorata</h3>
				<p class="vp-card__desc">Area completamente recintata, illuminata e videosorvegliata 24 ore su 24. La tua auto è al sicuro mentre voli.</p>
			</article>
			<article class="vp-card">
				<div class="vp-card__icon" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
				</div>
				<h3 class="vp-card__title">A 200 Metri dal Terminal</h3>
				<p class="vp-card__desc">Solo 5 minuti di navetta dall'aeroporto. Lascia l'auto e sei subito al check-in. Zero stress.</p>
			</article>
		</div>
	</div>
</section>

<style>
	.value-props {
		padding: var(--space-16) 0;
		background: var(--color-background);
	}
	.value-props__inner {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-6);
	}
	@media (min-width: 768px) {
		.value-props__inner {
			grid-template-columns: repeat(3, 1fr);
		}
	}
	.vp-card {
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-lg);
		padding: var(--space-8) var(--space-6);
		text-align: center;
		box-shadow: var(--shadow-sm);
		transition: transform 200ms ease, box-shadow 200ms ease;
	}
	.vp-card:hover {
		transform: translateY(-4px);
		box-shadow: var(--shadow-md);
	}
	.vp-card__icon {
		width: 56px;
		height: 56px;
		margin: 0 auto var(--space-4);
		display: flex;
		align-items: center;
		justify-content: center;
		background: var(--color-muted);
		border-radius: var(--radius-md);
		color: var(--color-accent);
	}
	.vp-card__icon svg {
		width: 28px;
		height: 28px;
	}
	.vp-card__title {
		font-family: var(--font-heading);
		font-size: 1.15rem;
		font-weight: 600;
		color: var(--color-primary);
		margin-bottom: var(--space-2);
	}
	.vp-card__desc {
		font-size: 0.95rem;
		color: var(--color-secondary);
		line-height: 1.6;
	}
</style>
