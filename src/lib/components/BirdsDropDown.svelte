<script>
	import { slide } from 'svelte/transition';
	import { count } from '$lib/data/counts.svelte.js';
	let displayContent = $state(false);
	let borderColor = $state('red');
	function toggleDisplay() {
		displayContent = !displayContent;
		borderColor = displayContent ? 'red' : 'blue';
	}
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- svelte-ignore a11y_click_events_have_key_events -->
<div class="dropDown cordelius">
	<div class="title" onclick={toggleDisplay}>
		<span>
			{@html displayContent ? '&#9650;' : '&#9660;'}
		</span>
		Species:
	</div>
	{#if displayContent}
		<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
		<ul
			class="list"
			transition:slide={{ duration: 1000, axis: 'y' }}
			onclick={() => {
				displayContent = false;
			}}
		>
			<li>Alberta</li>
			<li>
				<a href="/birds/blackbirds">Blackbirds, etc. ({count.blackbirds})</a>
			</li>
			<li>
				<a href="/birds/chickadees">Chickadees ({count.chickadees})</a>
			</li>
			<li>
				<a href="/birds/coots">Coots ({count.coots})</a>
			</li>
			<li>
				<a href="/birds/cormorants">Cormorants ({count.cormorants})</a>
			</li>
			<li>
				<a href="/birds/doves">Doves and Pigeons ({count.doves})</a>
			</li>
			<li>
				<a href="/birds/ducks">Ducks and Geese ({count.ducks})</a>
			</li>
			<li>
				<a href="/birds/eagles">Eagles and Hawks ({count.eagles})</a>
			</li>

			<li>
				<a href="/birds/finches">Finches ({count.finches})</a>
			</li>
			<li>
				<a href="/birds/finches">Flycatchers ({count.flycatchers})</a>
			</li>

			<li>
				<a href="/birds/grebes">Grebes ({count.grebes})</a>
			</li>
			<li>
				<a href="/birds/gulls">Gulls and Terns ({count.gulls})</a>
			</li>
			<li>
				<a href="/birds/herons">Herons, Egrets and Bitterns ({count.herons})</a>
			</li>
			<li>
				<a href="/birds/ibises">Ibises ({count.ibises})</a>
			</li>

			<li>
				<a href="/birds/loons">Loons ({count.loons})</a>
			</li>
			<li>
				<a href="/birds/larks">Larks ({count.larks})</a>
			</li>
			<li>
				<a href="/birds/nuthatches">Nuthatches ({count.nuthatches})</a>
			</li>
			<li>
				<a href="/birds/osprey">Osprey ({count.osprey})</a>
			</li>
			<li>
				<a href="/birds/owls">Owls ({count.owls})</a>
			</li>

			<li>
				<a href="/birds/pelicans">Pelicans ({count.pelicans})</a>
			</li>
			<li>
				<a href="/birds/pipits">Pipits ({count.pipits})</a>
			</li>
			<li>
				<a href="/birds/plovers">Plovers ({count.plovers})</a>
			</li>

			<li>
				<a href="/birds/shrikes">Shrikes ({count.shrikes})</a>
			</li>
			<li>
				<a href="/birds/sandpipers">Sandpipers, etc. ({count.sandpipers})</a>
			</li>
			<li>
				<a href="/birds/sparrows">Sparrows ({count.sparrows})</a>
			</li>
			<li>
				<a href="/birds/starlings">Starlings ({count.starlings})</a>
			</li>
			<li>
				<a href="/birds/stilts">Stilts and Avocets ({count.stilts})</a>
			</li>
			<li>
				<a href="/birds/thrushes">Thrushes and friends ({count.thrushes})</a>
			</li>

			<li>
				<a href="/birds/warblers">Warblers ({count.warblers})</a>
			</li>
			<li>
				<a href="/birds/waxwings">Waxwings ({count.waxwings})</a>
			</li>
			<li>
				<a href="/birds/woodpeckers">Woodpeckers ({count.woodpeckers})</a>
			</li>
			<hr />
			<li>
				<a href="/birds/woodpeckers">India ({count.woodpeckers})</a>
			</li>
			<li>
				<a href="/birds/xSriLanka">Sri Lanka ({count.xSriLanka})</a>
			</li>
		</ul>
	{/if}
</div>

<style lang="scss">
	.cordelius {
		font-family: cordelius;
		font-weight: bold;
	}
	.dropDown {
		cursor: pointer;
		position: absolute;
		font-size: clamp(12px, 1.25vw, 20px);
		padding-inline: 0.5em;
		padding-block: 0.5em;
		padding-left: 0;
		right: 0.75em;
		border-bottom-left-radius: 0.5vw;
		text-align: right;
		background: white;
		z-index: 10;
	}

	.title {
		cursor: pointer;
		font-size: 125%;
	}

	.list {
		background: white;
		margin: 0;
		padding-block: 0.5em;
		padding-left: 1em;
		list-style-type: none;
		text-align: right;
	}
	li {
		margin-block: 0.5em;
	}
	a {
		&:visited,
		&:link,
		&:active {
			color: grey;
		}
	}
</style>
