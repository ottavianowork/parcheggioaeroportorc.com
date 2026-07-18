<section class="how-it-works" aria-labelledby="steps-title">
	<div class="container">
		<h2 id="steps-title" class="section-title">Come funziona</h2>
		<div class="steps">
			<div class="step">
				<div class="step__number" aria-hidden="true">1</div>
				<h3 class="step__title">Arrivi e Parcheggi</h3>
				<p class="step__desc">Raggiungi il parcheggio a 200m dall'aeroporto. Lascia la tua auto in un'area recintata e sorvegliata.</p>
			</div>
			<div class="step">
				<div class="step__number" aria-hidden="true">2</div>
				<h3 class="step__title">Navetta Inclusa</h3>
				<p class="step__desc">La nostra navetta ti accompagna al terminal in 5 minuti. Servizio gratuito in fascia diurna, costo aggiuntivo per corse notturne.</p>
			</div>
			<div class="step">
				<div class="step__number" aria-hidden="true">3</div>
				<h3 class="step__title">Torni e Riparti</h3>
				<p class="step__desc">Al rientro, chiamaci e la navetta ti viene a prendere al terminal. Ritrovi l'auto come l'hai lasciata.</p>
			</div>
		</div>
	</div>
</section>

<style>
	.how-it-works {
		padding: var(--space-16) 0;
		background: var(--color-background);
	}
	.steps {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-8);
	}
	@media (min-width: 768px) {
		.steps {
			grid-template-columns: repeat(3, 1fr);
		}
	}
	.step {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: var(--space-3);
		padding: var(--space-6);
		position: relative;
	}
	.step__number {
		width: 48px;
		height: 48px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: var(--color-accent);
		color: var(--color-on-primary);
		font-family: var(--font-heading);
		font-weight: 700;
		font-size: 1.25rem;
		border-radius: 50%;
		flex-shrink: 0;
	}
	.step__title {
		font-family: var(--font-heading);
		font-size: 1.15rem;
		font-weight: 600;
		color: var(--color-primary);
	}
	.step__desc {
		font-size: 0.95rem;
		color: var(--color-secondary);
		line-height: 1.6;
		max-width: 40ch;
	}
</style>
