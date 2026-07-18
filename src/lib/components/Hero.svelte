<section class="hero" aria-labelledby="hero-headline">
	<div class="container hero__inner">
		<span class="hero__badge">
			<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
			A soli 200 metri dal Terminal
		</span>
		<h1 id="hero-headline" class="hero__headline">
			Parcheggio <span class="hero__highlight">sicuro e videosorvegliato</span> per l'Aeroporto di Reggio Calabria
		</h1>
		<div class="hero__price">Da €10 / giorno</div>
		<p class="hero__sub">Tariffe scalari: più giorni prenoti, più risparmi. Navetta gratuita in fascia diurna. Per corse notturne è previsto un costo aggiuntivo. Area recintata e illuminata.</p>
		<div class="hero__cta-row">
			<a href="tel:+393920557739" class="btn btn--hero">
				<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"></path></svg>
				Chiama per Prenotare
			</a>
		</div>
	</div>
</section>

<style>
	.hero {
		background: var(--color-primary);
		color: var(--color-on-primary);
		padding: var(--space-16) 0 var(--space-12);
	}
	.hero__inner {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: var(--space-4);
	}
	.hero__badge {
		display: inline-flex;
		align-items: center;
		gap: var(--space-2);
		background: rgba(255,255,255,0.12);
		color: var(--color-on-primary);
		padding: var(--space-2) var(--space-4);
		border-radius: var(--radius-lg);
		font-size: 0.9rem;
		font-weight: 500;
		margin-bottom: var(--space-2);
	}
	.hero__headline {
		font-family: var(--font-heading);
		font-size: clamp(1.75rem, 4vw, 2.75rem);
		font-weight: 700;
		line-height: 1.25;
		max-width: 18ch;
	}
	.hero__highlight {
		color: #38bdf8;
	}
	.hero__price {
		font-family: var(--font-heading);
		font-size: clamp(1.25rem, 2.5vw, 1.5rem);
		font-weight: 600;
		color: #e2e8f0;
	}
	.hero__sub {
		font-size: 1.05rem;
		color: #cbd5e1;
		max-width: 55ch;
		line-height: 1.7;
	}
	.hero__cta-row {
		margin-top: var(--space-2);
	}
</style>
