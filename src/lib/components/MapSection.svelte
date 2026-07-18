<section class="map-section" aria-labelledby="map-title">
	<div class="container map-section__inner">
		<div class="map-section__info">
			<h2 id="map-title" class="map-section__heading">Dove siamo</h2>
			<p><strong>Indirizzo:</strong> Via Aeroporto, 200m dal Terminal Tito Minniti — Reggio Calabria (RC)</p>
			<p><strong>Orari:</strong> Aperto 24 ore su 24, 7 giorni su 7</p>
			<p><strong>Telefono:</strong> <a href="tel:+393920557739">+39 392 055 7739</a></p>
			<p><strong>Tariffa:</strong> Da €10 al giorno — tariffe scalari, navetta inclusa in fascia diurna. Per il servizio notturno è previsto un costo aggiuntivo.</p>
			<a href="tel:+393920557739" class="btn btn--primary">
				<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"></path></svg>
				Chiama Ora
			</a>
		</div>
		<div class="map-section__embed">
			<iframe
				title="Mappa Parcheggio Aeroporto Reggio Calabria"
				loading="lazy"
				referrerpolicy="no-referrer-when-downgrade"
				src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1563.1234567890123!2d15.651274!3d38.074!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMzjCsDA0JzI2LjQiTiAxNcKwMzknMDQuNiJF!5e0!3m2!1sit!2sit!4v1700000000000!5m2!1sit!2sit"
				allowfullscreen
			></iframe>
		</div>
	</div>
</section>

<style>
	.map-section {
		padding: var(--space-16) 0;
		background: var(--color-background);
	}
	.map-section__inner {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-8);
		align-items: start;
	}
	@media (min-width: 768px) {
		.map-section__inner {
			grid-template-columns: 1fr 1fr;
		}
	}
	.map-section__heading {
		font-family: var(--font-heading);
		font-size: clamp(1.4rem, 3vw, 2rem);
		font-weight: 700;
		color: var(--color-primary);
		margin-bottom: var(--space-4);
	}
	.map-section__info p {
		margin-bottom: var(--space-3);
		color: var(--color-secondary);
		font-size: 1rem;
		line-height: 1.6;
	}
	.map-section__info a {
		color: var(--color-accent);
		text-decoration: underline;
		font-weight: 600;
	}
	.map-section__info .btn {
		margin-top: var(--space-4);
	}
	.map-section__embed {
		border-radius: var(--radius-lg);
		overflow: hidden;
		box-shadow: var(--shadow-sm);
		aspect-ratio: 4 / 3;
	}
	.map-section__embed iframe {
		width: 100%;
		height: 100%;
		border: 0;
		min-height: 300px;
	}
</style>
