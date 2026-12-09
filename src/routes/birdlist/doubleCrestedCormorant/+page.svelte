<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Double-Crested Cormorant';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/07/2026-07-31-161848-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/07/2026-07-31-173231-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/08/2026-08-03-165545-PR.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/08/2026-08-12-170626-PR.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/08/2026-08-17-173012-PR.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/08/2026-08-17-175000-PR.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/08/2026-08-17-175105-PR.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/10/2026-10-07-144442.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/10/2026-10-07-144642.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/10/2026-10-07-144624.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Inglewood Bird Sanctuary, Calgary, Alberta.',
			filename: '2026-07-31-161848-PR.jpg'
		},
		{
			image: p2,
			caption: 'Inglewood Bird Sanctuary, Calgary, Alberta.',
			filename: '2026-07-31-173231-PR.jpg'
		},
		{
			image: p3,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-03-165545-PR.jpg'
		},
		{
			image: p4,
			caption: 'Harvey Passage, Calgary.',
			filename: '2026-08-12-170626-PR.jpg'
		},
		{
			image: p5,
			caption: 'Lafarge Meadows, Calgary.',
			filename: '2026-08-17-173012-PR.jpg'
		},
		{
			image: p6,
			caption: 'Lafarge Meadows, Calgary.',
			filename: '2026-08-17-175000-PR.jpg'
		},
		{
			image: p7,
			caption: 'Lafarge Meadows, Calgary.',
			filename: '2026-08-17-175105-PR.jpg'
		},
		{
			image: p8,
			caption: 'Kitsim Project Sloughs (West), nr. Brooks, Alberta.',
			filename: '2026-10-07-144442.jpg'
		},
		{
			image: p9,
			caption: 'Kitsim Project Sloughs (West), nr. Brooks, Alberta.',
			filename: '2026-10-07-144642.jpg'
		},
		{
			image: p10,
			caption: 'Kitsim Project Sloughs (West), nr. Brooks, Alberta.',
			filename: '2026-10-07-144624.jpg'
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
