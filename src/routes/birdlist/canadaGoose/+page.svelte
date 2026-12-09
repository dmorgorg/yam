<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Canada Goose';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/09/2026-09-12-145933-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/09/2026-09-11-153022-1-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/09/2026-09-12-150223-PR.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/10/2026-10-09-153541.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-09-153931.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-10-160230.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-10-180242.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/09/2026-09-13-125221-PR.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/09/2026-09-13-154613-PR.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/11/2026-11-06-163459.jpg?enhanced';
	import p11 from '$lib/images/birds/2026/11/2026-11-06-163226.jpg?enhanced';
	import p12 from '$lib/images/birds/2026/11/2026-11-07-172005.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Erskine Lake, Alberta.',
			filename: '2026-09-12-145933-PR.jpg'
		},
		{
			image: p2,
			caption: 'Erskine Lake, Alberta.',
			filename: '2026-09-11-153022-1-PR.jpg'
		},
		{
			image: p3,
			caption: 'Erskine Lake, Alberta.',
			filename: '2026-09-12-150223-PR.jpg'
		},
		{
			image: p4,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-153541.jpg'
		},
		{
			image: p5,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-153931.jpg'
		},
		{
			image: p6,
			caption: 'Rosemary, Alberta.',
			filename: '2026-10-10-160230.jpg'
		},
		{
			image: p7,
			caption: 'Rosemary, Alberta.',
			filename: '2026-10-10-180242.jpg'
		},
		{
			image: p8,
			caption: 'Red Deer, Alberta.',
			filename: '2026-09-13-125221-PR.jpg'
		},
		{
			image: p9,
			caption: 'Erskine Lake, Alberta.',
			filename: '2026-09-13-154613-PR.jpg'
		},
		{
			image: p10,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-06-163459.jpg'
		},
		{
			image: p11,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-06-163226.jpg'
		},
		{
			image: p12,
			caption: 'Alberta.',
			filename: '2026-11-07-172005.jpg'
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
