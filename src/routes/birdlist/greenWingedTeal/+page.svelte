<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Green-Winged Teal';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/08/2026-08-14-182007-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/08/2026-08-14-182156-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/09/2026-09-26-144746.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/09/2026-09-26-171828.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-27-153310.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-27-153344.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/11/2026-11-02-151110.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/11/2026-11-02-151124.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-14-182007-PR.jpg'
		},
		{
			image: p2,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-14-182156-PR.jpg'
		},
		{
			image: p3,
			caption: 'Kinbrook Provincial Park, Alberta.',
			filename: '2026-09-26-144746.jpg'
		},
		{
			image: p4,
			caption: 'Kinbrook Provincial Park, Alberta.',
			filename: '2026-09-26-171828.jpg'
		},
		{
			image: p5,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-10-27-153310.jpg'
		},
		{
			image: p6,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-10-27-153344.jpg'
		},
		{
			image: p7,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-02-151110.jpg'
		},
		{
			image: p8,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-02-151124.jpg'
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
