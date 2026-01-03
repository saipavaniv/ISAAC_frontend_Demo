<script lang="ts">
	interface TimelineEvent {
		date: string;
		title: string;
		description: string;
		icon?: string;
	}

	interface Props {
		events: TimelineEvent[];
	}

	let { events }: Props = $props();

	// Default icon SVG paths
	const defaultIcons: Record<string, string> = {
		meeting: 'M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2 M23 21v-2a4 4 0 0 0-3-3.87 M16 3.13a4 4 0 0 1 0 7.75 M9 7a4 4 0 1 0 0-8 4 4 0 0 0 0 8z',
		name: 'M4 20h16a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.93a2 2 0 0 1-1.66-.9l-.82-1.2A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13c0 1.1.9 2 2 2Z',
		logo: 'M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5',
		committee: 'M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2 M12 3a4 4 0 1 0 0 8 4 4 0 0 0 0-8z M22 21v-2a4 4 0 0 0-3-3.87 M16 3.13a4 4 0 0 1 0 7.75',
		event: 'M8 2v4 M16 2v4 M3 10h18 M21 6H3a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h18a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2z',
		star: 'M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z'
	};
</script>

<div class="relative">
	<!-- Timeline line -->
	<div class="absolute left-6 top-0 bottom-0 w-0.5 bg-gradient-to-b from-primary via-cosmic-purple to-transparent"></div>

	<!-- Events -->
	<div class="space-y-8">
		{#each events as event, index}
			<div class="relative flex gap-6 group" style="animation-delay: {index * 100}ms">
				<!-- Icon bubble -->
				<div
					class="relative z-10 flex-shrink-0 w-12 h-12 rounded-xl bg-cosmic-surface border border-white/10 flex items-center justify-center group-hover:border-primary/50 group-hover:bg-primary/10 transition-all"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="w-5 h-5 text-primary"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path d={defaultIcons[event.icon || 'star']} />
					</svg>
				</div>

				<!-- Content -->
				<div class="flex-1 pb-8">
					<div class="glass-card rounded-xl p-4">
						<span class="text-xs font-semibold text-primary font-accent tracking-wider">
							{event.date}
						</span>
						<h4 class="font-heading font-semibold text-text-primary mt-1">
							{event.title}
						</h4>
						<p class="text-text-secondary text-sm mt-2">
							{event.description}
						</p>
					</div>
				</div>
			</div>
		{/each}
	</div>
</div>
