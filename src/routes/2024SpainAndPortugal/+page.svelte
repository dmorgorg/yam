<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Ruta de la Plata Ride';
	let imageModal = $state();

	import s03 from '$lib/images/birds/2026/08/2026-08-06-165118-PR.jpg?enhanced';
	import s04 from '$lib/images/birds/2026/08/2026-08-06-165313-PR.jpg?enhanced';
	import s05 from '$lib/images/birds/2026/08/2026-08-06-165333-PR.jpg?enhanced';
	import s06 from '$lib/images/birds/2026/08/2026-08-14-180337-PR.jpg?enhanced';

	export const imagesArray = [
		{
			image: s03,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-06-165118-PR.jpg'
		},
		{
			image: s05,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-06-165313-PR.jpg'
		},
		{
			image: s04,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-06-165333-PR.jpg'
		},
		{
			image: s06,
			caption: 'Weed Lake, Alberta. ',
			filename: '2026-08-14-180337-PR.jpg'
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
