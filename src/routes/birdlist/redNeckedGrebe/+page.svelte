<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Red-Necked Grebe';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/07/2026-07-29-183328-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/07/2026-07-29-193141-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/07/2026-07-29-193221-PR.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/10/2026-10-02-141123.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-02-141208.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-07-181913.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-05-164746.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/10/2026-10-05-170227.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-183328-PR.jpg'
		},
		{
			image: p2,
			caption: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-193141-PR.jpg'
		},
		{
			image: p3,
			caption: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-193221-PR.jpg'
		},
		{
			image: p4,
			caption: 'Timko Lake, Alberta.',
			filename: '2026-10-02-141123.jpg'
		},
		{
			image: p5,
			caption: 'Timko Lake, Alberta.',
			filename: '2026-10-02-141208.jpg'
		},
		{
			image: p6,
			caption: 'Kitsim Reservoir nr. Brooks, Alberta.',
			filename: '2026-10-07-181913.jpg'
		},
		{
			image: p7,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-05-164746.jpg'
		},
		{
			image: p8,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-05-170227.jpg'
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
