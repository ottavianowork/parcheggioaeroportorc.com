<script>
	import Faq from '$lib/components/Faq.svelte';
</script>

<svelte:head>
	<title>FAQ Parcheggio Aeroporto Reggio Calabria | Domande Frequenti</title>
	<meta name="description" content="Domande frequenti sul parcheggio aeroporto Reggio Calabria. Navetta, tariffe, sicurezza, prenotazione, ritardi voli. Tutte le risposte." />
	<link rel="canonical" href="https://parcheggioaeroportorc.com/faq" />
</svelte:head>

<article class="page">
	<div class="container">
		<h1>Domande Frequenti</h1>
		<p class="page__lead">Tutto quello che devi sapere sul parcheggio aeroporto di Reggio Calabria.</p>
		<p class="page__desc">Abbiamo raccolto le domande più comuni dei nostri clienti. Se non trovi la risposta che cerchi, <a href="/contatti">contattaci</a> al telefono: siamo sempre disponibili.</p>
	</div>
	<Faq />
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
	.page__desc a {
		color: var(--color-accent);
		text-decoration: underline;
		font-weight: 600;
	}
</style>
