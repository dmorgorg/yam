<script module>
	// grebes
	import nh01 from '$lib/images/birds/2026/12/2026-12-05-160556-5.jpg?enhanced';
	import nh02 from '$lib/images/birds/2026/12/2026-12-05-160557-2.jpg?enhanced';
	import nh03 from '$lib/images/birds/2026/12/2026-12-05-155839.jpg?enhanced';
	import nh04 from '$lib/images/birds/2026/12/2026-12-05-155922-1.jpg?enhanced';
	import nh05 from '$lib/images/birds/2026/11/2026-11-13-162227.jpg?enhanced';
	import nh06 from '$lib/images/birds/2026/11/2026-11-13-162230.jpg?enhanced';
	import nh07 from '$lib/images/birds/2026/11/2026-11-13-162308.jpg?enhanced';

	export const imagesArray = [
		[
			{
				image: nh01,
				caption:
					'<strong>Red-breasted Nuthatch</strong><br/>Griffith Woods Park, Calgary. December, 2026'
			},
			{
				image: nh02,
				caption:
					'<strong>Red-breasted Nuthatch</strong> carrying seed in its beak (which is dark)<br/>Griffith Woods Park, Calgary. December, 2026'
			}
		],
		[
			{
				image: nh05,
				caption:
					'<strong>White-breasted Nuthatch</strong><br/>Carburn Park, Calgary. November, 2026'
			},
			{
				image: nh06,
				caption:
					'<strong>White-breasted Nuthatch</strong><br/>Carburn Park, Calgary. November, 2026'
			},
			{
				image: nh07,
				caption:
					'<strong>White-breasted Nuthatch</strong><br/>Carburn Park, Calgary. November, 2026'
			},
			{
				image: nh03,
				caption:
					'<strong>White-breasted Nuthatch</strong><br/>Griffith Woods Park, Calgary. December, 2026'
			},
			{
				image: nh04,
				caption:
					'<strong>White-breasted Nuthatch</strong><br/>Griffith Woods Park, Calgary. December, 2026'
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

	let title = 'Nuthatches';
	let hIndex = $state(0);
	let vIndex = $state(0);
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title} ({count.osprey})</div>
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
