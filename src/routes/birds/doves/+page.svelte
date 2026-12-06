<script module>
	// doves
	import d01 from '$lib/images/birds/2026/10/2026-10-08-155338.jpg?enhanced';
	import d02 from '$lib/images/birds/2026/10/2026-10-08-155355.jpg?enhanced';
	import d03 from '$lib/images/birds/2026/10/2026-10-09-085456.jpg?enhanced';
	import d04 from '$lib/images/birds/2026/10/2026-10-09-085154.jpg?enhanced';
	import d05 from '$lib/images/birds/2026/11/2026-11-13-164246.jpg?enhanced';
	import d06 from '$lib/images/birds/2026/11/2026-11-13-164256.jpg?enhanced';
	import d07 from '$lib/images/birds/2026/11/2026-11-13-165408.jpg?enhanced';

	export const imagesArray = [
		[
			{
				image: d01,
				caption:
					'<strong>Mourning Dove</strong>. <br/>Kinbrook Island Provincial Park, Alberta. October 2026'
			},
			{
				image: d02,
				caption:
					'<strong>Mourning Dove</strong>. <br/>Kinbrook Island Provincial Park, Alberta. October 2026'
			},
			{
				image: d03,
				caption:
					'<strong>Mourning Dove</strong>. <br/>Kinbrook Island Provincial Park, Alberta. October 2026'
			},
			{
				image: d03,
				caption:
					'<strong>Mourning Dove</strong>. <br/>Kinbrook Island Provincial Park, Alberta. October 2026'
			}
		],
		[
			{
				image: d05,
				caption: '<strong>Rock Pigeon</strong>. <br/>Carburn Park, Calgary, Alberta. November 2026'
			},
			{
				image: d06,
				caption: '<strong>Rock Pigeon</strong>. <br/>Carburn Park, Calgary, Alberta. November 2026'
			},
			{
				image: d07,
				caption: '<strong>Rock Pigeons</strong>. <br/>Carburn Park, Calgary, Alberta. November 2026'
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

	let title = 'Doves and Pigeons';
	let hIndex = $state(0);
	let vIndex = $state(0);
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title} ({count.doves})</div>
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
