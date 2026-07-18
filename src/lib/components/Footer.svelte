<footer class="footer">
	<div class="container">
		<nav class="footer__nav" aria-label="Navigazione secondaria">
			<div class="footer__col">
				<strong class="footer__title">Servizi</strong>
				<a href="/servizi/navetta">Navetta</a>
				<a href="/servizi/videosorveglianza">Sicurezza</a>
				<a href="/servizi/custodito">Parcheggio</a>
			</div>
			<div class="footer__col">
				<strong class="footer__title">Info</strong>
				<a href="/tariffe">Tariffe</a>
				<a href="/come-funziona">Come Funziona</a>
				<a href="/faq">FAQ</a>
			</div>
			<div class="footer__col">
				<strong class="footer__title">Contatti</strong>
				<a href="/dove-siamo">Dove Siamo</a>
				<a href="/contatti">Contatti</a>
				<a href="/privacy">Privacy</a>
			</div>
		</nav>
		<div class="footer__bottom">
			<p>© 2025 Parcheggio Aeroporto RC — Tutti i diritti riservati.</p>
			<p>Parcheggio privato per Aeroporto di Reggio Calabria "Tito Minniti".</p>
			<p><a href="tel:+393920557739">+39 392 055 7739</a></p>
		</div>
	</div>
</footer>

<style>
	.footer {
		background: var(--color-primary);
		color: var(--color-on-primary);
		padding: var(--space-8) 0;
		font-size: 0.9rem;
		opacity: 0.9;
	}
	.footer__nav {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
		gap: var(--space-6);
		margin-bottom: var(--space-6);
		padding-bottom: var(--space-6);
		border-bottom: 1px solid rgba(255,255,255,0.15);
	}
	.footer__col {
		display: flex;
		flex-direction: column;
		gap: var(--space-2);
	}
	.footer__title {
		font-family: var(--font-heading);
		font-size: 0.85rem;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		margin-bottom: var(--space-1);
		opacity: 0.7;
	}
	.footer__col a {
		color: var(--color-on-primary);
		font-size: 0.85rem;
		text-decoration: none;
		opacity: 0.9;
		transition: opacity 150ms ease;
	}
	.footer__col a:hover {
		opacity: 1;
		text-decoration: underline;
	}
	.footer__bottom {
		text-align: center;
		opacity: 0.8;
		font-size: 0.82rem;
	}
	.footer__bottom p {
		margin-bottom: var(--space-1);
	}
	.footer__bottom a {
		color: var(--color-on-primary);
		font-weight: 600;
	}
	.footer a {
		color: var(--color-on-primary);
		text-decoration: underline;
		font-weight: 600;
	}
</style>
