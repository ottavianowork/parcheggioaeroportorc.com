<script>
	let { status, message } = $props();
</script>

<svelte:head>
	<title>{status} — Pagina non trovata — Parcheggio Aeroporto Reggio Calabria</title>
	<meta name="robots" content="noindex, follow" />
</svelte:head>

<section class="error" aria-labelledby="error-title">
	<div class="container error__inner">
		<h1 id="error-title" class="error__code">{status}</h1>
		<p class="error__message">{message || 'Pagina non trovata'}</p>
		<a href="/" class="btn btn--primary">&larr; Torna alla Home</a>
	</div>
</section>

<style>
	.error {
		padding: var(--space-20) 0;
		background: var(--color-background);
		min-height: 60vh;
		display: flex;
		align-items: center;
	}
	.error__inner {
		text-align: center;
	}
	.error__code {
		font-family: var(--font-heading);
		font-size: clamp(4rem, 10vw, 6rem);
		font-weight: 700;
		color: var(--color-primary);
		line-height: 1;
	}
	.error__message {
		font-size: 1.2rem;
		color: var(--color-secondary);
		margin: var(--space-4) 0 var(--space-8);
	}
</style>
