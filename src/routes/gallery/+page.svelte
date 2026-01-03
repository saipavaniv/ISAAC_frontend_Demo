<script lang="ts">
	// Sample gallery data - organized by year
	const galleryData = [
		{
			year: '2025',
			events: [
				{
					title: 'ISAAC Inauguration Ceremony',
					date: 'December 2025',
					images: [
						{
							url: 'https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=600&h=400&fit=crop',
							alt: 'Inauguration ceremony'
						},
						{
							url: 'https://images.unsplash.com/photo-1516339901601-2e1b62dc0c45?w=600&h=400&fit=crop',
							alt: 'Panel discussion'
						},
						{
							url: 'https://images.unsplash.com/photo-1444703686981-a3abbc4d4fe3?w=600&h=400&fit=crop',
							alt: 'Night sky observation'
						}
					]
				},
				{
					title: 'First Inter-College Star Party',
					date: 'November 2025',
					images: [
						{
							url: 'https://images.unsplash.com/photo-1419242902214-272b3f66ee7a?w=600&h=400&fit=crop',
							alt: 'Star party setup'
						},
						{
							url: 'https://images.unsplash.com/photo-1507400492013-162706c8c05e?w=600&h=400&fit=crop',
							alt: 'Telescope observation'
						}
					]
				}
			]
		},
		{
			year: '2024',
			events: [
				{
					title: 'Foundation Meeting',
					date: 'October 2024',
					images: [
						{
							url: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=600&h=400&fit=crop',
							alt: 'Foundation meeting'
						},
						{
							url: 'https://images.unsplash.com/photo-1506318137071-a8e063b4bec0?w=600&h=400&fit=crop',
							alt: 'Team planning'
						}
					]
				}
			]
		}
	];

	let selectedYear = $state('2025');
	let lightboxImage = $state<{ url: string; alt: string } | null>(null);

	const years = galleryData.map((g) => g.year);
	const currentYearData = $derived(galleryData.find((g) => g.year === selectedYear));

	function openLightbox(image: { url: string; alt: string }) {
		lightboxImage = image;
	}

	function closeLightbox() {
		lightboxImage = null;
	}
</script>

<svelte:head>
	<title>Gallery - ISAAC</title>
	<meta
		name="description"
		content="Explore photos from ISAAC events, star parties, and astronomy activities across India."
	/>
</svelte:head>

<!-- Hero -->
<section class="cosmic-bg relative py-16">
	<div class="relative mx-auto max-w-6xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="mb-4 font-heading text-4xl font-bold sm:text-5xl">
			Event <span class="gradient-text">Gallery</span>
		</h1>
		<p class="mx-auto max-w-2xl text-text-secondary">
			Capturing moments of cosmic wonder and collaboration from across our network of astronomy
			clubs.
		</p>
	</div>
</section>

<!-- Year Tabs -->
<section class="border-b border-white/10 py-8">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="flex flex-wrap items-center justify-center gap-2">
			{#each years as year}
				<button
					onclick={() => (selectedYear = year)}
					class="cursor-pointer rounded-full px-6 py-2 text-sm font-medium transition-all
               {selectedYear === year
						? 'bg-primary text-white'
						: 'bg-white/5 text-text-secondary hover:bg-white/10 hover:text-text-primary'}"
				>
					{year}
				</button>
			{/each}
		</div>
	</div>
</section>

<!-- Gallery Grid -->
<section class="section">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		{#if currentYearData}
			<div class="space-y-12">
				{#each currentYearData.events as event}
					<div>
						<div class="mb-6 flex items-center gap-4">
							<div
								class="h-px flex-1 bg-gradient-to-r from-transparent via-white/20 to-transparent"
							></div>
							<div class="text-center">
								<h2 class="font-heading font-semibold text-text-primary">{event.title}</h2>
								<p class="text-sm text-text-muted">{event.date}</p>
							</div>
							<div
								class="h-px flex-1 bg-gradient-to-r from-transparent via-white/20 to-transparent"
							></div>
						</div>

						<div class="grid grid-cols-2 gap-4 md:grid-cols-3 lg:grid-cols-4">
							{#each event.images as image}
								<button
									onclick={() => openLightbox(image)}
									class="group glass-card relative aspect-[4/3] cursor-pointer overflow-hidden rounded-xl"
								>
									<img
										src={image.url}
										alt={image.alt}
										class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
									/>
									<div
										class="absolute inset-0 flex items-end bg-gradient-to-t from-cosmic-bg/80 via-transparent to-transparent p-4 opacity-0 transition-opacity group-hover:opacity-100"
									>
										<span class="text-sm font-medium text-text-primary">{image.alt}</span>
									</div>
								</button>
							{/each}
						</div>
					</div>
				{/each}
			</div>
		{/if}
	</div>
</section>

<!-- Lightbox Modal -->
{#if lightboxImage}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		class="fixed inset-0 z-50 flex items-center justify-center bg-cosmic-bg/95 p-4 backdrop-blur-xl"
		onclick={closeLightbox}
	>
		<button
			onclick={closeLightbox}
			class="absolute top-6 right-6 cursor-pointer rounded-full bg-white/10 p-2 text-text-primary transition-colors hover:bg-white/20"
			aria-label="Close lightbox"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-6 w-6"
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
		<img
			src={lightboxImage.url.replace('w=600&h=400', 'w=1200&h=800')}
			alt={lightboxImage.alt}
			class="max-h-[85vh] max-w-full rounded-2xl shadow-2xl"
		/>
	</div>
{/if}
