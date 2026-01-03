<script lang="ts">
	interface Props {
		name: string;
		role: string;
		photoUrl?: string;
		email?: string;
	}

	let { name, role, photoUrl = '', email = '' }: Props = $props();

	// Generate initials from name
	const initials = name
		.split(' ')
		.map((word) => word[0])
		.join('')
		.substring(0, 2)
		.toUpperCase();
</script>

<div class="flex flex-col items-center text-center group">
	<!-- Photo -->
	<div
		class="w-24 h-24 rounded-2xl bg-gradient-to-br from-primary/20 to-cosmic-purple/20 border border-white/10 flex items-center justify-center mb-4 group-hover:border-primary/30 transition-all overflow-hidden"
	>
		{#if photoUrl}
			<img src={photoUrl} alt={name} class="w-full h-full object-cover" />
		{:else}
			<span class="text-2xl font-bold font-heading gradient-text">{initials}</span>
		{/if}
	</div>

	<!-- Name -->
	<h4 class="font-heading font-semibold text-text-primary">{name}</h4>

	<!-- Role -->
	<p class="text-text-secondary text-sm">{role}</p>

	<!-- Email -->
	{#if email}
		<a
			href="mailto:{email}"
			class="mt-2 inline-flex items-center gap-1 text-xs text-text-muted hover:text-primary transition-colors cursor-pointer"
		>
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
				<rect width="20" height="16" x="2" y="4" rx="2" />
				<path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
			</svg>
			{email}
		</a>
	{/if}
</div>
