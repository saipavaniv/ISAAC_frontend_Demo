<script lang="ts">
	// Fields data with detailed content
	const fields = [
		{
			id: 'astrophysics',
			title: 'Astrophysics',
			icon: 'M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z',
			color: 'from-primary to-cosmic-purple',
			shortDesc: 'The physics of celestial objects and phenomena in the universe.',
			content: `Astrophysics is the branch of astronomy that employs the principles of physics and chemistry to understand the nature of celestial objects and phenomena. It seeks to answer fundamental questions about the universe.

**Key Areas of Study:**
- Stellar physics and evolution
- Galaxy formation and dynamics
- High-energy astrophysics
- Nuclear processes in stars
- Gravitational physics

**Career Paths:**
Research positions at observatories, space agencies (ISRO, NASA), academic institutions, and science communication.

**Getting Started:**
Strong foundations in physics and mathematics are essential. Look for undergraduate programs in Physics, explore summer research programs at IUCAA, NCRA, or ARIES.`,
			contributors: ['IISER Pune Astronomy Club', 'IIT Bombay Space Club']
		},
		{
			id: 'cosmology',
			title: 'Cosmology',
			icon: 'M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0z M3.6 9h16.8 M3.6 15h16.8',
			color: 'from-cosmic-purple to-secondary',
			shortDesc: 'The study of the origin, evolution, and fate of the universe.',
			content: `Cosmology is the scientific study of the large-scale properties of the universe as a whole. It endeavors to use the scientific method to understand the origin, evolution, and ultimate fate of the entire Universe.

**Key Areas of Study:**
- Big Bang theory and cosmic inflation
- Dark matter and dark energy
- Cosmic microwave background radiation
- Large-scale structure of the universe
- Multiverse theories

**Career Paths:**
Theoretical research at universities, data analysis for large surveys (like LSST), positions at research institutions worldwide.

**Getting Started:**
Focus on theoretical physics, general relativity, and statistical mechanics. Programs at TIFR, HRI, and CMI are excellent starting points.`,
			contributors: ['Physics Society, BITS Pilani', 'IISc Bangalore']
		},
		{
			id: 'planetary-science',
			title: 'Planetary Science',
			icon: 'M12 2v20 M12 2a10 10 0 0 1 10 10 M12 2a10 10 0 0 0-10 10 M2 12h20',
			color: 'from-star-gold to-orange-500',
			shortDesc: 'Exploring planets, moons, and other bodies in our solar system and beyond.',
			content: `Planetary science is the scientific study of planets, moons, and planetary systems, including their formation, evolution, and current state. It combines geology, atmospheric science, and astronomy.

**Key Areas of Study:**
- Planetary geology and geophysics
- Planetary atmospheres
- Exoplanet detection and characterization
- Astrobiology and habitability
- Space mission design

**Career Paths:**
Space agencies (ISRO, NASA, ESA), planetary missions, academic research, aerospace industry.

**Getting Started:**
Study geology, physics, or aerospace engineering. Follow ISRO's planetary missions and participate in student challenges. PRL, Ahmedabad has excellent research opportunities.`,
			contributors: ['Space Exploration Society, IIT Madras', 'Astronomy Club, NIT Trichy']
		},
		{
			id: 'observational',
			title: 'Observational Astronomy',
			icon: 'M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z M12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6z',
			color: 'from-primary to-blue-500',
			shortDesc: 'Techniques for observing and recording data from celestial objects.',
			content: `Observational astronomy focuses on recording data from observations of celestial objects using telescopes and other instruments. It is the practical application of astronomical techniques.

**Key Areas of Study:**
- Optical and radio astronomy
- Spectroscopy and photometry
- Telescope design and operation
- Data reduction and analysis
- Astrophotography

**Career Paths:**
Observatory technicians, research assistants, instrumentation engineers, science journalists.

**Getting Started:**
Join your local astronomy club, learn telescope operation, start with astrophotography. Many clubs organize regular observation sessions. ARIES, IIA, and IUCAA offer student programs.`,
			contributors: ['Stargazers Club, Delhi University', 'Astronomy Society, IISER Mohali']
		},
		{
			id: 'space-tech',
			title: 'Space Technology',
			icon: 'M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z M12 15l-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0 M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5',
			color: 'from-secondary to-pink-500',
			shortDesc: 'Engineering and technology for space exploration and satellite systems.',
			content: `Space technology encompasses the engineering disciplines involved in designing, building, and operating spacecraft, satellites, and related systems for space exploration.

**Key Areas of Study:**
- Rocket propulsion systems
- Satellite design and communication
- Space mission planning
- Orbital mechanics
- Life support systems

**Career Paths:**
ISRO, private space companies (Skyroot, Agnikul), aerospace industry, defense research, academic research.

**Getting Started:**
Pursue aerospace or mechanical engineering. Participate in student satellite projects, CanSat competitions, and ISRO's student programs. IITs, IISc, and IIST are excellent institutions.`,
			contributors: ['Astronautical Society, IIT Kharagpur', 'Team Antariksh, DTU']
		},
		{
			id: 'astrobiology',
			title: 'Astrobiology',
			icon: 'M20.24 12.24a6 6 0 0 0-8.49-8.49L5 10.5V19h8.5z M16 8L2 22 M17.5 15H9',
			color: 'from-green-500 to-teal-500',
			shortDesc: "The search for life beyond Earth and understanding life's origins.",
			content: `Astrobiology is an interdisciplinary scientific field concerned with the origins, early evolution, distribution, and future of life in the universe. It considers the question: are we alone?

**Key Areas of Study:**
- Origin of life on Earth
- Extremophiles and habitable environments
- Biosignatures and detection methods
- Mars and Europa exploration
- SETI and technosignatures

**Career Paths:**
Research at space agencies, universities, biotechnology, science policy, and science communication.

**Getting Started:**
Build a foundation in biology, chemistry, and planetary science. Look for interdisciplinary programs. IISER programs offer excellent exposure to this emerging field.`,
			contributors: ['Astrobiology Interest Group, IISER Kolkata', 'Life Sciences Club, NCBS']
		}
	];

	let expandedField = $state<string | null>(null);

	function toggleField(id: string) {
		expandedField = expandedField === id ? null : id;
	}
</script>

<svelte:head>
	<title>Explore Fields - ISAAC</title>
	<meta
		name="description"
		content="Explore various fields in astronomy, astrophysics, and space science with introductory guides from ISAAC students."
	/>
</svelte:head>

<!-- Hero -->
<section class="cosmic-bg relative py-16">
	<div class="relative mx-auto max-w-6xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="mb-4 font-heading text-4xl font-bold sm:text-5xl">
			<span class="gradient-text">Explore</span> the Cosmos
		</h1>
		<p class="mx-auto max-w-2xl text-text-secondary">
			Discover various fields in astronomy, astrophysics, and space science through introductory
			guides written by students from across our member clubs.
		</p>
	</div>
</section>

<!-- Fields Grid -->
<section class="section">
	<div class="mx-auto max-w-4xl space-y-4 px-4 sm:px-6 lg:px-8">
		{#each fields as field}
			<div class="glass-card overflow-hidden rounded-2xl">
				<button
					onclick={() => toggleField(field.id)}
					class="flex w-full cursor-pointer items-center gap-4 p-6 text-left transition-colors hover:bg-white/5"
				>
					<div
						class="h-14 w-14 flex-shrink-0 rounded-xl bg-gradient-to-br {field.color} flex items-center justify-center"
					>
						<svg
							xmlns="http://www.w3.org/2000/svg"
							class="h-7 w-7 text-white"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
						>
							<path d={field.icon} />
						</svg>
					</div>
					<div class="min-w-0 flex-1">
						<h2 class="font-heading text-lg font-semibold text-text-primary">
							{field.title}
						</h2>
						<p class="text-sm text-text-secondary">{field.shortDesc}</p>
					</div>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="h-5 w-5 text-text-muted transition-transform {expandedField === field.id
							? 'rotate-180'
							: ''}"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<polyline points="6 9 12 15 18 9" />
					</svg>
				</button>

				{#if expandedField === field.id}
					<div
						class="animate-fade-in border-t border-white/10 px-6 pt-4 pb-6"
						style="animation-duration: 0.3s;"
					>
						<div class="prose prose-invert max-w-none">
							{#each field.content.split('\n\n') as paragraph}
								{#if paragraph.startsWith('**')}
									<h3 class="mt-4 mb-2 font-heading text-base font-semibold text-primary">
										{paragraph.replace(/\*\*/g, '').replace(':', '')}
									</h3>
								{:else if paragraph.startsWith('- ')}
									<ul class="ml-2 list-inside list-disc space-y-1 text-sm text-text-secondary">
										{#each paragraph.split('\n') as item}
											<li>{item.replace('- ', '')}</li>
										{/each}
									</ul>
								{:else}
									<p class="text-sm leading-relaxed text-text-secondary">{paragraph}</p>
								{/if}
							{/each}
						</div>

						<div class="mt-6 flex items-center justify-between border-t border-white/10 pt-4">
							<div class="text-xs text-text-muted">
								<span>Contributors: </span>
								{#each field.contributors as contributor, i}
									<span class="text-text-secondary"
										>{contributor}{i < field.contributors.length - 1 ? ', ' : ''}</span
									>
								{/each}
							</div>
						</div>
					</div>
				{/if}
			</div>
		{/each}
	</div>
</section>

<!-- Contribute CTA -->
<section class="section">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<div class="glass-card rounded-3xl p-8 text-center">
			<h2 class="mb-4 font-heading text-2xl font-bold text-text-primary">Share Your Expertise</h2>
			<p class="mx-auto mb-6 max-w-xl text-text-secondary">
				Are you knowledgeable in a field not covered here? Help us expand this resource by
				contributing an introductory guide.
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
					<line x1="12" x2="12" y1="5" y2="19" />
					<line x1="5" x2="19" y1="12" y2="12" />
				</svg>
				Contribute a Field Guide
			</a>
		</div>
	</div>
</section>
