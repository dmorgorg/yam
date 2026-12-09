<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Pied-Billed Grebe';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/08/2026-08-17-184236-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/08/2026-08-17-184256-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/10/2026-10-08-160720.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/10/2026-10-09-090257.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-09-091441.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-09-135318.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-09-142325.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/10/2026-10-04-183148.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/10/2026-10-04-183230.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/10/2026-10-22-124703.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Lafarge Meadows, Fish Creek PP, Calgary.',
			filename: '2026-08-17-184236-PR.jpg'
		},
		{
			image: p2,
			caption: 'Lafarge Meadows, Fish Creek PP, Calgary.',
			filename: '2026-08-17-184256-PR.jpg'
		},
		{
			image: p3,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-08-160720.jpg'
		},
		{
			image: p4,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-090257.jpg'
		},
		{
			image: p5,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-091441.jpg'
		},
		{
			image: p6,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-135318.jpg'
		},
		{
			image: p7,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-142325.jpg'
		},
		{
			image: p8,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-04-183148.jpg'
		},
		{
			image: p9,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-04-183230.jpg'
		},
		{
			image: p10,
			caption: "Tilley 'B' Reservoir, Newell County, Alberta.",
			filename: '2026-10-22-124703.jpg'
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
