<script>
	import { fade, fly, scale } from 'svelte/transition';
	import '$lib/styling/fonts.css';

	let { imagesArray, title } = $props();
	let selectedIndex = $state(-1);
	let previewVisible = $state(false);
	let slideDirection = $state(0);
	let dialog;
	let previousButton = $state();
	let nextButton = $state();
	const slideDistance = 110;

	export function open(index) {
		if (!Number.isInteger(index) || index < 0 || index >= imagesArray.length) {
			throw new RangeError(`Invalid image index: ${index}`);
		}

		selectedIndex = index;
		slideDirection = 0;
		previewVisible = true;
		dialog.showModal();
	}

	function changeImage(direction) {
		slideDirection = direction;
		selectedIndex = (selectedIndex + direction + imagesArray.length) % imagesArray.length;
	}

	function handleKeydown(event) {
		if (
			!previewVisible ||
			imagesArray.length <= 1 ||
			event.altKey ||
			event.ctrlKey ||
			event.metaKey
		)
			return;

		if (event.key === 'ArrowLeft' || event.key === 'ArrowRight') {
			event.preventDefault();
			const direction = event.key === 'ArrowLeft' ? -1 : 1;
			(direction === -1 ? previousButton : nextButton).focus({ preventScroll: true });
			changeImage(direction);
		}
	}
</script>

<dialog
	bind:this={dialog}
	onkeydown={handleKeydown}
	onclose={() => {
		selectedIndex = -1;
		previewVisible = false;
	}}
	oncancel={(event) => {
		event.preventDefault();
		previewVisible = false;
	}}
	aria-label="Enlarged photograph of {title}"
>
	{#if previewVisible}
		<div class="controls" transition:fade={{ duration: 600 }}>
			<button class="close" aria-label="Close photograph" onclick={() => (previewVisible = false)}
				>×</button
			>
			{#if imagesArray.length > 1}
				<button
					class="arrow previous"
					bind:this={previousButton}
					aria-label="Previous photograph"
					onclick={() => changeImage(-1)}>‹</button
				>
				<button
					class="arrow next"
					bind:this={nextButton}
					aria-label="Next photograph"
					onclick={() => changeImage(1)}>›</button
				>
			{/if}
		</div>
		<div
			class="preview-container"
			style:--max-image-width="{(80 * imagesArray[selectedIndex].image.img.w) /
				imagesArray[selectedIndex].image.img.h}dvh"
			onoutroend={() => dialog.close()}
			transition:scale={{ start: 0.8, duration: 600 }}
		>
			<div
				class="preview-stack"
				style:aspect-ratio="{imagesArray[selectedIndex].image.img.w} / {imagesArray[selectedIndex]
					.image.img.h}"
			>
				{#each imagesArray as img, index}
					{#if selectedIndex === index}
						<button
							class="preview"
							aria-label="Close photograph"
							onclick={() => (previewVisible = false)}
							in:fly={{ x: `${slideDirection * slideDistance}%`, opacity: 1, duration: 1000 }}
							out:fly={{ x: `${-slideDirection * slideDistance}%`, opacity: 1, duration: 1000 }}
						>
							<enhanced:img src={img.image} sizes="90vw" alt={title} />
						</button>
					{/if}
				{/each}
			</div>
			<div class="image-count" aria-live="polite" aria-atomic="true">
				<p class="caption">{imagesArray[selectedIndex].caption}</p>
				<span class="title">({selectedIndex + 1}/{imagesArray.length}) {title}</span>
				{#if imagesArray[selectedIndex].filename}
					<span class="filename">({imagesArray[selectedIndex].filename})</span>
				{/if}
			</div>
		</div>
	{/if}
</dialog>

<style>
	dialog {
		width: 90vw;
		max-width: 90vw;
		padding: 0;
		border: 0;
		background: transparent;
		text-align: center;
		overflow: visible;
	}

	dialog::backdrop {
		background: rgb(0 0 0 / 95%);
		background: black;
	}

	.controls {
		position: fixed;
		inset: 0;
		z-index: 1;
		pointer-events: none;
	}

	.close,
	.arrow {
		position: absolute;
		padding: 0.25em 0.5em;
		border: 0;
		background: #fff;
		color: #000;
		font-size: 1.5rem;
		line-height: 1;
		cursor: pointer;
		pointer-events: auto;
	}

	.close {
		top: 0.5em;
		right: 0.5em;
	}

	.arrow {
		top: 50%;
	}

	.previous {
		left: 0.5em;
		transform: translateY(-50%);
	}

	.next {
		right: 0.5em;
		transform: translateY(-50%);
	}

	.preview-container {
		position: relative;
		display: inline-block;
		width: min(90vw, var(--max-image-width));
		line-height: 0;
	}

	.preview-stack {
		display: grid;
		grid-template-rows: minmax(0, 1fr);
		overflow: hidden;
	}

	.image-count {
		margin-top: 0.5em;
		color: white;
		font-family: jost;
		/* font-weight: bold; */
		line-height: 1;
	}

	.filename {
		margin-top: 0.4em;
		line-height: 1.2;
		overflow-wrap: anywhere;
	}

	.preview {
		grid-area: 1 / 1;
		align-self: center;
		width: 100%;
		height: 100%;
		min-height: 0;
		padding: 0;
		border: 0;
		background: transparent;
		cursor: zoom-out;

		enhanced\:img {
			display: block;
			width: 100%;
			height: 100%;
			object-fit: contain;
			filter: drop-shadow(0 0 0.5em grey);
		}
	}
</style>
