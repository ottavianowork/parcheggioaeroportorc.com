<section class="pricing" aria-labelledby="pricing-title">
	<div class="container">
		<h2 id="pricing-title" class="section-title">Tariffe</h2>
		<div class="pricing__table-wrap">
			<table class="pricing__table">
				<thead>
					<tr>
						<th scope="col">Durata</th>
						<th scope="col">Prezzo totale</th>
					</tr>
				</thead>
				<tbody>
					<tr><td>1 giorno</td><td class="price">€10</td></tr>
					<tr><td>2 giorni</td><td class="price">€20</td></tr>
					<tr><td>3 giorni</td><td class="price">€25</td></tr>
					<tr><td>4 giorni</td><td class="price price--best">€30 <span class="pricing__badge">Più richiesto</span></td></tr>
					<tr><td>5 giorni</td><td class="price">€35</td></tr>
					<tr><td>6 giorni</td><td class="price">€40</td></tr>
					<tr><td>7 giorni</td><td class="price">€45</td></tr>
					<tr><td>Ogni giorno extra</td><td class="price">+€5</td></tr>
				</tbody>
			</table>
		</div>
		<p class="pricing__note">Navetta gratuita in fascia diurna. Per il servizio notturno è previsto un costo aggiuntivo. Nessun altro costo nascosto.</p>
	</div>
</section>

<style>
	.pricing {
		padding: var(--space-16) 0;
		background: var(--color-muted);
	}
	.pricing__table-wrap {
		overflow-x: auto;
		border-radius: var(--radius-lg);
		box-shadow: var(--shadow-sm);
	}
	.pricing__table {
		width: 100%;
		border-collapse: collapse;
		background: var(--color-on-primary);
		font-size: 1rem;
		min-width: 320px;
	}
	.pricing__table thead {
		background: var(--color-primary);
		color: var(--color-on-primary);
	}
	.pricing__table th {
		padding: var(--space-4) var(--space-6);
		text-align: left;
		font-weight: 600;
		font-family: var(--font-heading);
	}
	.pricing__table td {
		padding: var(--space-4) var(--space-6);
		border-bottom: 1px solid var(--color-border);
		color: var(--color-foreground);
	}
	.pricing__table tbody tr:last-child td {
		border-bottom: none;
	}
	.pricing__table tbody tr:hover {
		background: var(--color-background);
	}
	.price {
		font-weight: 700;
		color: var(--color-primary);
		white-space: nowrap;
	}
	.price--best {
		color: var(--color-accent);
	}
	.pricing__badge {
		display: inline-block;
		background: var(--color-accent);
		color: var(--color-on-primary);
		font-size: 0.75rem;
		font-weight: 700;
		padding: var(--space-1) var(--space-3);
		border-radius: var(--radius-sm);
		margin-left: var(--space-2);
		vertical-align: middle;
	}
	.pricing__note {
		text-align: center;
		margin-top: var(--space-6);
		color: var(--color-secondary);
		font-size: 0.95rem;
	}
</style>
