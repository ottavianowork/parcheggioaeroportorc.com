<script>
	import Hero from '$lib/components/Hero.svelte';
	import Features from '$lib/components/Features.svelte';
	import Pricing from '$lib/components/Pricing.svelte';
	import Steps from '$lib/components/Steps.svelte';
	import CtaBand from '$lib/components/CtaBand.svelte';
	import Faq from '$lib/components/Faq.svelte';
	import MapSection from '$lib/components/MapSection.svelte';
</script>

<svelte:head>
	<title>Parcheggio Aeroporto Reggio Calabria | Da €10/giorno | Navetta Inclusa</title>
	<meta name="description" content="Parcheggio sicuro e videosorvegliato a 200m dall'Aeroporto di Reggio Calabria Tito Minniti. Navetta gratuita, tariffe da €10/giorno. Prenota al +39 392 055 7739." />
</svelte:head>

<Hero />
<Features />
<Pricing />
<Steps />
<section class="page-links" aria-labelledby="links-title">
	<div class="container">
		<h2 id="links-title">Scopri i nostri servizi</h2>
		<div class="links-grid">
			<a href="/tariffe" class="link-card">Tariffe Chiare →</a>
			<a href="/come-funziona" class="link-card">Come Funziona →</a>
			<a href="/servizi/navetta" class="link-card">Navetta Aeroporto →</a>
			<a href="/servizi/videosorveglianza" class="link-card">Sicurezza 24/7 →</a>
			<a href="/faq" class="link-card">Domande Frequenti →</a>
			<a href="/dove-siamo" class="link-card">Dove Siamo →</a>
		</div>
	</div>
</section>
<CtaBand />
<Faq />
<MapSection />

<style>
	.page-links {
		padding: var(--space-12) 0;
		background: var(--color-muted);
	}
	.page-links h2 {
		font-family: var(--font-heading);
		font-size: clamp(1.4rem, 3vw, 1.8rem);
		font-weight: 700;
		color: var(--color-primary);
		text-align: center;
		margin-bottom: var(--space-6);
	}
	.links-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: var(--space-3);
		max-width: 700px;
		margin: 0 auto;
	}
	.link-card {
		display: block;
		padding: var(--space-4) var(--space-5);
		background: var(--color-on-primary);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		font-weight: 600;
		color: var(--color-primary);
		text-decoration: none;
		text-align: center;
		transition: box-shadow 150ms ease, transform 150ms ease;
		font-size: 0.95rem;
	}
	.link-card:hover {
		box-shadow: var(--shadow-sm);
		transform: translateY(-2px);
	}
</style>
