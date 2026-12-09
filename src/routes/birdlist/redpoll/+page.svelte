<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = '(Common) Redpoll';
	let imageModal = $state();

	import f01 from '$lib/images/birds/2025/2025-02-09-115712-PR.jpg?enhanced';
	import f02 from '$lib/images/birds/2025/2025-02-09-115718-PR.jpg?enhanced';
	import f03 from '$lib/images/birds/2025/2025-02-09-115748-PR.jpg?enhanced';
	import f04 from '$lib/images/birds/2025/2025-02-09-115811-PR.jpg?enhanced';

	export const imagesArray = [
		{
			image: f01,
			caption: 'North-West Calgary.',
			filename: '2025-02-09-115712-PR.jpg'
		},
		{
			image: f02,
			caption: 'North-West Calgary.',
			filename: '2025-02-09-115718-PR.jpg'
		},
		{
			image: f03,
			caption: 'North-West Calgary.',
			filename: '2025-02-09-115748-PR.jpg'
		},
		{
			image: f04,
			caption: 'North-West Calgary.',
			filename: '2025-02-09-115811-PR.jpg?enhanced'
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
