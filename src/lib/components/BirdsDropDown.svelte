<script>
	import { slide } from 'svelte/transition';
	import { count } from '$lib/data/counts.svelte.js';
	let displayContent = $state(false);
	let borderColor = $state('red');
	let titleElement = $state();
	let listElement = $state();
	function toggleDisplay() {
		displayContent = !displayContent;
		borderColor = displayContent ? 'red' : 'blue';
	}

	function closeOnClick(event) {
		if (displayContent && !event.composedPath().includes(titleElement)) {
			displayContent = false;
		}
	}

	$effect(() => {
		if (!displayContent) return;

		function preventBackgroundScroll(event) {
			if (!event.composedPath().includes(listElement)) event.preventDefault();
		}

		window.addEventListener('wheel', preventBackgroundScroll, { passive: false });
		window.addEventListener('touchmove', preventBackgroundScroll, { passive: false });

		const previousStyles = [document.documentElement.style, document.body.style].map((style) => {
			const overflow = style.getPropertyValue('overflow-y');
			const priority = style.getPropertyPriority('overflow-y');
			style.setProperty('overflow-y', 'hidden');
			return { style, overflow, priority };
		});

		return () => {
			window.removeEventListener('wheel', preventBackgroundScroll);
			window.removeEventListener('touchmove', preventBackgroundScroll);
			for (const { style, overflow, priority } of previousStyles) {
				if (overflow) {
					style.setProperty('overflow-y', overflow, priority);
				} else {
					style.removeProperty('overflow-y');
				}
			}
		};
	});
</script>

<svelte:window onclick={closeOnClick} />

<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- svelte-ignore a11y_click_events_have_key_events -->
<div class="dropDown cordelius" class:open={displayContent}>
	<div class="title" bind:this={titleElement} onclick={toggleDisplay}>
		<span>
			{@html displayContent ? '&#9650;' : '&#9660;'}
		</span>
		Species:&nbsp; &nbsp;
	</div>
	{#if displayContent}
		<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
		<ul
			class="list"
			bind:this={listElement}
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
		position: fixed;
		font-size: clamp(12px, 1.25vw, 20px);
		padding: 0;
		right: 0;
		border-bottom-left-radius: 0.75vw;
		border-top-left-radius: 0.5vw;
		text-align: right;

		z-index: 10;
		border: 1px solid transparent;
		background-color: transparent;
		transition:
			background-color 1s,
			border-color 1s;
		width: 16em;
		// max-height: calc(100vh - 2.75em);
	}

	.dropDown.open {
		border-color: black;
		background-color: #eee;
	}

	.title {
		cursor: pointer;
		font-family: cordelius;
		font-size: 125%;
		text-decoration: none;
	}

	.list {
		// background: white;
		// background: yellow;
		border-bottom-left-radius: 0.75vw;
		list-style-type: none;
		margin: 0;

		max-height: calc(100vh - 2.75em);
		max-height: calc(100dvh - 2.75em);
		overflow-y: auto;
		// overscroll-behavior-y: contain;
		padding-block: 0.5em;
		padding-inline: 1em;
		scrollbar-color: #888 transparent;
		scrollbar-gutter: stable;
		text-align: right;

		&::-webkit-scrollbar-track {
			background-color: transparent;
		}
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
