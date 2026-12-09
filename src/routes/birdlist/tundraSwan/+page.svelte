<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Tundra Swan';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/10/2026-10-22-132214.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/10/2026-10-22-132309.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/10/2026-10-22-132740.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/10/2026-10-22-135236.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-22-140424.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-22-140536.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-22-142346.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/10/2026-10-22-144024.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/10/2026-10-22-145153-1.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/10/2026-10-22-170501.jpg?enhanced';
	import p11 from '$lib/images/birds/2026/11/2026-11-02-150327.jpg?enhanced';
	import p12 from '$lib/images/birds/2026/11/2026-11-02-150648.jpg?enhanced';
	import p13 from '$lib/images/birds/2026/11/2026-11-02-150754.jpg?enhanced';
	import p14 from '$lib/images/birds/2026/11/2026-11-02-151013.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-132214.jpg'
		},
		{
			image: p2,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-132309.jpg'
		},
		{
			image: p3,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-132740.jpg'
		},
		{
			image: p4,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-135236.jpg'
		},
		{
			image: p5,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-140424.jpg'
		},
		{
			image: p6,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-140536.jpg'
		},
		{
			image: p7,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-142346.jpg'
		},
		{
			image: p8,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-144024.jpg'
		},
		{
			image: p9,
			caption: 'Timko Lake (Bantry Reservoir), Newell County, Alberta.',
			filename: '2026-10-22-145153-1.jpg'
		},
		{
			image: p10,
			caption: 'Kitsim Reservoir, Newell County, Alberta.',
			filename: '2026-10-22-170501.jpg'
		},
		{
			image: p11,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-02-150327.jpg'
		},
		{
			image: p12,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-02-150648.jpg'
		},
		{
			image: p13,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-02-150754.jpg'
		},
		{
			image: p14,
			caption: 'Cypress County, Alberta.',
			filename: '2026-11-02-151013.jpg'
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
