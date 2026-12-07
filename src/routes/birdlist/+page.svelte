<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'My List';
</script>

<div class="container">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="title">{title}</div>
		<Spacer fontSize="clamp(10px, 1.75vw, 20px)" />
	</div>
	<main>
		<section class="alpha">
			<ol>
				<li>American Coot</li>
				<li>Black-Billed Magpie</li>
				<li>Black-Capped Chickadee</li>
				<li>Blue Jay</li>
				<li>Boreal Chickadee</li>
				<li>Common Grackle</li>
				<li>Common Grackle</li>
				<li>Common Raven</li>
				<li>Double-Crested Cormorant</li>
				<li>Mountain Chickadee</li>
				<li>Mourning Dove</li>
				<li>Rock Pigeon</li>
				<li>Sandhill Crane</li>
				<li>Western Meadowlark</li>
				<li>Whooping Crane</li>
				<li>Yellow-Headed Blackbird</li>
			</ol>
		</section>
		<section class="spec">
			<ol>
				<li>Blackbird, Red-ginged</li>
				<li>Blackbird, Yellow-Headed</li>
				<li>Chickadee, Black-Capped</li>
				<li>Chickadee, Boreal</li>
				<li>Chickadee, Mountain</li>
				<li>Coot, American</li>
				<li>Cormorant, Double-Crested</li>
				<li>Crane, Sandhill</li>
				<li>Crane, Whooping</li>
				<li>Dove, Mourning</li>
				<li>Grackle, Common</li>
				<li>Jay, Blue</li>
				<li>Magpie, Black-Billed</li>
				<li>Meadowlark, Western</li>
				<li>Pigeon, Rock</li>
				<li>Raven, Common</li>
			</ol>
		</section>
	</main>
</div>

<style>
	.container {
		height: 100vh;
		overflow: hidden;
		background: yellow;
	}
	.top-matter {
		display: flex;
		font-family: cordelius;
		font-size: 125%;
		font-weight: bold;
		height: 3em;
		justify-content: space-between;
		min-height: 2rem;
		padding: 0.25em;
		text-align: left;
		.title {
			padding-top: 1em;
		}
	}
	main {
		border: 1px solid black;
		display: flex;
		flex-wrap: wrap;
		justify-content: space-evenly;
	}
</style>
