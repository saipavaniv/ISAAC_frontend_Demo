<script lang="ts">
	let { currentPath = '/' } = $props();

	let isMenuOpen = $state(false);

	const navLinks = [
		{ href: '/', label: 'Home' },
		{ href: '/gallery', label: 'Gallery' },
		{ href: '/resources', label: 'Resources' },
		{ href: '/articles', label: 'Articles' },
		{ href: '/explore', label: 'Explore' },
		{ href: '/institutes', label: 'Institutes' },
		{ href: '/about', label: 'About' }
	];

	const joinFormUrl = 'https://forms.google.com'; // Replace with actual form URL

	function toggleMenu() {
		isMenuOpen = !isMenuOpen;
	}

	function closeMenu() {
		isMenuOpen = false;
	}
</script>

<nav class="fixed top-4 left-4 right-4 z-50 glass rounded-2xl">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="flex items-center justify-between h-16">
			<!-- Logo -->
			<a href="/" class="flex items-center gap-3 group">
				<div
					class="w-10 h-10 rounded-xl bg-gradient-to-br from-primary to-cosmic-purple flex items-center justify-center"
				>
					<span class="text-white font-bold text-lg font-heading">I</span>
				</div>
				<span
					class="font-heading font-bold text-xl text-text-primary group-hover:text-primary-glow transition-colors hidden sm:block"
					>ISAAC</span
				>
			</a>

			<!-- Desktop Navigation -->
			<div class="hidden lg:flex items-center gap-1">
				{#each navLinks as link}
					<a
						href={link.href}
						class="px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 cursor-pointer
                   {currentPath === link.href
							? 'text-primary bg-primary/10'
							: 'text-text-secondary hover:text-text-primary hover:bg-white/5'}"
					>
						{link.label}
					</a>
				{/each}
			</div>

			<!-- Join Us Button & Mobile Menu Toggle -->
			<div class="flex items-center gap-3">
				<a
					href={joinFormUrl}
					target="_blank"
					rel="noopener noreferrer"
					class="btn-primary text-sm py-2 px-4"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="w-4 h-4"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
						<circle cx="9" cy="7" r="4" />
						<line x1="19" x2="19" y1="8" y2="14" />
						<line x1="22" x2="16" y1="11" y2="11" />
					</svg>
					<span class="hidden sm:inline">Join Us</span>
				</a>

				<!-- Mobile Menu Button -->
				<button
					onclick={toggleMenu}
					class="lg:hidden p-2 rounded-lg text-text-secondary hover:text-text-primary hover:bg-white/10 transition-colors cursor-pointer"
					aria-label="Toggle menu"
				>
					{#if isMenuOpen}
						<svg
							xmlns="http://www.w3.org/2000/svg"
							class="w-6 h-6"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
						>
							<line x1="18" x2="6" y1="6" y2="18" />
							<line x1="6" x2="18" y1="6" y2="18" />
						</svg>
					{:else}
						<svg
							xmlns="http://www.w3.org/2000/svg"
							class="w-6 h-6"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
						>
							<line x1="4" x2="20" y1="6" y2="6" />
							<line x1="4" x2="20" y1="12" y2="12" />
							<line x1="4" x2="20" y1="18" y2="18" />
						</svg>
					{/if}
				</button>
			</div>
		</div>
	</div>

	<!-- Mobile Menu Overlay -->
	{#if isMenuOpen}
		<!-- svelte-ignore a11y_click_events_have_key_events -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="lg:hidden fixed inset-0 bg-cosmic-bg/80 backdrop-blur-sm z-40" onclick={closeMenu}>
		</div>
	{/if}

	<!-- Mobile Menu Panel -->
	{#if isMenuOpen}
		<div
			class="lg:hidden fixed top-0 right-0 h-full w-72 glass-card z-50 p-6 animate-slide-in"
			style="animation: slide-in 0.3s ease-out forwards"
		>
			<div class="flex justify-end mb-8">
				<button
					onclick={closeMenu}
					class="p-2 rounded-lg text-text-secondary hover:text-text-primary hover:bg-white/10 transition-colors cursor-pointer"
					aria-label="Close menu"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="w-6 h-6"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<line x1="18" x2="6" y1="6" y2="18" />
						<line x1="6" x2="18" y1="6" y2="18" />
					</svg>
				</button>
			</div>

			<div class="flex flex-col gap-2">
				{#each navLinks as link}
					<a
						href={link.href}
						onclick={closeMenu}
						class="px-4 py-3 rounded-xl text-base font-medium transition-all duration-200 cursor-pointer
                   {currentPath === link.href
							? 'text-primary bg-primary/10'
							: 'text-text-secondary hover:text-text-primary hover:bg-white/5'}"
					>
						{link.label}
					</a>
				{/each}
			</div>

			<div class="mt-8 pt-8 border-t border-white/10">
				<a
					href={joinFormUrl}
					target="_blank"
					rel="noopener noreferrer"
					class="btn-primary w-full justify-center"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="w-5 h-5"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
						<circle cx="9" cy="7" r="4" />
						<line x1="19" x2="19" y1="8" y2="14" />
						<line x1="22" x2="16" y1="11" y2="11" />
					</svg>
					Join Us
				</a>
			</div>
		</div>
	{/if}
</nav>
