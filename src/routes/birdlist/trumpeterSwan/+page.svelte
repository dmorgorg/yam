<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Trumpeter Swan';
	let imageModal = $state();

	import p1 from '$lib/images/birds/2026/09/2026-09-02-144803-PR.jpg?enhanced';
	import p2 from '$lib/images/birds/2026/09/2026-09-02-144719-PR.jpg?enhanced';
	import p3 from '$lib/images/birds/2026/09/2026-09-02-153521-PR.jpg?enhanced';
	import p4 from '$lib/images/birds/2026/09/2026-09-04-165200-PR.jpg?enhanced';
	import p5 from '$lib/images/birds/2026/09/2026-09-02-144552-PR.jpg?enhanced';
	import p6 from '$lib/images/birds/2026/09/2026-09-02-145039-PR.jpg?enhanced';
	import p7 from '$lib/images/birds/2026/09/2026-09-02-150217-PR.jpg?enhanced';
	import p8 from '$lib/images/birds/2026/09/2026-09-21-170151.jpg?enhanced';
	import p9 from '$lib/images/birds/2026/09/2026-09-21-160953.jpg?enhanced';
	import p10 from '$lib/images/birds/2026/10/2026-10-04-171944.jpg?enhanced';
	import p11 from '$lib/images/birds/2026/11/2026-11-11-142949.jpg?enhanced';
	import p12 from '$lib/images/birds/2026/11/2026-11-11-143031.jpg?enhanced';
	import p13 from '$lib/images/birds/2026/11/2026-11-11-143124.jpg?enhanced';
	import p14 from '$lib/images/birds/2026/11/2026-11-11-143153.jpg?enhanced';
	import p15 from '$lib/images/birds/2026/11/2026-11-11-143249.jpg?enhanced';

	export const imagesArray = [
		{
			image: p1,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-02-144803-PR.jpg'
		},
		{
			image: p2,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-02-144719-PR.jpg'
		},
		{
			image: p3,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-02-153521-PR.jpg'
		},
		{
			image: p4,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-04-165200-PR.jpg'
		},
		{
			image: p5,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-02-144552-PR.jpg'
		},
		{
			image: p6,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-02-145039-PR.jpg'
		},
		{
			image: p7,
			caption: 'Cochrane, Alberta.',
			filename: '2026-09-02-150217-PR.jpg'
		},
		{
			image: p8,
			caption: 'Erskine Lake, Stettler County, Alberta.',
			filename: '2026-09-21-170151.jpg'
		},
		{
			image: p9,
			caption: 'Lacombe County, Alberta.',
			filename: '2026-09-21-160953.jpg'
		},
		{
			image: p10,
			caption: 'Newell County, Alberta.',
			filename: '2026-10-04-171944.jpg'
		},
		{
			image: p11,
			caption: 'Lacombe County, Alberta.',
			filename: '2026-11-11-142949.jpg'
		},
		{
			image: p12,
			caption: 'Lacombe, Alberta.',
			filename: '2026-11-11-143031.jpg'
		},
		{
			image: p13,
			caption: 'Lacombe, Alberta.',
			filename: '2026-11-11-143124.jpg'
		},
		{
			image: p14,
			caption: 'Lacombe, Alberta.',
			filename: '2026-11-11-143153.jpg'
		},
		{
			image: p15,
			caption: 'Lacombe, Alberta.',
			filename: '2026-11-11-143249.jpg'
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
