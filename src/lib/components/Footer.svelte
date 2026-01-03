<script lang="ts">
	const currentYear = new Date().getFullYear();

	const quickLinks = [
		{ href: '/', label: 'Home' },
		{ href: '/gallery', label: 'Gallery' },
		{ href: '/resources', label: 'Resources' },
		{ href: '/articles', label: 'Articles' },
		{ href: '/explore', label: 'Explore' },
		{ href: '/institutes', label: 'Institutes' },
		{ href: '/about', label: 'About Us' }
	];

	const socialLinks = [
		{
			href: 'https://instagram.com',
			label: 'Instagram',
			icon: 'M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z'
		},
		{
			href: 'https://twitter.com',
			label: 'X (Twitter)',
			icon: 'M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z'
		},
		{
			href: 'https://linkedin.com',
			label: 'LinkedIn',
			icon: 'M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z'
		},
		{
			href: 'https://youtube.com',
			label: 'YouTube',
			icon: 'M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z'
		}
	];

	const contactEmail = 'isaac.astro@example.com'; // Replace with actual email
</script>

<footer class="relative mt-20 border-t border-white/10">
	<!-- Cosmic glow effect -->
	<div
		class="absolute inset-0 bg-gradient-to-t from-primary/5 via-transparent to-transparent pointer-events-none"
	></div>

	<div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12">
			<!-- Brand Section -->
			<div class="lg:col-span-1">
				<div class="flex items-center gap-3 mb-4">
					<div
						class="w-12 h-12 rounded-xl bg-gradient-to-br from-primary to-cosmic-purple flex items-center justify-center"
					>
						<span class="text-white font-bold text-xl font-heading">I</span>
					</div>
				</div>
				<h3 class="font-heading font-bold text-lg text-text-primary mb-2">
					Indian Synergy of Astronomy and Astrophysics Clubs
				</h3>
				<p class="text-text-secondary text-sm leading-relaxed">
					A pan-India initiative connecting student astronomy clubs, sharing knowledge, and making
					astronomy education accessible across India.
				</p>
			</div>

			<!-- Quick Links -->
			<div>
				<h4 class="font-heading font-semibold text-text-primary mb-4">Useful Links</h4>
				<ul class="space-y-2">
					{#each quickLinks as link}
						<li>
							<a
								href={link.href}
								class="text-text-secondary hover:text-primary transition-colors text-sm cursor-pointer"
							>
								{link.label}
							</a>
						</li>
					{/each}
				</ul>
			</div>

			<!-- Contact -->
			<div>
				<h4 class="font-heading font-semibold text-text-primary mb-4">Contact</h4>
				<a
					href="mailto:{contactEmail}"
					class="inline-flex items-center gap-2 text-text-secondary hover:text-primary transition-colors text-sm cursor-pointer"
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
						<rect width="20" height="16" x="2" y="4" rx="2" />
						<path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
					</svg>
					{contactEmail}
				</a>
			</div>

			<!-- Social Links -->
			<div>
				<h4 class="font-heading font-semibold text-text-primary mb-4">Follow Us</h4>
				<div class="flex items-center gap-3">
					{#each socialLinks as social}
						<a
							href={social.href}
							target="_blank"
							rel="noopener noreferrer"
							class="w-10 h-10 rounded-lg bg-white/5 flex items-center justify-center text-text-secondary hover:bg-primary/20 hover:text-primary transition-all cursor-pointer"
							aria-label={social.label}
						>
							<svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
								<path d={social.icon} />
							</svg>
						</a>
					{/each}
				</div>
			</div>
		</div>

		<!-- Bottom Bar -->
		<div class="mt-12 pt-8 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-4">
			<p class="text-text-muted text-sm">
				© {currentYear} ISAAC. All rights reserved.
			</p>
			<p class="text-text-muted text-sm">
				Made with
				<span class="text-star-gold">★</span>
				by the ISAAC Web Team
			</p>
		</div>
	</div>
</footer>
