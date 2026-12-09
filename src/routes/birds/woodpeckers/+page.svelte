<script module>
	// woodpeckers
	import w01 from '$lib/images/birds/2026/04/2026-04-07-134657.jpg?enhanced';
	import w02 from '$lib/images/birds/2026/07/2026-07-09-181354-PR.jpg?enhanced';
	import w03 from '$lib/images/birds/2026/07/2026-07-09-181359-PR.jpg?enhanced';
	import w04 from '$lib/images/birds/2026/07/2026-07-09-181437-PR.jpg?enhanced';
	import w05 from '$lib/images/birds/2026/08/2026-08-12-175455-PR.jpg?enhanced';
	import w06 from '$lib/images/birds/2026/08/2026-08-12-175455-PR.jpg?enhanced';
	import w07 from '$lib/images/birds/2026/09/2026-09-18-130242.jpg?enhanced';
	import w08 from '$lib/images/birds/2026/11/2026-11-12-163719.jpg?enhanced';
	import w09 from '$lib/images/birds/2026/12/2026-12-05-165501-2.jpg?enhanced';
	import w10 from '$lib/images/birds/2026/12/2026-12-05-165622.jpg?enhanced';
	import w11 from '$lib/images/birds/2026/12/2026-12-05-165638.jpg?enhanced';
	import w12 from '$lib/images/birds/2026/12/2026-12-05-165642.jpg?enhanced';
	import w13 from '$lib/images/birds/2026/11/2026-11-14-144317.jpg?enhanced';

	export const imagesArray = [
		[
			{
				image: w08,
				caption:
					'<strong>Downy Woodpecker</strong>. <br/>Carburn Park, Calgary, Alberta. November, 2026'
			},
			{
				image: w13,
				caption:
					'<strong>Downy Woodpecker</strong>. <br/>Carburn Park, Calgary, Alberta. November, 2026'
			}
		],
		[
			{
				image: w02,
				caption: '<strong>Northern Flicker</strong>. <br/>Calgary, Alberta. July, 2026'
			},
			{
				image: w03,
				caption: '<strong>Northern Flicker</strong>. <br/>Calgary, Alberta. July, 2026'
			},
			{
				image: w04,
				caption: '<strong>Northern Flicker</strong>. <br/>Calgary, Alberta. July, 2026'
			},
			{
				image: w05,
				caption: '<strong>Northern Flicker</strong>. <br/>Pearce Estate Park, Calgary. August, 2026'
			},
			{
				image: w01,
				caption:
					"<strong>Northern Flicker</strong>. <br/>This guy would advertise his presence to the neighbourhood by 'pecking' rapidly on the vent. What female could resist?<br/>Calgary, Alberta. April, 2026"
			}
		],
		[
			{
				image: w10,
				caption:
					'<strong>Pileated Woodpecker</strong>. <br/>Griffith Woods Park, Calgary, Alberta. December, 2026'
			},
			{
				image: w09,
				caption:
					'<strong>Pileated Woodpecker</strong>. <br/>Griffith Woods Park, Calgary, Alberta. December, 2026'
			},

			{
				image: w11,
				caption:
					'<strong>Pileated Woodpecker</strong>. <br/>Griffith Woods Park, Calgary, Alberta. December, 2026'
			},
			{
				image: w12,
				caption:
					'<strong>Pileated Woodpecker</strong>. <br/>Griffith Woods Park, Calgary, Alberta. December, 2026'
			}
		],
		[
			{
				image: w07,
				caption:
					'<strong>Yellow-bellied Sapsucker</strong>. <br/>Alix Lake, Lacombe County, Alberta. September, 2026'
			}
		]
	];
</script>

<script>
	import AlbumSlider3 from '$lib/components/AlbumSlider3.svelte';
	import NavigationController from '$lib/components/NavigationController.svelte';
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import BirdsDropDown from '$lib/components/BirdsDropDown.svelte';
	import { count } from '$lib/data/counts.svelte.js';

	let title = 'Woodpeckers';
	let hIndex = $state(0);
	let vIndex = $state(0);
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title} ({count.woodpeckers})</div>
		<Spacer fontSize="clamp(10px, 1.75vw, 20px)" />
		<BirdsDropDown />
	</div>

	<div class="slider-container"><AlbumSlider3 bind:hIndex bind:vIndex {imagesArray} /></div>
</div>

<div class="nav-controller">
	<NavigationController bind:hIndex bind:vIndex {imagesArray} />
</div>

<style>
	.container {
		height: 100vh;
		overflow: hidden;
	}
	.slider-container {
		overflow-y: visible;

		margin-bottom: 2em;
		padding-bottom: 5em;
	}
	.top-matter {
		display: flex;
		font-family: cordelius;
		font-size: 175%;
		font-weight: bold;
		height: 2em;
		justify-content: space-between;
		min-height: 2rem;
		padding: 0.25em;
		text-align: left;
	}
	.nav-controller {
		position: absolute;
		bottom: 0em;
		right: 0.75em;
	}
	.bird-type {
		font-size: clamp(12px, 2vw, 20px);
		margin-top: 0.25em;
		text-decoration: underline;
	}
</style>
