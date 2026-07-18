<script>
	import { page } from '$app/state';
	import '../app.css';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';

	const base = 'https://parcheggioaeroportorc.com';
	let breadcrumb = $derived([
		{ name: 'Home', item: `${base}/` },
		...(page.url.pathname !== '/' ? [{ name: page.url.pathname === '/privacy' ? 'Privacy' : page.url.pathname.slice(1), item: `${base}${page.url.pathname}` }] : [])
	]);

	let breadcrumbJson = $derived(JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'BreadcrumbList',
		'itemListElement': breadcrumb.map((item, i) => ({
			'@type': 'ListItem',
			'position': i + 1,
			'name': item.name,
			'item': item.item
		}))
	}));
</script>

<svelte:head>
	{@html `<script type="application/ld+json">${breadcrumbJson}</script>`}
</svelte:head>

<Header />
<main id="main">
	<slot />
</main>
<Footer />
