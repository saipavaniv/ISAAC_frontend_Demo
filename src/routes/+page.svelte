<script lang="ts">
	import HeroBackground from '$lib/components/HeroBackground.svelte';
	import EventCard from '$lib/components/EventCard.svelte';

	const joinFormUrl = 'https://forms.google.com'; // Replace with actual form URL

	// Sample upcoming events data
	const upcomingEvents = [
		{
			date: '2026-01-15',
			title: 'Introduction to Radio Astronomy',
			description: 'A collaborative webinar featuring experts from TIFR and NCRA discussing the fundamentals of radio astronomy.',
			location: 'Online',
			registrationLink: 'https://forms.google.com'
		},
		{
			date: '2026-01-28',
			title: 'Astrophotography Workshop',
			description: 'Learn the basics of astrophotography from experienced members across ISAAC clubs.',
			location: 'Hybrid',
			registrationLink: 'https://forms.google.com'
		},
		{
			date: '2026-02-14',
			title: 'Inter-College Star Party',
			description: 'Join astronomy clubs from across India for a night of stargazing and networking.',
			location: 'Multiple Locations',
			registrationLink: 'https://forms.google.com'
		}
	];

	// Stats
	const stats = [
		{ number: '25+', label: 'Member Clubs' },
		{ number: '15+', label: 'States' },
		{ number: '10K+', label: 'Students Reached' },
		{ number: '50+', label: 'Events Organized' }
	];

	// Mission & Vision points
	const objectives = [
		{
			title: 'Knowledge Exchange',
			description: 'Facilitate regular interaction and sharing of ideas, research, and learning materials among member clubs.',
			icon: 'M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253'
		},
		{
			title: 'Resource Sharing',
			description: 'Create a centralised repository of educational tools, datasets, and technical guides accessible to all.',
			icon: 'M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10'
		},
		{
			title: 'Collaborative Projects',
			description: 'Encourage inter-club projects and competitions to promote teamwork and hands-on experience.',
			icon: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z'
		},
		{
			title: 'Outreach & Awareness',
			description: 'Conduct public outreach, webinars, and campaigns to spread awareness about astronomy and space technology.',
			icon: 'M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z'
		}
	];
</script>

<svelte:head>
	<title>ISAAC - Indian Synergy of Astronomy and Astrophysics Clubs</title>
</svelte:head>

<!-- Hero Section -->
<section class="relative min-h-[90vh] flex items-center justify-center overflow-hidden">
	<HeroBackground />

	<div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<!-- Logo Animation -->
		<div class="mb-8 animate-fade-in" style="animation-delay: 0.2s; opacity: 0;">
			<div
				class="inline-flex items-center justify-center w-28 h-28 rounded-3xl bg-gradient-to-br from-primary to-cosmic-purple shadow-xl animate-pulse-glow"
			>
				<span class="text-5xl font-bold font-heading text-white">I</span>
			</div>
		</div>

		<!-- Main Heading -->
		<h1
			class="text-4xl sm:text-5xl lg:text-6xl font-heading font-bold mb-4 animate-fade-in-up"
			style="animation-delay: 0.4s; opacity: 0;"
		>
			<span class="gradient-text">Indian Synergy of Astronomy</span>
			<br />
			<span class="text-text-primary">and Astrophysics Clubs</span>
		</h1>

		<!-- Tagline -->
		<p
			class="text-lg sm:text-xl text-text-secondary max-w-2xl mx-auto mb-8 animate-fade-in-up"
			style="animation-delay: 0.6s; opacity: 0;"
		>
			A pan-India initiative connecting student astronomy clubs, sharing knowledge, and making
			astronomy education more accessible across India.
		</p>

		<!-- CTA Buttons -->
		<div
			class="flex flex-col sm:flex-row items-center justify-center gap-4 animate-fade-in-up"
			style="animation-delay: 0.8s; opacity: 0;"
		>
			<a href={joinFormUrl} target="_blank" rel="noopener noreferrer" class="btn-primary text-lg px-8 py-3">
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
				Join ISAAC
			</a>
			<a href="/about" class="btn-secondary text-lg px-8 py-3">
				Learn More
			</a>
		</div>

		<!-- Scroll Indicator -->
		<div
			class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-fade-in"
			style="animation-delay: 1.2s; opacity: 0;"
		>
			<div class="flex flex-col items-center text-text-muted">
				<span class="text-xs mb-2">Scroll to explore</span>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="w-5 h-5"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					style="animation: scroll-down 2s ease-in-out infinite"
				>
					<path d="M12 5v14" />
					<path d="m19 12-7 7-7-7" />
				</svg>
			</div>
		</div>
	</div>
</section>

<!-- Stats Section -->
<section class="relative py-16 border-y border-white/5">
	<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
			{#each stats as stat}
				<div class="text-center">
					<div class="text-4xl lg:text-5xl font-bold font-heading gradient-text mb-2">
						{stat.number}
					</div>
					<div class="text-text-secondary text-sm">{stat.label}</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Mission & Vision Section -->
<section class="section cosmic-bg">
	<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-12">
			<h2 class="section-title">
				Our <span class="gradient-text">Mission</span>
			</h2>
			<p class="section-subtitle">
				Together, we hope to build a vibrant network of passionate individuals and institutions
				driving curiosity and discovery.
			</p>
		</div>

		<div class="grid md:grid-cols-2 gap-6">
			{#each objectives as objective}
				<div class="glass-card rounded-2xl p-6 cursor-pointer">
					<div class="flex items-start gap-4">
						<div
							class="flex-shrink-0 w-12 h-12 rounded-xl bg-primary/10 flex items-center justify-center"
						>
							<svg
								xmlns="http://www.w3.org/2000/svg"
								class="w-6 h-6 text-primary"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="1.5"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d={objective.icon} />
							</svg>
						</div>
						<div>
							<h3 class="font-heading font-semibold text-text-primary mb-2">{objective.title}</h3>
							<p class="text-text-secondary text-sm">{objective.description}</p>
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Upcoming Events Section -->
<section class="section">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-12">
			<h2 class="section-title">
				Upcoming <span class="gradient-text">Events</span>
			</h2>
			<p class="section-subtitle">
				Join us at our next events - from webinars to star parties, there's something for every
				astronomy enthusiast.
			</p>
		</div>

		<div class="space-y-4">
			{#each upcomingEvents as event}
				<EventCard
					date={event.date}
					title={event.title}
					description={event.description}
					location={event.location}
					registrationLink={event.registrationLink}
				/>
			{/each}
		</div>

		<div class="text-center mt-8">
			<a href="/gallery" class="btn-secondary">
				View All Events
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
					<line x1="5" x2="19" y1="12" y2="12" />
					<polyline points="12 5 19 12 12 19" />
				</svg>
			</a>
		</div>
	</div>
</section>

<!-- Join CTA Section -->
<section class="section">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="glass-card rounded-3xl p-8 sm:p-12 text-center relative overflow-hidden">
			<!-- Background glow -->
			<div
				class="absolute inset-0 bg-gradient-to-r from-primary/10 via-cosmic-purple/10 to-primary/10 pointer-events-none"
			></div>

			<div class="relative z-10">
				<h2 class="text-3xl sm:text-4xl font-heading font-bold text-text-primary mb-4">
					Ready to Join the <span class="gradient-text">Community</span>?
				</h2>
				<p class="text-text-secondary max-w-xl mx-auto mb-8">
					Whether you're a school student, undergraduate, or running your own astronomy club, we
					welcome you to be part of ISAAC. Every contribution is voluntary and every voice matters.
				</p>
				<a href={joinFormUrl} target="_blank" rel="noopener noreferrer" class="btn-primary text-lg px-8 py-3">
					Register Your Club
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
						<line x1="5" x2="19" y1="12" y2="12" />
						<polyline points="12 5 19 12 12 19" />
					</svg>
				</a>
			</div>
		</div>
	</div>
</section>
