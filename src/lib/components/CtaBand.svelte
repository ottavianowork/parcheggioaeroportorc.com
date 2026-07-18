<section class="cta-band" aria-labelledby="cta-title">
	<div class="container cta-band__inner">
		<h2 id="cta-title" class="cta-band__title">Prenota il tuo posto auto in 30 secondi</h2>
		<a href="tel:+393920557739" class="cta-band__phone" aria-label="Chiama +39 392 055 7739">+39 392 055 7739</a>
		<p class="cta-band__sub">Chiamata diretta. Nessuna registrazione. Nessuna app. Solo una telefonata.</p>
	</div>
</section>

<style>
	.cta-band {
		background: var(--color-accent);
		color: var(--color-on-primary);
		padding: var(--space-12) 0;
	}
	.cta-band__inner {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: var(--space-4);
	}
	.cta-band__title {
		font-family: var(--font-heading);
		font-size: clamp(1.4rem, 3vw, 2rem);
		font-weight: 700;
		line-height: 1.3;
	}
	.cta-band__phone {
		font-family: var(--font-heading);
		font-size: clamp(1.5rem, 3vw, 2.25rem);
		font-weight: 700;
		color: var(--color-on-primary);
		padding: var(--space-3) var(--space-8);
		border: 2px solid var(--color-on-primary);
		border-radius: var(--radius-lg);
		transition: background 150ms ease, color 150ms ease;
	}
	.cta-band__phone:hover {
		background: var(--color-on-primary);
		color: var(--color-accent);
	}
	.cta-band__sub {
		font-size: 1rem;
		opacity: 0.9;
		max-width: 45ch;
	}
</style>
