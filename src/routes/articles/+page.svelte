<script lang="ts">
	// Sample articles data
	const articles = [
		{
			id: 1,
			title: 'The Search for Exoplanets: Methods and Discoveries',
			excerpt:
				'Explore the various techniques astronomers use to detect planets orbiting distant stars and the remarkable discoveries made so far.',
			author: 'Astronomy Club, IISER Pune',
			date: '2025-12-15',
			category: 'Popular Science',
			readTime: '8 min',
			image: 'https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=800&h=500&fit=crop',
			featured: true
		},
		{
			id: 2,
			title: 'Understanding Black Holes: From Theory to Observation',
			excerpt:
				'A journey through the physics of black holes and the groundbreaking observations that have confirmed their existence.',
			author: 'Space Science Club, IIT Delhi',
			date: '2025-12-01',
			category: 'Popular Science',
			readTime: '10 min',
			image: 'https://images.unsplash.com/photo-1507400492013-162706c8c05e?w=800&h=500&fit=crop',
			featured: false
		},
		{
			id: 3,
			title: "Building Your First Telescope: A Beginner's Guide",
			excerpt:
				'Step-by-step instructions for constructing a simple yet effective telescope using affordable materials.',
			author: 'ISAAC Web Team',
			date: '2025-11-20',
			category: 'General',
			readTime: '12 min',
			image: 'https://images.unsplash.com/photo-1465101162946-4377e57745c3?w=800&h=500&fit=crop',
			featured: false
		},
		{
			id: 4,
			title: 'The James Webb Space Telescope: A New Era in Astronomy',
			excerpt:
				'How JWST is revolutionizing our understanding of the universe with unprecedented infrared observations.',
			author: 'Astronomy Society, BITS Pilani',
			date: '2025-11-10',
			category: 'Popular Science',
			readTime: '7 min',
			image: 'https://images.unsplash.com/photo-1444703686981-a3abbc4d4fe3?w=800&h=500&fit=crop',
			featured: false
		},
		{
			id: 5,
			title: 'How to Organize a Star Party: Tips from Experienced Clubs',
			excerpt:
				'Practical advice on planning and executing a successful star party for your college or community.',
			author: 'ISAAC Core Team',
			date: '2025-10-28',
			category: 'General',
			readTime: '6 min',
			image: 'https://images.unsplash.com/photo-1419242902214-272b3f66ee7a?w=800&h=500&fit=crop',
			featured: false
		},
		{
			id: 6,
			title: 'Dark Matter: The Invisible Majority of the Universe',
			excerpt:
				'An exploration of the evidence for dark matter and the ongoing quest to understand its nature.',
			author: 'Physics Club, IISc Bangalore',
			date: '2025-10-15',
			category: 'Popular Science',
			readTime: '9 min',
			image: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=800&h=500&fit=crop',
			featured: false
		}
	];

	let selectedCategory = $state('All');
	const categories = ['All', 'Popular Science', 'General'];

	const filteredArticles = $derived(
		selectedCategory === 'All' ? articles : articles.filter((a) => a.category === selectedCategory)
	);

	const featuredArticle = articles.find((a) => a.featured);
	const regularArticles = $derived(filteredArticles.filter((a) => !a.featured));

	function formatDate(dateStr: string) {
		return new Date(dateStr).toLocaleDateString('en-IN', {
			day: 'numeric',
			month: 'short',
			year: 'numeric'
		});
	}
</script>

<svelte:head>
	<title>Articles - ISAAC</title>
	<meta
		name="description"
		content="Read popular science articles, guides, and stories from ISAAC member clubs."
	/>
</svelte:head>

<!-- Hero -->
<section class="cosmic-bg relative py-16">
	<div class="relative mx-auto max-w-6xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="mb-4 font-heading text-4xl font-bold sm:text-5xl">
			<span class="gradient-text">Articles</span> & Stories
		</h1>
		<p class="mx-auto max-w-2xl text-text-secondary">
			Popular science articles and guides written by passionate students from our member clubs.
		</p>
	</div>
</section>

<!-- Category Filter -->
<section class="border-b border-white/10 py-8">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="flex items-center justify-center gap-2">
			{#each categories as category}
				<button
					onclick={() => (selectedCategory = category)}
					class="cursor-pointer rounded-full px-6 py-2 text-sm font-medium transition-all
               {selectedCategory === category
						? 'bg-primary text-white'
						: 'bg-white/5 text-text-secondary hover:bg-white/10 hover:text-text-primary'}"
				>
					{category}
				</button>
			{/each}
		</div>
	</div>
</section>

<!-- Featured Article -->
{#if featuredArticle && selectedCategory === 'All'}
	<section class="section pb-8">
		<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
			<a
				href="/articles/{featuredArticle.id}"
				class="glass-card group block cursor-pointer overflow-hidden rounded-2xl"
			>
				<div class="grid gap-0 md:grid-cols-2">
					<div class="relative aspect-[16/10] md:aspect-auto">
						<img
							src={featuredArticle.image}
							alt={featuredArticle.title}
							class="absolute inset-0 h-full w-full object-cover transition-transform duration-700 group-hover:scale-105"
						/>
						<span
							class="absolute top-4 left-4 rounded-full bg-star-gold px-3 py-1 text-xs font-semibold text-cosmic-bg"
						>
							Featured
						</span>
					</div>
					<div class="flex flex-col justify-center p-8">
						<span class="mb-2 text-sm font-medium text-primary">{featuredArticle.category}</span>
						<h2
							class="mb-4 font-heading text-2xl font-bold text-text-primary transition-colors group-hover:text-primary lg:text-3xl"
						>
							{featuredArticle.title}
						</h2>
						<p class="mb-6 text-text-secondary">{featuredArticle.excerpt}</p>
						<div class="flex items-center gap-4 text-sm text-text-muted">
							<span>{featuredArticle.author}</span>
							<span>•</span>
							<span>{formatDate(featuredArticle.date)}</span>
							<span>•</span>
							<span>{featuredArticle.readTime} read</span>
						</div>
					</div>
				</div>
			</a>
		</div>
	</section>
{/if}

<!-- Articles Grid -->
<section class="section pt-8">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
			{#each regularArticles as article}
				<a
					href="/articles/{article.id}"
					class="glass-card group cursor-pointer overflow-hidden rounded-2xl"
				>
					<div class="relative aspect-[16/10]">
						<img
							src={article.image}
							alt={article.title}
							class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
						/>
						<div class="absolute inset-0 bg-gradient-to-t from-cosmic-bg/80 to-transparent"></div>
						<span
							class="absolute bottom-4 left-4 rounded-full bg-white/10 px-2 py-1 text-xs font-medium text-text-primary backdrop-blur-sm"
						>
							{article.category}
						</span>
					</div>
					<div class="p-6">
						<h3
							class="mb-2 line-clamp-2 font-heading font-semibold text-text-primary transition-colors group-hover:text-primary"
						>
							{article.title}
						</h3>
						<p class="mb-4 line-clamp-2 text-sm text-text-secondary">{article.excerpt}</p>
						<div class="flex items-center justify-between text-xs text-text-muted">
							<span>{formatDate(article.date)}</span>
							<span>{article.readTime} read</span>
						</div>
					</div>
				</a>
			{/each}
		</div>

		{#if regularArticles.length === 0}
			<div class="py-16 text-center">
				<p class="text-text-secondary">No articles found in this category.</p>
			</div>
		{/if}
	</div>
</section>

<!-- Write for Us CTA -->
<section class="section">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<div class="glass-card rounded-3xl p-8 text-center">
			<h2 class="mb-4 font-heading text-2xl font-bold text-text-primary">
				Want to Write for ISAAC?
			</h2>
			<p class="mx-auto mb-6 max-w-xl text-text-secondary">
				We welcome articles from students across all ISAAC member clubs. Share your knowledge,
				research, or experiences with the community.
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
					<path d="M17 3a2.85 2.85 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z" />
					<path d="m15 5 4 4" />
				</svg>
				Submit an Article
			</a>
		</div>
	</div>
</section>
