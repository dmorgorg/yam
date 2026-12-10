<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import ImageModal from '$lib/components/ImageModal.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'The Ruta de la Plata, southwards';
	let imageModal = $state();

	import sp01 from '$lib/images/2024SpainAndPortugal/2024-05-02-125625.jpg?enhanced';
	import sp02 from '$lib/images/2024SpainAndPortugal/2024-05-02-125643.jpg?enhanced';
	import sp03 from '$lib/images/2024SpainAndPortugal/2024-05-03-152325.jpg?enhanced';
	import sp04 from '$lib/images/2024SpainAndPortugal/2024-05-04-152522.jpg?enhanced';
	import sp05 from '$lib/images/2024SpainAndPortugal/2024-05-05-160954.jpg?enhanced';
	import sp06 from '$lib/images/2024SpainAndPortugal/2024-05-05-161813.jpg?enhanced';

	export const imagesArray = [
		{
			image: sp01,
			caption: 'Somewhere in South-East London (on my way to the train to Portsmouth)',
			filename: '2024-05-02-125625.jpg'
		},
		{
			image: sp02,
			caption: 'South-East London',
			filename: '2024-05-02-125643.jpg'
		},
		{
			image: sp03,
			caption: 'On the ferry from Portsmouth to Santander',
			filename: '2024-05-03-152325.jpg'
		},
		{
			image: sp04,
			caption:
				'The narrow-gauge Fev&eacute; railway along the north coast is very bicycle-friendly. Santander to Oviedo.',
			filename: '2024-05-04-152522.jpg'
		},
		{
			image: sp05,
			caption: 'Oviedo',
			filename: '2024-05-05-165729.jpg'
		},
		{
			image: sp06,
			caption: 'Oviedo',
			filename: '2024-05-05-161813.jpg'
		},
		{
			image: sp06,
			caption: 'The Camino Primitivo starts in Oviedo',
			filename: '2024-05-05-165729.jpg'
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
	enhanced\:img {
		border: 1px solid black;
		box-shadow: 0 0 0.5em 0.15em grey;
		height: auto;
		width: 100%;
	}
</style>
