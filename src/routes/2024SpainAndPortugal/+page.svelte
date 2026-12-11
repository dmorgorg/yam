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
	import sp07 from '$lib/images/2024SpainAndPortugal/2024-05-05-163011.jpg?enhanced';
	import sp08 from '$lib/images/2024SpainAndPortugal/2024-05-05-165540.jpg?enhanced';
	import sp09 from '$lib/images/2024SpainAndPortugal/2024-05-05-165729.jpg?enhanced';
	import sp10 from '$lib/images/2024SpainAndPortugal/2024-05-05-170326.jpg?enhanced';
	import sp11 from '$lib/images/2024SpainAndPortugal/2024-05-07-125106.jpg?enhanced';
	import sp12 from '$lib/images/2024SpainAndPortugal/2024-05-08-120238.jpg?enhanced';
	import sp13 from '$lib/images/2024SpainAndPortugal/2024-05-08-130522.jpg?enhanced';
	import sp14 from '$lib/images/2024SpainAndPortugal/2024-05-08-130538.jpg?enhanced';
	import sp15 from '$lib/images/2024SpainAndPortugal/2024-05-08-144643.jpg?enhanced';
	import sp16 from '$lib/images/2024SpainAndPortugal/2024-05-11-125619.jpg?enhanced';
	import sp17 from '$lib/images/2024SpainAndPortugal/2024-05-11-151131.jpg?enhanced';
	import sp18 from '$lib/images/2024SpainAndPortugal/2024-05-11-163745.jpg?enhanced';
	import sp018 from '$lib/images/2024SpainAndPortugal/2024-05-11-165755.jpg?enhanced';
	import sp19 from '$lib/images/2024SpainAndPortugal/2024-05-11-180051.jpg?enhanced';
	import sp20 from '$lib/images/2024SpainAndPortugal/2024-05-11-181626.jpg?enhanced';
	import sp21 from '$lib/images/2024SpainAndPortugal/2024-05-11-185737.jpg?enhanced';
	import sp22 from '$lib/images/2024SpainAndPortugal/2024-05-12-085213.jpg?enhanced';
	import sp23 from '$lib/images/2024SpainAndPortugal/2024-05-12-090315.jpg?enhanced';
	import sp24 from '$lib/images/2024SpainAndPortugal/2024-05-12-133951.jpg?enhanced';
	import sp25 from '$lib/images/2024SpainAndPortugal/2024-05-12-134752.jpg?enhanced';
	import sp26 from '$lib/images/2024SpainAndPortugal/2024-05-12-153544.jpg?enhanced';
	import sp27 from '$lib/images/2024SpainAndPortugal/2024-05-12-175945.jpg?enhanced';
	import sp027 from '$lib/images/2024SpainAndPortugal/2024-05-12-180010.jpg?enhanced';
	import sp28 from '$lib/images/2024SpainAndPortugal/2024-05-12-180351.jpg?enhanced';
	import sp29 from '$lib/images/2024SpainAndPortugal/2024-05-14-121055.jpg?enhanced';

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
			image: sp07,
			caption: 'Umbrellas appear to be standard equipment!',
			filename: '2024-05-05-163011.jpg'
		},
		{
			image: sp08,
			caption: 'Oviedo',
			filename: '2024-05-05-165540.jpg'
		},
		{
			image: sp09,
			caption: 'The Camino Primitivo starts in Oviedo',
			filename: '2024-05-05-165729.jpg'
		},
		{
			image: sp10,
			caption: 'Oviedo',
			filename: '2024-05-05-170326.jpg'
		},
		{
			image: sp11,
			caption: 'Oviedo',
			filename: '2024-05-07-125106.jpg'
		},
		{
			image: sp12,
			caption: 'It gets hilly immediately south of Oviedo',
			filename: '2024-05-08-120238.jpg'
		},
		{
			image: sp13,
			caption: 'Beautiful countryside.',
			filename: '2024-05-08-130522.jpg'
		},
		{
			image: sp14,
			caption: 'Quiet lanes and not too hot. Quite magical.',
			filename: '2024-05-08-44643.jpg'
		},
		{
			image: sp15,
			caption: 'These are the Cantabrian mountains.',
			filename: '2024-05-08-144643.jpg'
		},
		{
			image: sp16,
			caption: 'Climbing south from Pola de Lena; a hard day with accompanying rain.',
			filename: '2024-05-11-125619.jpg'
		},

		{
			image: sp17,
			caption: 'But rewarding views approaching the pass.',
			filename: '2024-05-11-151131.jpg'
		},
		{
			image: sp18,
			caption: "There's even a skihill up here.",
			filename: '2024-05-11-163745.jpg'
		},
		{
			image: sp018,
			caption: 'Weak legs and a heavy bike: There was a lot of pushing the bike on this day.',
			filename: '2024-05-11-165755.jpg'
		},
		{
			image: sp19,
			caption: 'A rest at the pass.',
			filename: '2024-05-11-180051.jpg'
		},
		{
			image: sp20,
			caption: 'Gentle downhill with better weather, over the mountains and into the rain shadow.',
			filename: '2024-05-11-181626.jpg'
		},
		{
			image: sp21,
			caption: 'Plenty to keep rock-climbers occupied.',
			filename: '2024-05-11-185737.jpg'
		},
		{
			image: sp22,
			caption: 'Villamanin, where a youth hostel provided inexpensive accommodation.',
			filename: '2024-05-12-085213.jpg'
		},
		{
			image: sp23,
			caption: 'Villamanin.',
			filename: '2024-05-12-133951.jpg'
		},
		{
			image: sp24,
			caption: 'Villamanin.',
			filename: '2024-05-12-133951.jpg'
		},
		{
			image: sp25,
			caption: 'The railway station, Villamanin. One train stops here everyday',
			filename: '2024-05-12-134752.jpg'
		},
		{
			image: sp26,
			caption: 'An easy day down to Le&oacute;n, worthy of few stops to enjoy the surroundings',
			filename: '2024-05-12-153544.jpg'
		},
		{
			image: sp27,
			caption: 'A bike shop on the outskirts of Le&oacute;n',
			filename: '2024-05-12-180010.jpg'
		},
		{
			image: sp027,
			caption: 'Bike shop detail',
			filename: '2024-05-12-180010.jpg'
		},
		{
			image: sp28,
			caption: 'Another bike shop on the outskirts of Le&oacute;n',
			filename: '2024-05-12-180351.jpg'
		},
		{
			image: sp29,
			caption:
				'Le&oacute;n, with the camino route marked in shells, and the cathedral in the background',
			filename: '2024-05-14-121055.jpg'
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
