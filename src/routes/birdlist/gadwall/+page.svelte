<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Gadwall';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/08/2026-08-03-165354-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/08/2026-08-03-165355-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/08/2026-08-06-173227-PR.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/09/2026-09-20-151043.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/10/2026-10-09-090232.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/10/2026-10-09-124749.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/10/2026-10-09-124950.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/10/2026-10-09-124841.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/10/2026-10-09-124954.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/10/2026-10-10-161626.jpg?enhanced';
	import p11 from '$lib/images/birds/2026/10/2026-10-13-152744.jpg?enhanced';
	import p12 from '$lib/images/birds/2026/10/2026-10-13-154434.jpg?enhanced';
	import p13 from '$lib/images/birds/2026/10/2026-10-13-154509.jpg?enhanced';
	import p14 from '$lib/images/birds/2026/10/2026-10-04-183420.jpg?enhanced';
	import p15 from '$lib/images/birds/2026/10/2026-10-19-133846.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-03-165354-PR.jpg'
		},
		{
			image: p2,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-03-165355-PR.jpg'
		},
		{
			image: p3,
			caption: 'Weed Lake, Alberta.',
			filename: '2026-08-06-173227-PR.jpg'
		},
		{
			image: p4,
			caption: 'Telford Lake, Leduc County, Alberta.',
			filename: '2026-09-20-151043.jpg'
		},
		{
			image: p5,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-090232.jpg'
		},
		{
			image: p6,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-124749.jpg'
		},
		{
			image: p7,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-124950.jpg'
		},
		{
			image: p8,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-124841.jpg'
		},
		{
			image: p9,
			caption: 'Kinbrook Island Provincial Park, Alberta.',
			filename: '2026-10-09-124954.jpg'
		},
		{
			image: p10,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-10-161626.jpg'
		},
		{
			image: p11,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-13-152744.jpg'
		},
		{
			image: p12,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-13-154434.jpg'
		},
		{
			image: p13,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-13-154509.jpg'
		},
		{
			image: p14,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-04-183420.jpg'
		},
		{
			image: p15,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-19-133846.jpg'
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
