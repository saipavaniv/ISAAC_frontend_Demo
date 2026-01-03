<script lang="ts">
	interface Props {
		date: string;
		title: string;
		description: string;
		location?: string;
		registrationLink?: string;
		isUpcoming?: boolean;
	}

	let { date, title, description, location = '', registrationLink = '', isUpcoming = true }: Props = $props();

	// Parse date for display
	const eventDate = new Date(date);
	const day = eventDate.getDate();
	const month = eventDate.toLocaleString('default', { month: 'short' }).toUpperCase();
</script>

<article class="glass-card rounded-2xl overflow-hidden group cursor-pointer">
	<div class="flex">
		<!-- Date Badge -->
		<div
			class="flex-shrink-0 w-20 flex flex-col items-center justify-center py-4 bg-gradient-to-br from-primary/20 to-cosmic-purple/20 border-r border-white/10"
		>
			<span class="text-3xl font-bold font-heading text-primary">{day}</span>
			<span class="text-xs font-semibold text-text-secondary tracking-wider">{month}</span>
		</div>

		<!-- Content -->
		<div class="flex-1 p-4">
			<div class="flex items-start justify-between gap-2">
				<div class="flex-1">
					<h3
						class="font-heading font-semibold text-text-primary group-hover:text-primary transition-colors"
					>
						{title}
					</h3>
					{#if location}
						<p class="text-text-muted text-sm flex items-center gap-1 mt-1">
							<svg
								xmlns="http://www.w3.org/2000/svg"
								class="w-3 h-3"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z" />
								<circle cx="12" cy="10" r="3" />
							</svg>
							{location}
						</p>
					{/if}
				</div>

				{#if isUpcoming}
					<span
						class="flex-shrink-0 px-2 py-1 text-xs font-semibold bg-star-gold/20 text-star-gold rounded-full"
					>
						Upcoming
					</span>
				{/if}
			</div>

			<p class="text-text-secondary text-sm mt-2 line-clamp-2">{description}</p>

			{#if registrationLink}
				<a
					href={registrationLink}
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-1.5 mt-3 text-sm font-medium text-primary hover:text-primary-glow transition-colors cursor-pointer"
				>
					Register Now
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
			{/if}
		</div>
	</div>
</article>
