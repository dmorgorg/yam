<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Snow Goose';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/09/2026-09-23-150453.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/09/2026-09-23-151455.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/09/2026-09-23-151512.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/10/2026-10-11-175738.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-10-175200.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-10-175500.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-10-175725.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/10/2026-10-11-163328.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/10/2026-10-11-175411.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/10/2026-10-11-180031.jpg?enhanced';
	import p11 from '$lib/images/birds/2026/10/2026-10-11-181546.jpg?enhanced';
	import p12 from '$lib/images/birds/2026/10/2026-10-11-172727.jpg?enhanced';
	import p13 from '$lib/images/birds/2026/10/2026-10-10-175743.jpg?enhanced';
	import p14 from '$lib/images/birds/2026/10/2026-10-10-175750.jpg?enhanced';
	import p15 from '$lib/images/birds/2026/10/2026-10-13-175525.jpg?enhanced';
	import p16 from '$lib/images/birds/2026/10/2026-10-13-175553.jpg?enhanced';
	import p17 from '$lib/images/birds/2026/10/2026-10-13-175608.jpg?enhanced';
	import p18 from '$lib/images/birds/2026/10/2026-10-13-175613.jpg?enhanced';
	import p19 from '$lib/images/birds/2026/10/2026-10-15-164903-1.jpg?enhanced';
	import p20 from '$lib/images/birds/2026/10/2026-10-15-165005.jpg?enhanced';
	import p21 from '$lib/images/birds/2026/10/2026-10-15-165011.jpg?enhanced';
	import p22 from '$lib/images/birds/2026/10/2026-10-15-165522.jpg?enhanced';
	import p23 from '$lib/images/birds/2026/10/2026-10-15-171458.jpg?enhanced';
	import p24 from '$lib/images/birds/2026/10/2026-10-15-171554.jpg?enhanced';
	import p25 from '$lib/images/birds/2026/10/2026-10-15-172033.jpg?enhanced';
	import p26 from '$lib/images/birds/2026/10/2026-10-15-172213.jpg?enhanced';
	import p27 from '$lib/images/birds/2026/10/2026-10-18-165503.jpg?enhanced';
	import p28 from '$lib/images/birds/2026/10/2026-10-18-165646.jpg?enhanced';
	import p29 from '$lib/images/birds/2026/10/2026-10-18-165743.jpg?enhanced';
	import p30 from '$lib/images/birds/2026/10/2026-10-18-171723.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Alix, Alberta.',
			filename: '2026-09-23-150453.jpg'
		},
		{
			image: p2,
			caption: 'Alix, Alberta.',
			filename: '2026-09-23-151455.jpg'
		},
		{
			image: p3,
			caption: 'Alix, Alberta.',
			filename: '2026-09-23-151512.jpg'
		},
		{
			image: p4,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-11-175738.jpg'
		},
		{
			image: p5,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-10-175200.jpg'
		},
		{
			image: p6,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-10-175500.jpg'
		},
		{
			image: p7,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-10-175725.jpg'
		},
		{
			image: p8,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-11-163328.jpg'
		},
		{
			image: p9,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-11-175411.jpg'
		},
		{
			image: p10,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-11-180031.jpg'
		},
		{
			image: p11,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-11-181546.jpg'
		},
		{
			image: p12,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-11-172727.jpg'
		},
		{
			image: p13,
			caption: 'Lathom, Alberta.',
			filename: '2026-10-10-175743.jpg'
		},
		{
			image: p14,
			caption: 'Kitsim Reservoir, Alberta.',
			filename: '2026-10-10-175750.jpg'
		},
		{
			image: p15,
			caption: 'Kitsim Reservoir, Alberta.',
			filename: '2026-10-13-175525.jpg'
		},
		{
			image: p16,
			caption: 'Kitsim Reservoir, Alberta.',
			filename: '2026-10-13-175553.jpg'
		},
		{
			image: p17,
			caption: 'Kitsim Reservoir, Alberta.',
			filename: '2026-10-13-175608.jpg'
		},
		{
			image: p18,
			caption: 'Kitsim Reservoir, Alberta.',
			filename: '2026-10-13-175613.jpg'
		},
		{
			image: p19,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-164903-1.jpg'
		},
		{
			image: p20,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-165005.jpg'
		},
		{
			image: p21,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-165011.jpg'
		},
		{
			image: p22,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-165522.jpg'
		},
		{
			image: p23,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-171458.jpg'
		},
		{
			image: p24,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-171554.jpg'
		},
		{
			image: p25,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-172033.jpg'
		},
		{
			image: p26,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-15-172213.jpg'
		},
		{
			image: p27,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-18-165503.jpg'
		},
		{
			image: p28,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-18-165646.jpg'
		},
		{
			image: p29,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-18-165743.jpg'
		},
		{
			image: p30,
			caption: 'Slough immediately north of McGregor Reservoir, Milo, Alberta.',
			filename: '2026-10-18-171723.jpg'
		}
	];
</script>

<div class="container bird-list-species-page">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="title">{title}</div>
		<Spacer fontSize="clamp(10px, 1.75vw, 20px)" />
	</div>
	<main>
		{#each imagesArray as img, index}
			<div class="thumbnail">
				<button
					class="thumbnail-button"
					aria-label="Enlarge photograph {index + 1} of {title}"
					onclick={() => imageModal.open(index)}
				>
					<enhanced:img
						src={img.image}
						sizes="(min-width:1920px) 1800px, (min-width:1080px) 1080px, (min-width:768px) 768px"
						alt=""
					/>
				</button>
				<div class="caption">{@html img.caption}</div>
				<div class="filename">{@html img.filename}</div>
			</div>
		{/each}
	</main>
</div>

<ImageModal bind:this={imageModal} {imagesArray} {title} />

<style>
	/* .container {
		font-family: text;
	} */

	.thumbnail {
		min-width: 400px;
		text-align: center;
		width: 20%;

		enhanced\:img {
			border: 1px solid black;
			box-shadow: 0 0 0.5em 0.15em grey;
			height: auto;

			width: 100%;
		}
	}

	.thumbnail-button {
		width: 100%;
		padding: 0;
		border: 0;
		background: transparent;
		cursor: zoom-in;
	}
</style>
