# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
npx sv@0.17.0 create --template minimal --no-types --add prettier sveltekit-adapter="adapter:static" --install npm yam
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Image modal

Use `ImageModal` with an array of objects whose `image` properties are imported
with `?enhanced`. An optional `filename` is shown beneath the image counter.
Bind the component and call `open(index)` from a thumbnail:

```svelte
<script>
	import ImageModal from '$lib/components/ImageModal.svelte';
	import photo from '$lib/images/birds/2026/08/2026-08-06-165118-PR.jpg?enhanced';

	let imageModal = $state();
	let title = 'American Avocet';
	let imagesArray = [{ image: photo, filename: '2026-08-06-165118-PR.jpg' }];
</script>

{#each imagesArray as item, index}
	<button aria-label="Enlarge photograph {index + 1}" onclick={() => imageModal.open(index)}>
		<enhanced:img src={item.image} alt="" />
	</button>
{/each}

<ImageModal bind:this={imageModal} {imagesArray} {title} />
```

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.
