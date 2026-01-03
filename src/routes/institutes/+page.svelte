<script lang="ts">
	import ClubCard from '$lib/components/ClubCard.svelte';

	// Sample clubs data
	const clubs = [
		{
			name: 'Astronomy Club',
			abbreviation: 'IISER Pune',
			logoUrl: '',
			websiteUrl: 'https://iiserpune.ac.in',
			email: 'astroclub@iiserpune.ac.in'
		},
		{
			name: "Space Technology Students' Society",
			abbreviation: 'IIT Bombay',
			logoUrl: '',
			websiteUrl: 'https://stss.iitb.ac.in',
			email: 'stss@iitb.ac.in'
		},
		{
			name: 'Astronomy Society',
			abbreviation: 'BITS Pilani',
			logoUrl: '',
			websiteUrl: 'https://bitspilani.ac.in',
			email: 'astrosoc@pilani.bits-pilani.ac.in'
		},
		{
			name: 'Stargazers Club',
			abbreviation: 'Delhi University',
			logoUrl: '',
			websiteUrl: 'https://du.ac.in',
			email: 'stargazers@du.ac.in'
		},
		{
			name: 'Space Exploration Society',
			abbreviation: 'IIT Madras',
			logoUrl: '',
			websiteUrl: 'https://iitm.ac.in',
			email: 'ses@iitm.ac.in'
		},
		{
			name: 'Astronomy Club',
			abbreviation: 'NIT Trichy',
			logoUrl: '',
			websiteUrl: 'https://nitt.edu',
			email: 'astroclub@nitt.edu'
		},
		{
			name: 'Physics and Astronomy Club',
			abbreviation: 'IISc Bangalore',
			logoUrl: '',
			websiteUrl: 'https://iisc.ac.in',
			email: 'pac@iisc.ac.in'
		},
		{
			name: 'Astronomy and Cosmology Club',
			abbreviation: 'IACS, Kolkata',
			logoUrl: '',
			websiteUrl: 'https://iacs.res.in',
			email: 'astro@iacs.res.in'
		},
		{
			name: 'Astronautical Society',
			abbreviation: 'IIT Kharagpur',
			logoUrl: '',
			websiteUrl: 'https://iitkgp.ac.in',
			email: 'astronsoc@kgp.ac.in'
		},
		{
			name: 'Team Antariksh',
			abbreviation: 'DTU, Delhi',
			logoUrl: '',
			websiteUrl: 'https://dtu.ac.in',
			email: 'antariksh@dtu.ac.in'
		},
		{
			name: 'Astronomy Club',
			abbreviation: 'IISER Mohali',
			logoUrl: '',
			websiteUrl: 'https://iisermohali.ac.in',
			email: 'astro@iisermohali.ac.in'
		},
		{
			name: 'Astrobiology Interest Group',
			abbreviation: 'IISER Kolkata',
			logoUrl: '',
			websiteUrl: 'https://iiserkol.ac.in',
			email: 'aig@iiserkol.ac.in'
		},
		{
			name: 'Space Science Club',
			abbreviation: 'IIT Delhi',
			logoUrl: '',
			websiteUrl: 'https://iitd.ac.in',
			email: 'spacesci@iitd.ac.in'
		},
		{
			name: 'Celestia Astronomy Club',
			abbreviation: 'VIT Vellore',
			logoUrl: '',
			websiteUrl: 'https://vit.ac.in',
			email: 'celestia@vit.ac.in'
		},
		{
			name: 'Astronomy Club',
			abbreviation: 'NIT Rourkela',
			logoUrl: '',
			websiteUrl: 'https://nitrkl.ac.in',
			email: 'astroclub@nitrkl.ac.in'
		},
		{
			name: 'Sky Watchers Club',
			abbreviation: 'IIST Trivandrum',
			logoUrl: '',
			websiteUrl: 'https://iist.ac.in',
			email: 'skywatchers@iist.ac.in'
		}
	];

	const joinFormUrl = 'https://forms.google.com'; // Replace with actual form URL
</script>

<svelte:head>
	<title>Participating Institutes - ISAAC</title>
	<meta
		name="description"
		content="Explore the student astronomy clubs from colleges and universities across India that are part of ISAAC."
	/>
</svelte:head>

<!-- Hero -->
<section class="cosmic-bg relative py-16">
	<div class="relative mx-auto max-w-6xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="mb-4 font-heading text-4xl font-bold sm:text-5xl">
			Participating <span class="gradient-text">Institutes</span>
		</h1>
		<p class="mx-auto max-w-2xl text-text-secondary">
			Meet the student astronomy clubs from colleges and universities across India that are part of
			the ISAAC network.
		</p>
	</div>
</section>

<!-- Stats -->
<section class="border-b border-white/10 py-12">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="grid grid-cols-3 gap-8 text-center">
			<div>
				<div class="gradient-text mb-1 font-heading text-3xl font-bold lg:text-4xl">
					{clubs.length}+
				</div>
				<div class="text-sm text-text-secondary">Member Clubs</div>
			</div>
			<div>
				<div class="gradient-text mb-1 font-heading text-3xl font-bold lg:text-4xl">15+</div>
				<div class="text-sm text-text-secondary">States Covered</div>
			</div>
			<div>
				<div class="gradient-text mb-1 font-heading text-3xl font-bold lg:text-4xl">Growing</div>
				<div class="text-sm text-text-secondary">Every Month</div>
			</div>
		</div>
	</div>
</section>

<!-- Clubs Grid -->
<section class="section">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="grid grid-cols-2 gap-4 md:grid-cols-3 lg:grid-cols-4 lg:gap-6">
			{#each clubs as club}
				<ClubCard
					name={club.name}
					abbreviation={club.abbreviation}
					logoUrl={club.logoUrl}
					websiteUrl={club.websiteUrl}
					email={club.email}
				/>
			{/each}
		</div>
	</div>
</section>

<!-- Join CTA -->
<section class="section">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<div class="glass-card relative overflow-hidden rounded-3xl p-8 text-center sm:p-12">
			<div
				class="pointer-events-none absolute inset-0 bg-gradient-to-r from-primary/10 via-cosmic-purple/10 to-primary/10"
			></div>

			<div class="relative z-10">
				<h2 class="mb-4 font-heading text-3xl font-bold text-text-primary">
					Is Your Club Not Listed?
				</h2>
				<p class="mx-auto mb-8 max-w-xl text-text-secondary">
					If your college has an astronomy or space technology club and you'd like to join the ISAAC
					network, register now and become part of our growing community.
				</p>
				<a
					href={joinFormUrl}
					target="_blank"
					rel="noopener noreferrer"
					class="btn-primary px-8 py-3 text-lg"
				>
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
						<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
						<circle cx="9" cy="7" r="4" />
						<line x1="19" x2="19" y1="8" y2="14" />
						<line x1="22" x2="16" y1="11" y2="11" />
					</svg>
					Register Your Club
				</a>
			</div>
		</div>
	</div>
</section>
