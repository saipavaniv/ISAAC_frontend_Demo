<script lang="ts">
	import TeamMember from '$lib/components/TeamMember.svelte';
	import Timeline from '$lib/components/Timeline.svelte';

	// Representatives
	const representatives = [
		{ name: 'Arjun Sharma', role: 'Coordinator', photoUrl: '', email: 'arjun@isaac.org' },
		{ name: 'Priya Menon', role: 'Co-Coordinator', photoUrl: '', email: 'priya@isaac.org' },
		{ name: 'Rahul Gupta', role: 'Secretary', photoUrl: '', email: 'rahul@isaac.org' },
		{ name: 'Sneha Patel', role: 'Treasurer', photoUrl: '', email: 'sneha@isaac.org' }
	];

	// Teams
	const teams = [
		{
			name: 'Web Development Team',
			members: [
				{ name: 'Vikram Rao', role: 'Lead Developer', photoUrl: '' },
				{ name: 'Ananya Singh', role: 'Frontend Developer', photoUrl: '' },
				{ name: 'Karthik Iyer', role: 'Backend Developer', photoUrl: '' }
			]
		},
		{
			name: 'Graphics & Design Team',
			members: [
				{ name: 'Meera Nair', role: 'Lead Designer', photoUrl: '' },
				{ name: 'Aditya Verma', role: 'Graphic Designer', photoUrl: '' },
				{ name: 'Divya Krishnan', role: 'UI/UX Designer', photoUrl: '' }
			]
		},
		{
			name: 'Content Writing Team',
			members: [
				{ name: 'Rohan Das', role: 'Lead Writer', photoUrl: '' },
				{ name: 'Kavitha Reddy', role: 'Science Writer', photoUrl: '' },
				{ name: 'Nikhil Joshi', role: 'Editor', photoUrl: '' }
			]
		}
	];

	// Timeline events
	const timelineEvents = [
		{
			date: 'October 2024',
			title: 'The Beginning',
			description:
				'Initial discussions between astronomy club representatives from various institutions about creating a unified platform.',
			icon: 'meeting'
		},
		{
			date: 'November 2024',
			title: 'Naming ISAAC',
			description:
				'After multiple brainstorming sessions, the name "Indian Synergy of Astronomy and Astrophysics Clubs" was chosen.',
			icon: 'name'
		},
		{
			date: 'November 2024',
			title: 'Logo Design',
			description:
				'The iconic ISAAC logo was designed, symbolizing the unity of astronomy clubs across India.',
			icon: 'logo'
		},
		{
			date: 'December 2024',
			title: 'Core Committee Formation',
			description:
				'Formation of the core committee with representatives from founding institutions.',
			icon: 'committee'
		},
		{
			date: 'December 2025',
			title: 'Official Inauguration',
			description:
				'ISAAC was officially launched with participation from 15+ astronomy clubs across India.',
			icon: 'event'
		},
		{
			date: 'January 2026',
			title: 'Website Launch',
			description:
				'The official ISAAC website goes live, serving as the central hub for all member clubs.',
			icon: 'star'
		}
	];

	const contactEmail = 'isaac.astro@example.com'; // Replace with actual email
</script>

<svelte:head>
	<title>About Us - ISAAC</title>
	<meta
		name="description"
		content="Learn about ISAAC, our mission, the people behind the initiative, and our journey so far."
	/>
</svelte:head>

<!-- Hero -->
<section class="cosmic-bg relative py-16">
	<div class="relative mx-auto max-w-6xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="mb-4 font-heading text-4xl font-bold sm:text-5xl">
			About <span class="gradient-text">ISAAC</span>
		</h1>
		<p class="mx-auto max-w-2xl text-text-secondary">
			Learn about our mission, meet the people behind the initiative, and discover our journey of
			uniting astronomy enthusiasts across India.
		</p>
	</div>
</section>

<!-- Philosophy Section -->
<section class="section border-b border-white/10">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<div class="glass-card rounded-3xl p-8 sm:p-12">
			<h2 class="mb-6 text-center font-heading text-2xl font-bold text-text-primary">
				Our Philosophy
			</h2>
			<div class="space-y-4 text-center text-text-secondary">
				<p class="text-lg">
					<span class="gradient-text font-semibold">ISAAC</span> — the Indian Synergy of Astronomy and
					Astrophysics Clubs — is a pan-India initiative aimed at sharing knowledge, fostering collaboration,
					and making astronomy education more accessible across India.
				</p>
				<p>
					Together, we hope to build a vibrant network of passionate individuals and institutions
					driving curiosity and discovery. Every work is <span class="font-medium text-star-gold"
						>voluntary</span
					>, driven by our shared love for the cosmos.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- Representatives Section -->
<section class="section">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<h2 class="section-title">
				ISAAC <span class="gradient-text">Representatives</span>
			</h2>
			<p class="section-subtitle">
				The coordinators who guide ISAAC's initiatives and represent the community.
			</p>
		</div>

		<div class="mx-auto grid max-w-4xl grid-cols-2 gap-8 md:grid-cols-4">
			{#each representatives as rep}
				<TeamMember name={rep.name} role={rep.role} photoUrl={rep.photoUrl} email={rep.email} />
			{/each}
		</div>
	</div>
</section>

<!-- Teams Section -->
<section class="section cosmic-bg">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<h2 class="section-title">
				Our <span class="gradient-text">Teams</span>
			</h2>
			<p class="section-subtitle">Meet the talented volunteers who make ISAAC possible.</p>
		</div>

		<div class="space-y-12">
			{#each teams as team}
				<div>
					<h3 class="mb-8 text-center font-heading text-lg font-semibold text-text-primary">
						{team.name}
					</h3>
					<div class="mx-auto grid max-w-3xl grid-cols-2 gap-8 md:grid-cols-3">
						{#each team.members as member}
							<TeamMember name={member.name} role={member.role} photoUrl={member.photoUrl} />
						{/each}
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Timeline Section -->
<section class="section">
	<div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<h2 class="section-title">
				Our <span class="gradient-text">Journey</span>
			</h2>
			<p class="section-subtitle">Key milestones in the formation and growth of ISAAC.</p>
		</div>

		<Timeline events={timelineEvents} />
	</div>
</section>

<!-- Contact Section -->
<section class="section">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<div class="glass-card rounded-3xl p-8 text-center sm:p-12">
			<h2 class="mb-4 font-heading text-2xl font-bold text-text-primary">Get in Touch</h2>
			<p class="mx-auto mb-8 max-w-xl text-text-secondary">
				Have questions, suggestions, or want to collaborate? We'd love to hear from you!
			</p>
			<a href="mailto:{contactEmail}" class="btn-primary px-8 py-3 text-lg">
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="h-5 w-5"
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
	</div>
</section>
