<script lang="ts">
	interface Props {
		name: string;
		abbreviation: string;
		logoUrl?: string;
		websiteUrl?: string;
		email?: string;
	}

	let { name, abbreviation, logoUrl = '', websiteUrl = '', email = '' }: Props = $props();

	// Generate initials from name if no logo
	const initials = name
		.split(' ')
		.map((word) => word[0])
		.join('')
		.substring(0, 2)
		.toUpperCase();
</script>

<a
	href={websiteUrl || '#'}
	target={websiteUrl ? '_blank' : '_self'}
	rel="noopener noreferrer"
	class="glass-card rounded-2xl p-6 flex flex-col items-center text-center group cursor-pointer"
>
	<!-- Logo -->
	<div
		class="w-20 h-20 rounded-2xl bg-gradient-to-br from-primary/20 to-cosmic-purple/20 border border-white/10 flex items-center justify-center mb-4 group-hover:border-primary/30 transition-colors overflow-hidden"
	>
		{#if logoUrl}
			<img src={logoUrl} alt="{name} logo" class="w-full h-full object-contain p-2" />
		{:else}
			<span class="text-2xl font-bold font-heading gradient-text">{initials}</span>
		{/if}
	</div>

	<!-- Club Name -->
	<h3 class="font-heading font-semibold text-text-primary group-hover:text-primary transition-colors mb-1">
		{name}
	</h3>

	<!-- Abbreviation -->
	<p class="text-text-secondary text-sm">{abbreviation}</p>

	<!-- Email Link -->
	{#if email}
		<a
			href="mailto:{email}"
			onclick={(e) => e.stopPropagation()}
			class="mt-3 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-white/5 text-text-secondary hover:bg-primary/20 hover:text-primary transition-all text-xs cursor-pointer"
			aria-label="Email {name}"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="w-3.5 h-3.5"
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
			Email
		</a>
	{/if}
</a>
