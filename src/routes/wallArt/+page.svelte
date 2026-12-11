<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'Wall Art';
	let imageModal = $state();

	import w01 from '$lib/images/2024SpainAndPortugal/2024-05-02-125625.jpg?enhanced';
	import w02 from '$lib/images/2024SpainAndPortugal/2024-05-02-125643.jpg?enhanced';
	import w03 from '$lib/images/2024SpainAndPortugal/2024-05-05-161813.jpg?enhanced';
	import w04 from '$lib/images/2024SpainAndPortugal/2024-05-05-165729.jpg?enhanced';
	import w05 from '$lib/images/2024SpainAndPortugal/2024-05-12-133951.jpg?enhanced';
	import w06 from '$lib/images/2024SpainAndPortugal/2024-05-12-180010.jpg?enhanced';
	import w07 from '$lib/images/2024SpainAndPortugal/2024-05-12-180351.jpg?enhanced';

	export const imagesArray = [
		{
			image: w01,
			caption: 'Somewhere in South-East London (on my way to the train to Portsmouth)',
			filename: '2024-05-02-125625.jpg'
		},
		{
			image: w02,
			caption: 'South-East London',
			filename: '2024-05-02-125643.jpg'
		},
		{
			image: w03,
			caption: 'Oviedo, Asturias',
			filename: '2024-05-05-161813.jpg'
		},
		{
			image: w04,
			caption: 'The Camino Primitivo starts in Oviedo',
			filename: '2024-05-05-165729.jpg'
		},
		{
			image: w05,
			caption: 'By the train station in Villamanin (between Pola de Lena and Le&oacute;n).',
			filename: '2024-05-12-133951.jpg'
		},
		{
			image: w06,
			caption: 'A bike shop on the outskirts of Le&oacute;n',
			filename: '2024-05-12-180010.jpg'
		},
		{
			image: w07,
			caption: 'Another bike shop on the outskirts of Le&oacute;n',
			filename: '2024-05-12-180351.jpg'
		}
	];
</script>

<div class="container wall-art-page">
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
				<div class="filename">({@html img.filename})</div>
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
