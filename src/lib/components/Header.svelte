<header class="header">
	<a href="#main" class="skip-link">Salta al contenuto principale</a>
	<nav class="container header__inner" aria-label="Navigazione principale">
		<a href="/" class="header__logo" aria-label="Parcheggio Aeroporto RC - Home">
			<div class="header__logo-icon" aria-hidden="true">
				<svg width="22" height="22" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 16h2.5l1.5-5h12l1.5 5H28"/><rect x="2" y="16" width="28" height="8" rx="2"/><circle cx="8" cy="24" r="3"/><circle cx="24" cy="24" r="3"/></svg>
			</div>
			<span>Parcheggio Aeroporto RC</span>
		</a>
		<a href="tel:+393920557739" class="header__phone" aria-label="Chiama ora +39 392 055 7739">
			<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.362 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0122 16.92z"></path></svg>
			<span class="header__phone-text">+39 392 055 7739</span>
		</a>
	</nav>
</header>

<style>
	.header {
		position: sticky;
		top: 0;
		z-index: 100;
		background: var(--color-primary);
		box-shadow: var(--shadow-sm);
	}
	.header__inner {
		display: flex;
		align-items: center;
		justify-content: space-between;
		height: 72px;
	}
	.header__logo {
		display: flex;
		align-items: center;
		gap: var(--space-2);
		font-weight: 700;
		font-size: 1.15rem;
		color: var(--color-on-primary);
		font-family: var(--font-heading);
	}
	.header__logo-icon {
		display: flex;
		align-items: center;
		justify-content: center;
		color: var(--color-on-primary);
	}
	.header__phone {
		display: flex;
		align-items: center;
		gap: var(--space-2);
		color: var(--color-on-primary);
		font-weight: 600;
		font-size: 1rem;
		padding: var(--space-2) var(--space-3);
		border-radius: var(--radius-md);
		transition: background 150ms ease;
	}
	.header__phone:hover {
		background: rgba(255,255,255,0.1);
	}
	.header__phone svg {
		flex-shrink: 0;
	}
	@media (max-width: 639px) {
		.header__logo {
			font-size: 0.95rem;
		}
		.header__phone-text {
			display: none;
		}
		.header__phone {
			padding: var(--space-2);
		}
	}
</style>
