<script module>
	// eagles, hawks
	import h01 from '$lib/images/birds/2026/08/2026-08-15-172737-PR.jpg?enhanced';
	import h02 from '$lib/images/birds/2026/08/2026-08-15-172735-PR.jpg?enhanced';
	import h03 from '$lib/images/birds/2026/09/2026-09-01-185818-PR.jpg?enhanced';
	import h04 from '$lib/images/birds/2026/09/2026-09-02-160536-PR.jpg?enhanced';
	import h05 from '$lib/images/birds/2026/09/2026-09-02-162134-PR.jpg?enhanced';
	import h06 from '$lib/images/birds/2026/10/2026-10-04-143712.jpg?enhanced';
	import h07 from '$lib/images/birds/2026/10/2026-10-04-143719.jpg?enhanced';
	import h08 from '$lib/images/birds/2026/10/2026-10-05-153425.jpg?enhanced';
	import h09 from '$lib/images/birds/2026/10/2026-10-28-154632.jpg?enhanced';
	import h10 from '$lib/images/birds/2026/11/2026-11-04-165841.jpg?enhanced';

	export const imagesArray = [
		// BALD EAGLE
		[
			{
				image: h06,
				caption: '<strong>Bald Eagle</strong>. <br/>Newell County, Alberta. August, 2026.'
			},
			{
				image: h07,
				caption: '<strong>Bald Eagle</strong>. <br/>Newell County, Alberta. August, 2026.'
			}
		],
		// NORTHERN HARRIER
		[
			{
				image: h08,
				caption: '<strong>Northern Harrier</strong>. <br/>Newell County, Alberta. October, 2026.'
			}
		],
		// ROUGH-LEGGED HAWK
		[
			{
				image: h09,
				caption:
					'<strong>Rough-Legged Hawk</strong>. <br/>Kitsim Reservoir, Newell County, Alberta. October, 2026.'
			},
			{
				image: h10,
				caption: '<strong>Rough-Legged Hawk</strong>. <br/>Cypress County, Alberta. November, 2026.'
			}
		],
		// SWAINSON'S HAWK
		[
			{
				image: h01,
				caption: "<strong>Swainson's Hawk</strong>. <br/>nr Namaka Lake, Alberta. August, 2026."
			},
			{
				image: h02,
				caption: "<strong>Swainson's Hawk</strong>. <br/>nr Namaka Lake, Alberta. August, 2026."
			},
			{
				image: h03,
				caption: "<strong>Swainson's Hawk</strong>. <br/>Central Alberta. September, 2026."
			},
			{
				image: h04,
				caption: "<strong>Swainson's Hawk</strong>. <br/>Central Alberta. September, 2026."
			},
			{
				image: h05,
				caption: "<strong>Swainson's Hawk</strong>. <br/>Central Alberta. September, 2026."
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

	let title = 'Eagles and Hawks';
	let hIndex = $state(0);
	let vIndex = $state(0);
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title} ({count.eagles})</div>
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
