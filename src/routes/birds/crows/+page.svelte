<script module>
	// crows, jays and magpies
	import c01 from '$lib/images/birds/2026/09/2026-09-02-173122-PR.jpg?enhanced';
	import c02 from '$lib/images/birds/2026/10/2026-10-24-162900.jpg?enhanced';
	import c03 from '$lib/images/birds/2026/10/2026-10-24-163301.jpg?enhanced';
	import c04 from '$lib/images/birds/2026/12/2026-12-01-152327.jpg?enhanced';

	export const imagesArray = [
		[
			{
				image: c01,
				caption: '<strong>Black-billed Magpie</strong>. <br/>Three Hills, Alberta. September 2026'
			}
		],
		[
			{
				image: c04,
				caption: '<strong>Blue Jay</strong>. <br/>The Weaselhead, Calgary, Alberta. December 2026'
			}
		],
		[
			{
				image: c02,
				caption: 'A <strong>Common Raven</strong>. <br/>Newell County, Alberta. October 2026'
			},
			{
				image: c03,
				caption: '<strong>Common Ravens</strong>. <br/>Newell County, Alberta. October 2026'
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

	let title = 'Crows, Jays and Magpies';
	let hIndex = $state(0);
	let vIndex = $state(0);
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title} ({count.crows})</div>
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
