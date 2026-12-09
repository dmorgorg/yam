<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'American White Pelican';
	let imageModal = $state();

	import p01 from '$lib/images/birds/2026/07/2026-07-13-150619-PR.jpg?enhanced';
	import p02 from '$lib/images/birds/2026/07/2026-07-13-145801-PR.jpg?enhanced';
	import p03 from '$lib/images/birds/2026/07/2026-07-29-183053-PR.jpg?enhanced';
	import p04 from '$lib/images/birds/2026/07/2026-07-29-182931-PR.jpg?enhanced';
	import p05 from '$lib/images/birds/2026/09/2026-09-20-141732.jpg?enhanced';
	import p06 from '$lib/images/birds/2026/09/2026-09-20-151225.jpg?enhanced';
	import p07 from '$lib/images/birds/2026/09/2026-09-20-175307.jpg?enhanced';
	import p08 from '$lib/images/birds/2026/09/2026-09-20-175339.jpg?enhanced';
	import p09 from '$lib/images/birds/2026/10/2026-10-06-172834.jpg?enhanced';

	export const imagesArray = [
		{
			image: p01,
			caption: 'Frank Lake, Alberta.',
			filename: '2026-07-13-150619-PR.jpg'
		},
		{
			image: p02,
			caption: 'Frank Lake, Alberta.',
			filename: '2026-07-13-145801-PR.jpg'
		},
		{
			image: p03,
			caption: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-183053-PR.jpg'
		},
		{
			image: p04,
			caption: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-182931-PR.jpg'
		},
		{
			image: p05,
			caption: 'Telford Lake, Leduc County, Alberta.',
			filename: '2026-09-20-141732.jpg'
		},
		{
			image: p06,
			caption: 'Telford Lake, Leduc County, Alberta.',
			filename: '2026-09-20-151225.jpg'
		},
		{
			image: p07,
			caption: 'Telford Lake, Leduc County, Alberta.',
			filename: '2026-09-20-175307.jpg'
		},
		{
			image: p08,
			caption: 'Telford Lake, Leduc County, Alberta.',
			filename: '2026-09-20-175339.jpg'
		},
		{
			image: p09,
			caption: 'Kitsim Reservoir nr Brooks, Alberta.',
			filename: '2026-10-06-172834.jpg'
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
