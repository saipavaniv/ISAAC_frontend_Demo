<script lang="ts">
	// Sample resources data
	const resources = [
		{
			category: 'Learning Materials',
			items: [
				{
					title: 'Introduction to Astrophysics',
					description: 'A comprehensive guide covering fundamental concepts in astrophysics.',
					type: 'PDF',
					url: '#',
					source: 'IUCAA'
				},
				{
					title: 'Telescope Operation Guide',
					description: 'Step-by-step instructions for operating different types of telescopes.',
					type: 'PDF',
					url: '#',
					source: 'ISAAC Web Team'
				},
				{
					title: 'Astrophotography Basics',
					description: 'Learn the fundamentals of capturing stunning images of the night sky.',
					type: 'Video',
					url: '#',
					source: 'Astronomy Club, IIT Bombay'
				}
			]
		},
		{
			category: 'Open Source Tools',
			items: [
				{
					title: 'Stellarium',
					description: 'Free open-source planetarium software for simulating the night sky.',
					type: 'Software',
					url: 'https://stellarium.org',
					source: 'Stellarium Foundation'
				},
				{
					title: 'Astropy',
					description: 'Python library for astronomy data analysis and calculations.',
					type: 'GitHub',
					url: 'https://github.com/astropy/astropy',
					source: 'Astropy Project'
				},
				{
					title: 'DS9',
					description: 'FITS image viewer for astronomical data visualization.',
					type: 'Software',
					url: 'https://sites.google.com/cfa.harvard.edu/saoimageds9',
					source: 'SAO'
				}
			]
		},
		{
			category: 'Datasets & Catalogs',
			items: [
				{
					title: 'NASA Exoplanet Archive',
					description: 'Comprehensive database of confirmed exoplanets and candidate signals.',
					type: 'Database',
					url: 'https://exoplanetarchive.ipac.caltech.edu',
					source: 'NASA'
				},
				{
					title: 'SDSS Sky Server',
					description: 'Access to Sloan Digital Sky Survey imaging and spectroscopic data.',
					type: 'Database',
					url: 'https://skyserver.sdss.org',
					source: 'SDSS'
				}
			]
		},
		{
			category: 'Club Resources',
			items: [
				{
					title: 'Event Planning Template',
					description: 'Template for organizing astronomy outreach events and star parties.',
					type: 'Template',
					url: '#',
					source: 'ISAAC Core'
				},
				{
					title: 'Social Media Kit',
					description: 'Graphics and templates for promoting your club activities.',
					type: 'Design',
					url: '#',
					source: 'ISAAC Graphics Team'
				}
			]
		}
	];

	const typeIcons: Record<string, string> = {
		PDF: 'M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z M14 2v6h6 M16 13H8 M16 17H8 M10 9H8',
		Video:
			'M23 7l-7 5 7 5V7z M14 5H6a2 2 0 0 0-2 2v10a2 2 0 0 0 2 2h8a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2z',
		Software:
			'M21 12a9 9 0 0 1-9 9m9-9a9 9 0 0 0-9-9m9 9H3m9 9a9 9 0 0 1-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 0 1 9-9',
		GitHub:
			'M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22',
		Database:
			'M12 2C6.48 2 2 4.02 2 6.5v11C2 19.98 6.48 22 12 22s10-2.02 10-4.5v-11C22 4.02 17.52 2 12 2z M2 6.5C2 8.98 6.48 11 12 11s10-2.02 10-4.5 M2 12c0 2.48 4.48 4.5 10 4.5s10-2.02 10-4.5',
		Template:
			'M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z M14 2v6h6 M8 13h8 M8 17h8 M8 9h2',
		Design:
			'M12 19l7-7 3 3-7 7-3-3z M18 13l-1.5-7.5L2 2l3.5 14.5L13 18l5-5z M2 2l7.586 7.586 M11 11a2 2 0 1 1-4 0 2 2 0 0 1 4 0z'
	};

	let searchQuery = $state('');
	let selectedCategory = $state('All');

	const categories = ['All', ...resources.map((r) => r.category)];

	const filteredResources = $derived(
		resources
			.map((category) => ({
				...category,
				items: category.items.filter(
					(item) =>
						(selectedCategory === 'All' || category.category === selectedCategory) &&
						(searchQuery === '' ||
							item.title.toLowerCase().includes(searchQuery.toLowerCase()) ||
							item.description.toLowerCase().includes(searchQuery.toLowerCase()))
				)
			}))
			.filter((category) => category.items.length > 0)
	);
</script>

<svelte:head>
	<title>Resources - ISAAC</title>
	<meta
		name="description"
		content="Access educational materials, open-source tools, datasets, and guides shared by ISAAC member clubs."
	/>
</svelte:head>

<!-- Hero -->
<section class="cosmic-bg relative py-16">
	<div class="relative mx-auto max-w-6xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="mb-4 font-heading text-4xl font-bold sm:text-5xl">
			<span class="gradient-text">Resources</span> Library
		</h1>
		<p class="mx-auto max-w-2xl text-text-secondary">
			A centralised repository of educational tools, datasets, and technical guides contributed by
			our member clubs.
		</p>
	</div>
</section>

<!-- Search & Filter -->
<section class="border-b border-white/10 py-8">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="flex flex-col items-center gap-4 sm:flex-row">
			<!-- Search -->
			<div class="relative w-full flex-1">
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="absolute top-1/2 left-4 h-5 w-5 -translate-y-1/2 text-text-muted"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				>
					<circle cx="11" cy="11" r="8" />
					<line x1="21" x2="16.65" y1="21" y2="16.65" />
				</svg>
				<input
					type="text"
					bind:value={searchQuery}
					placeholder="Search resources..."
					class="w-full rounded-xl border border-white/10 bg-white/5 py-3 pr-4 pl-12 text-text-primary placeholder-text-muted transition-colors focus:border-primary focus:outline-none"
				/>
			</div>

			<!-- Category Filter -->
			<div class="flex flex-wrap items-center justify-center gap-2">
				{#each categories as category}
					<button
						onclick={() => (selectedCategory = category)}
						class="cursor-pointer rounded-full px-4 py-2 text-sm font-medium transition-all
                   {selectedCategory === category
							? 'bg-primary text-white'
							: 'bg-white/5 text-text-secondary hover:bg-white/10 hover:text-text-primary'}"
					>
						{category}
					</button>
				{/each}
			</div>
		</div>
	</div>
</section>

<!-- Resources Grid -->
<section class="section">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		{#if filteredResources.length > 0}
			<div class="space-y-12">
				{#each filteredResources as category}
					<div>
						<h2
							class="mb-6 flex items-center gap-3 font-heading text-xl font-semibold text-text-primary"
						>
							<span class="flex h-8 w-8 items-center justify-center rounded-lg bg-primary/10">
								<svg
									xmlns="http://www.w3.org/2000/svg"
									class="h-4 w-4 text-primary"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
								>
									<path
										d="M4 20h16a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.93a2 2 0 0 1-1.66-.9l-.82-1.2A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13c0 1.1.9 2 2 2Z"
									/>
								</svg>
							</span>
							{category.category}
						</h2>

						<div class="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
							{#each category.items as item}
								<a
									href={item.url}
									target="_blank"
									rel="noopener noreferrer"
									class="glass-card group cursor-pointer rounded-xl p-5"
								>
									<div class="flex items-start gap-4">
										<div
											class="flex h-10 w-10 flex-shrink-0 items-center justify-center rounded-lg bg-primary/10"
										>
											<svg
												xmlns="http://www.w3.org/2000/svg"
												class="h-5 w-5 text-primary"
												viewBox="0 0 24 24"
												fill="none"
												stroke="currentColor"
												stroke-width="2"
												stroke-linecap="round"
												stroke-linejoin="round"
											>
												<path d={typeIcons[item.type] || typeIcons['PDF']} />
											</svg>
										</div>
										<div class="min-w-0 flex-1">
											<div class="mb-1 flex items-center gap-2">
												<h3
													class="truncate font-heading font-semibold text-text-primary transition-colors group-hover:text-primary"
												>
													{item.title}
												</h3>
												<span
													class="flex-shrink-0 rounded-full bg-primary/10 px-2 py-0.5 text-xs font-medium text-primary"
												>
													{item.type}
												</span>
											</div>
											<p class="mb-2 line-clamp-2 text-sm text-text-secondary">
												{item.description}
											</p>
											<p class="text-xs text-text-muted">Source: {item.source}</p>
										</div>
									</div>
								</a>
							{/each}
						</div>
					</div>
				{/each}
			</div>
		{:else}
			<div class="py-16 text-center">
				<p class="text-text-secondary">No resources found matching your search.</p>
			</div>
		{/if}
	</div>
</section>

<!-- Contribute CTA -->
<section class="section">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<div class="glass-card rounded-3xl p-8 text-center">
			<h2 class="mb-4 font-heading text-2xl font-bold text-text-primary">Want to Contribute?</h2>
			<p class="mx-auto mb-6 max-w-xl text-text-secondary">
				If your club has educational materials, tools, or resources that could benefit the ISAAC
				community, we'd love to include them in our library.
			</p>
			<a href="mailto:isaac.astro@example.com" class="btn-primary">
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="h-4 w-4"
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
				Contact Us
			</a>
		</div>
	</div>
</section>
