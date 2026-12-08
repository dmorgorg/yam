<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import '$lib/styling/app.css';

	let title = 'My Bird List';
</script>

<div class="container bird-list">
	<div class="top-matter">
		<HomeIcon fontSize="clamp(10px, 1.75vw, 20px)" linked="true" />
		<div class="bird-type">{title}</div>
		<Spacer fontSize="clamp(10px, 1.75vw, 20px)" />
	</div>
	<main>
		<div class="lists">
			<section class="alpha">
				<ol>
					<li><a href="./birdlist/americanAvocet">American Avocet</a></li>
					<li><a href="./birdlist/americanCoot">American Coot</a></li>
					<li><a href="./birdlist/americanGoldfinch">American Goldfinch</a></li>
					<li>American Pipit</li>
					<li>American Robin</li>
					<li>American White Pelican</li>
					<li>American Wigeon</li>
					<li>Baird's Sandpiper</li>
					<li>Bald Eagle</li>
					<li>Barrow's Goldeneye</li>
					<li>Black-Bellied Plover</li>
					<li>Black-Billed Magpie</li>
					<li>Black-Capped Chickadee</li>
					<li><a href="/birdlist/blackNeckedStilt">Black-Necked Stilt</a></li>
					<li>Blue Jay</li>
					<li>Blue-Winged Teal</li>
					<li>Bonaparte's Gull</li>
					<li>Boreal Chickadee</li>
					<li>Bufflehead</li>
					<li>Canada Goose</li>
					<li>Canvasback</li>
					<li>Caspian Tern</li>
					<li>Cedar Waxwing</li>
					<li>Common Goldeneye</li>
					<li>Common Grackle</li>
					<li>Common Loon</li>
					<li>Common Merganser</li>
					<li>Common Raven</li>
					<li>Cinnamon Teal</li>
					<li>Dark-Eyed Junco</li>
					<li>Double-Crested Cormorant</li>
					<li>Downy Woodpecker</li>
					<li>Eared Grebe</li>
					<li>Eastern Kingbird</li>
					<li>European Starling</li>
					<li>Franklin's Gull</li>
					<li>Gadwall</li>
					<li>Great Blue Heron</li>
					<li>Greater White-Fronted Goose</li>
					<li>Greater Horned Owl</li>
					<li>Greater Yellowlegs</li>
					<li>Green-Winged Teal</li>
					<li>Hooded Merganser</li>
					<li>Horned Grebe</li>
					<li>Horned Lark</li>
					<li>Killdeer</li>
					<li>Least Sandpiper</li>
					<li>Lesser Scaup</li>
					<li>Lesser Yellowlegs</li>
					<li>Long-Billed Dowitcher</li>
					<li>Mallard</li>
					<li>Mountain Bluebird</li>
					<li>Mountain Chickadee</li>
					<li>Mourning Dove</li>
					<li>Northern Flicker</li>
					<li>Northern Harrier</li>
					<li>Northern Pintail</li>
					<li>Northern Shoveler</li>
					<li>Northern Shrike</li>
					<li>Osprey</li>
					<li>Pied-Billed Grebe</li>
					<li>Pileated Woodpecker</li>
					<li>Red-Breasted Merganser</li>
					<li>Red-Breasted Nuthatch</li>
					<li>Red-Necked Grebe</li>
					<li>Red-Winged Blackbird</li>
					<li>Redhead</li>
					<li><a href="/birdlist/redpoll">Redpoll</a></li>
					<li>Ring-Billed Gull</li>
					<li>Ring-Necked Duck</li>
					<li>Rock Pigeon</li>
					<li>Rough-Legged Hawk</li>
					<li>Ruddy Duck</li>
					<li>Sabine's Gull</li>
					<li>Sandhill Crane</li>
					<li>Savannah Sparrow</li>
					<li>Snow Goose</li>
					<li>Solitary Sandpiper</li>
					<li>Spotted Sandpiper</li>
					<li>Swainson's Hawk</li>
					<li>Trumpeter Swan</li>
					<li>Tundra Swan</li>
					<li>Western Grebe</li>
					<li>Western Kingbird</li>
					<li>Western Meadowlark</li>
					<li>White-Breasted Nuthatch</li>
					<li>White-Crowned Sparrow</li>
					<li>White-Faced Ibis</li>
					<li>White-Throated Sparrow</li>
					<li>Whooping Crane</li>
					<li>Willet</li>
					<li>Wilson's Phalarope</li>
					<li>Wood Duck</li>
					<li>Yellow-Bellied Sapsucker</li>
					<li>Yellow-Headed Blackbird</li>
					<li>Yellow-Rumped Warbler</li>
				</ol>
			</section>
			<section class="spec">
				<ol>
					<li><a href="./birdlist/americanAvocet">Avocet, American</a></li>
					<li>Blackbird, Red-Winged</li>
					<li>Blackbird, Yellow-Headed</li>
					<li>Bluebird, Mountain</li>
					<li>Bufflehead</li>
					<li>Canvasback</li>
					<li>Chickadee, Black-Capped</li>
					<li>Chickadee, Boreal</li>
					<li>Chickadee, Mountain</li>
					<li><a href="./birdlist/americanCoot">Coot, American</a></li>
					<li>Cormorant, Double-Crested</li>
					<li>Crane, Sandhill</li>
					<li>Crane, Whooping</li>
					<li>Dove, Mourning</li>
					<li>Dowitcher, Long-Billed</li>
					<li>Duck, Ring-necked</li>
					<li>Duck, Ruddy</li>
					<li>Duck, Wood</li>
					<li>Eagle, Bald</li>
					<li>Flicker, Northern</li>
					<li>Gadwall</li>
					<li>Goldeneye, Barrow's</li>
					<li>Goldeneye, Common</li>
					<li><a href="./birdlist/americanGoldfinch">Goldfinch, American</a></li>
					<li>Goose, Canada</li>
					<li>Goose, Greater White-Fronted</li>
					<li>Goose, Snow</li>
					<li>Grackle, Common</li>
					<li>Grebe, Eared</li>
					<li>Grebe, Horned</li>
					<li>Grebe, Pied-Billed</li>
					<li>Grebe, Red-Necked</li>
					<li>Grebe, Western</li>
					<li>Gull, Bonaparte's</li>
					<li>Gull, Franklin's</li>
					<li>Gull, Ring-Billed</li>
					<li>Gull, Sabine's</li>
					<li>Harrier, Northern</li>
					<li>Hawk, Rough-Legged</li>
					<li>Hawk, Swainson's</li>
					<li>Heron, Great Blue</li>
					<li>Ibis, White-Faced</li>
					<li>Jay, Blue</li>
					<li>Junco, Dark-Eyed</li>
					<li>Killdeer</li>
					<li>Kingbird, Eastern</li>
					<li>Kingbird, Western</li>
					<li>Lark, Horned</li>
					<li>Loon, Common</li>
					<li>Magpie, Black-Billed</li>
					<li>Mallard</li>
					<li>Meadowlark, Western</li>
					<li>Merganser, Common</li>
					<li>Merganser, Hooded</li>
					<li>Merganser, Red-Breasted</li>
					<li>Nuthatch, Red-Breasted</li>
					<li>Nuthatch, White-Breasted</li>
					<li>Osprey</li>
					<li>Owl, Great Horned</li>
					<li>Pelican, American White</li>
					<li>Phalarope, Wilson's</li>
					<li>Pigeon, Rock</li>
					<li>Pintail, Northern</li>
					<li>Pipit, American</li>
					<li>Plover, Black-Bellied</li>
					<li>Raven, Common</li>
					<li>Redhead</li>
					<li><a href="/birdlist/redpoll">Redpoll</a></li>
					<li>Robin, American</li>
					<li>Sandpiper, Baird's</li>
					<li>Sandpiper, Least</li>
					<li>Sandpiper, Solitary</li>
					<li>Sandpiper, Spotted</li>
					<li>Sapsucker, Yellow-Bellied</li>
					<li>Scaup, Lesser</li>
					<li>Shoveler, Northern</li>
					<li>Shrike, Northern</li>
					<li>Sparrow, Savannah</li>
					<li>Sparrow, White-Crowned</li>
					<li>Sparrow, White-Throated</li>
					<li>Starling, European</li>
					<li><a href="/birdlist/blackNeckedStilt">Stilt, Black-Necked</a></li>
					<li>Swan, Trumpeter</li>
					<li>Swan, Tundra</li>
					<li>Teal, Blue-Winged</li>
					<li>Teal, Cinnamon</li>
					<li>Teal, Green-Winged</li>
					<li>Tern, Caspian</li>
					<li>Warbler, Yellow-Rumped</li>
					<li>Waxwing, Cedar</li>
					<li>Wigeon, American</li>
					<li>Willet</li>
					<li>Woodpecker, Downy</li>
					<li>Woodpecker, Pileated</li>
					<li>Yellowlegs, Greater</li>
					<li>Yellowlegs, Lesser</li>
				</ol>
			</section>
		</div>
	</main>
</div>

<style>
	/* .container {
		display: flex;
		flex-direction: column;
		font-family: Verdana, Geneva, Tahoma, sans-serif;
		font-family: text;
		height: 100dvh;
		overflow: hidden;
	} */
	.top-matter {
		display: flex;
		flex-shrink: 0;
		font-family: cordelius;
		font-size: 125%;
		font-weight: bold;
		height: 3em;
		justify-content: space-between;
		min-height: 2rem;
		padding: 0.25em;
		text-align: left;
		/* .bird-type {
			padding-top: 1em;
		} */
	}
	main {
		flex: 1;
		min-height: 0;
		overflow-y: auto;
	}
	.lists {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-evenly;
	}
</style>
