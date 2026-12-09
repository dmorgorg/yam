<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Ring-Necked Duck';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/10/2026-10-05-145057.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/10/2026-10-05-150425.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/10/2026-10-05-152738.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/11/2026-11-12-154044.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/11/2026-11-14-142015.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/11/2026-11-14-142100.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/11/2026-11-14-142125.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/11/2026-11-14-142223.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/11/2026-11-14-142339.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'County Newell, Alberta.',
			filename: '2026-10-05-145057.jpg'
		},
		{
			image: p2,
			caption: 'County Newell, Alberta.',
			filename: '2026-10-05-150425.jpg'
		},
		{
			image: p3,
			caption: 'County Newell, Alberta.',
			filename: '2026-10-05-152738.jpg'
		},
		{
			image: p4,
			caption: 'Carburn Park, Calgary, Alberta.',
			filename: '2026-11-12-154044.jpg'
		},
		{
			image: p5,
			caption: 'Carburn Park, Calgary, Alberta.',
			filename: '2026-11-14-142015.jpg'
		},
		{
			image: p6,
			caption: 'Carburn Park, Calgary, Alberta.',
			filename: '2026-11-14-142100.jpg'
		},
		{
			image: p7,
			caption: 'Carburn Park, Calgary, Alberta.',
			filename: '2026-11-14-142125.jpg'
		},
		{
			image: p8,
			caption: 'Carburn Park, Calgary, Alberta.',
			filename: '2026-11-14-142223.jpg'
		},
		{
			image: p9,
			caption: 'Carburn Park, Calgary, Alberta.',
			filename: '2026-11-14-142339.jpg'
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
