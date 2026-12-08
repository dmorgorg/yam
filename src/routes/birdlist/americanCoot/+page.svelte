<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'American Coot';
	let imageModal = $state();

	// american coot
	import c01 from '$lib/images/birds/2026/07/2026-07-13-144412.jpg?enhanced';
	import c02 from '$lib/images/birds/2026/07/2026-07-13-144457-PR.jpg?enhanced';
	import c03 from '$lib/images/birds/2026/07/2026-07-13-144543-PR.jpg?enhanced';
	import c04 from '$lib/images/birds/2026/07/2026-07-29-193153-PR.jpg?enhanced';
	import c05 from '$lib/images/birds/2026/07/2026-07-22-163242.jpg?enhanced';
	import c06 from '$lib/images/birds/2026/07/2026-07-22-165840.jpg?enhanced';
	import c07 from '$lib/images/birds/2026/07/2026-07-22-170224.jpg?enhanced';
	import c08 from '$lib/images/birds/2026/07/2026-07-22-182600.jpg?enhanced';
	import c09 from '$lib/images/birds/2026/07/2026-07-29-180634-PR.jpg?enhanced';
	import c10 from '$lib/images/birds/2026/07/2026-07-29-182716-PR.jpg?enhanced';
	import c11 from '$lib/images/birds/2026/08/2026-08-07-171239-PR.jpg?enhanced';
	import c12 from '$lib/images/birds/2026/08/2026-08-07-175159-PR.jpg?enhanced';
	import c13 from '$lib/images/birds/2026/07/2026-07-29-191057-PR.jpg?enhanced';
	import c14 from '$lib/images/birds/2026/07/2026-07-29-193707-PR.jpg?enhanced';
	import c15 from '$lib/images/birds/2026/07/2026-07-29-180502-PR.jpg?enhanced';
	import c16 from '$lib/images/birds/2026/07/2026-07-29-193440-PR.jpg?enhanced';
	import c17 from '$lib/images/birds/2026/10/2026-10-13-162631.jpg?enhanced';
	import c18 from '$lib/images/birds/2026/10/2026-10-05-144311.jpg?enhanced';

	export const imagesArray = [
		{
			image: c12,
			location: 'Frank Lake, Alberta.',
			filename: '2026-08-07-175159-PR.jpg'
		},
		{
			image: c01,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-13-144412.jpg'
		},
		{
			image: c05,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-22-163242.jpg'
		},
		{
			image: c11,
			location: 'Frank Lake, Alberta.',
			filename: '2026-08-07-171239-PR.jpg'
		},
		{
			image: c02,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-13-144457-PR.jpg'
		},
		{
			image: c09,
			location: 'Bridlewood Wetlands, Calgary, Alberta.',
			filename: '2026-07-29-180634-PR.jpg'
		},
		{
			image: c15,
			location: 'Bridlewood Wetlands, Calgary, Alberta.',
			filename: '2026-07-29-180502-PR.jpg'
		},
		{
			image: c03,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-13-144543-PR.jpg'
		},
		{
			image: c04,
			location: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-193153-PR.jpg'
		},
		{
			image: c13,
			location: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-191057-PR.jpg'
		},
		{
			image: c14,
			location: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-193707-PR.jpg'
		},
		{
			image: c16,
			location: 'Bridlewood Wetlands, Calgary.',
			filename: '2026-07-29-193440-PR.jpg'
		},
		{
			image: c06,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-22-165840.jpg'
		},
		{
			image: c08,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-22-182600.jpg'
		},
		{
			image: c07,
			location: 'Frank Lake, Alberta.',
			filename: '2026-07-22-170224.jpg'
		},

		{
			image: c10,
			location: 'Bridlewood Wetlands, Calgary, Alberta.',
			filename: '2026-07-29-182716-PR.jpg'
		},
		{
			image: c17,
			location: 'Badger Lake Reservoir, Newell County, Alberta.',
			filename: '2026-10-13-162631.jpg'
		},
		{
			image: c18,
			location: 'Newell County, Alberta.',
			filename: '2026-10-05-144311.jpg'
		}
	];
</script>

<div class="container bird-list">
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
				<div class="location">{@html img.location}</div>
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
