<script lang="ts">
	import { onMount } from 'svelte';

	let canvas: HTMLCanvasElement;
	let ctx: CanvasRenderingContext2D | null;
	let stars: Array<{ x: number; y: number; radius: number; opacity: number; speed: number }> = [];
	let animationId: number;

	onMount(() => {
		ctx = canvas.getContext('2d');
		if (!ctx) return;

		const resizeCanvas = () => {
			canvas.width = window.innerWidth;
			canvas.height = window.innerHeight;
			initStars();
		};

		const initStars = () => {
			stars = [];
			const starCount = Math.floor((canvas.width * canvas.height) / 8000);
			for (let i = 0; i < starCount; i++) {
				stars.push({
					x: Math.random() * canvas.width,
					y: Math.random() * canvas.height,
					radius: Math.random() * 1.5 + 0.5,
					opacity: Math.random() * 0.8 + 0.2,
					speed: Math.random() * 0.5 + 0.1
				});
			}
		};

		const animate = () => {
			if (!ctx) return;
			ctx.clearRect(0, 0, canvas.width, canvas.height);

			stars.forEach((star) => {
				ctx!.beginPath();
				ctx!.arc(star.x, star.y, star.radius, 0, Math.PI * 2);
				ctx!.fillStyle = `rgba(255, 255, 255, ${star.opacity * (0.5 + 0.5 * Math.sin(Date.now() * 0.001 * star.speed))})`;
				ctx!.fill();

				// Slow upward drift
				star.y -= star.speed * 0.1;
				if (star.y < -10) {
					star.y = canvas.height + 10;
					star.x = Math.random() * canvas.width;
				}
			});

			animationId = requestAnimationFrame(animate);
		};

		resizeCanvas();
		window.addEventListener('resize', resizeCanvas);
		animate();

		return () => {
			window.removeEventListener('resize', resizeCanvas);
			cancelAnimationFrame(animationId);
		};
	});
</script>

<div class="absolute inset-0 overflow-hidden pointer-events-none">
	<!-- Canvas starfield -->
	<canvas bind:this={canvas} class="absolute inset-0"></canvas>

	<!-- Nebula gradient overlays -->
	<div
		class="absolute top-0 left-1/4 w-[600px] h-[600px] bg-primary/20 rounded-full blur-[150px] opacity-30"
	></div>
	<div
		class="absolute top-1/3 right-0 w-[500px] h-[500px] bg-cosmic-purple/20 rounded-full blur-[150px] opacity-20"
	></div>
	<div
		class="absolute bottom-0 left-0 w-[400px] h-[400px] bg-secondary/20 rounded-full blur-[120px] opacity-25"
	></div>

	<!-- Subtle grid pattern -->
	<div
		class="absolute inset-0 opacity-[0.03]"
		style="background-image: linear-gradient(rgba(255,255,255,0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.1) 1px, transparent 1px); background-size: 50px 50px;"
	></div>
</div>
