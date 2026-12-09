<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'American Robin';
	let imageModal = $state();

	import thrush06 from '$lib/images/birds/2026/10/2026-10-14-131101.jpg?enhanced';
	import thrush07 from '$lib/images/birds/2026/09/2026-09-02-171303-PR.jpg?enhanced';
	import thrush08 from '$lib/images/birds/2026/07/2026-07-29-181323-PR.jpg?enhanced';
	import thrush09 from '$lib/images/birds/2026/04/2026-04-06-162401-PR.jpg?enhanced';
	import thrush10 from '$lib/images/birds/2026/04/2026-04-06-162823-PR.jpg?enhanced';
	import thrush11 from '$lib/images/birds/2026/04/2026-04-06-163324-PR.jpg?enhanced';

	export const imagesArray = [
		{
			image: thrush09,
			caption: 'North-West Calgary, Alberta.',
			filename: '2026-04-06-162401-PR.jpg'
		},
		{
			image: thrush10,
			caption: 'North-West Calgary, Alberta.',
			filename: '2026-04-06-162823-PR.jpg'
		},
		{
			image: thrush11,
			caption: 'North-West Calgary, Alberta.',
			filename: '2026/04/2026-04-06-163324-PR.jpg'
		},
		{
			image: thrush08,
			caption: 'Bridlewood Wetlands, Calgary, Alberta.',
			filename: '2026-07-29-181323-PR.jpg'
		},
		{
			image: thrush07,
			caption: 'Ellis Bird Farm, Lacombe, Alberta.',
			filename: '2026-09-02-171303-PR.jpg'
		},
		{
			image: thrush06,
			caption: 'Tillebrook Provincial Park, Alberta.',
			filename: '2026-10-14-131101.jpg'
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
