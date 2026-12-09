<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Ring-Billed Gull';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/08/2026-08-12-171404-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/08/2026-08-12-165851-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/08/2026-08-12-165231-PR.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/09/2026-09-13-145808-PR.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/09/2026-09-13-150009-PR.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/09/2026-09-13-150027-1-PR.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-13-163719.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/11/2026-11-16-154902.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/11/2026-11-16-154954.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/11/2026-11-16-155055.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Harvey Passage, Calgary.',
			filename: '2026-08-12-171404-PR.jpg'
		},
		{
			image: p2,
			caption: 'Harvey Passage, Calgary.',
			filename: '2026-08-12-165851-PR.jpg'
		},
		{
			image: p3,
			caption: 'Harvey Passage, Calgary.',
			filename: '2026-08-12-165231-PR.jpg'
		},
		{
			image: p4,
			caption: 'Red Deer, Alberta.',
			filename: '2026-09-13-145808-PR.jpg'
		},
		{
			image: p5,
			caption: 'Red Deer, Alberta.',
			filename: '2026-09-13-150009-PR.jpg'
		},
		{
			image: p6,
			caption: 'Red Deer, Alberta.',
			filename: '2026-09-13-150027-1-PR.jpg'
		},
		{
			image: p7,
			caption: 'Badger Lake Reservoir, Newell County, Alberta.',
			filename: '2026-10-13-163719.jpg'
		},
		{
			image: p8,
			caption: 'Elliston Lake, Calgary, Alberta.',
			filename: '2026-11-16-154902.jpg'
		},
		{
			image: p9,
			caption: 'Elliston Lake, Calgary, Alberta.',
			filename: '2026-11-16-154954.jpg'
		},
		{
			image: p10,
			caption: 'Elliston Lake, Calgary, Alberta.',
			filename: '2026-11-16-155055.jpg'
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
