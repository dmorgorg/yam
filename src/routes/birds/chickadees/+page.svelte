<script module>
	// american coot
	import ch01 from '$lib/images/birds/2026/09/2026-09-20-153858.jpg?enhanced';
	import ch02 from '$lib/images/birds/2026/09/2026-09-20-153938.jpg?enhanced';
	import ch03 from '$lib/images/birds/2026/12/2026-12-01-152550.jpg?enhanced';
	import ch04 from '$lib/images/birds/2026/12/2026-12-01-152525.jpg?enhanced';
	import ch05 from '$lib/images/birds/2026/12/2026-12-01-152526.jpg?enhanced';
	import ch06 from '$lib/images/birds/2026/12/2026-12-05-160541.jpg?enhanced';

	export const imagesArray = [
		[
			{
				image: ch02,
				caption:
					' <strong>Black-capped Chickadee</strong>. <br/>Telford Lake, Leduc County, Alberta. September, 2026'
			},
			{
				image: ch01,
				caption:
					' <strong>Black-capped Chickadee</strong>. <br/>Telford Lake, Leduc County, Alberta. September, 2026'
			},
			{
				image: ch03,
				caption:
					' <strong>Black-capped Chickadee</strong>. <br/>The Weaselhead, Calgary, Alberta. December, 2026'
			}
		],
		[
			{
				image: ch06,
				caption:
					' <strong>Boreal Chickadee</strong>. <br/>Griffith Woods Park, Calgary, Alberta. December, 2026'
			}
		],
		[
			{
				image: ch04,
				caption:
					' <strong>Mountain Chickadee</strong>. <br/>The Weaselhead, Calgary, Alberta. December, 2026'
			},
			{
				image: ch05,
				caption:
					' <strong>Mountain Chickadee</strong>. <br/>The Weaselhead, Calgary, Alberta. December, 2026'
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

	let title = 'Chickadees';
	let hIndex = $state(0);
	let vIndex = $state(0);
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title} ({count.chickadees})</div>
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
