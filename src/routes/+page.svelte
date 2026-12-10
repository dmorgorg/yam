<script>
	import HomeIcon from '$lib/components/HomeIcon.svelte';
	import Spacer from '$lib/components/Spacer.svelte';
	import favicon from '$lib/assets/camera.png';
	import homeBird from '$lib/images/birds/2026/07/2026-07-31-182041-PR.jpg?enhanced';
	import homeJeannette from '$lib/images/jeannette/1960.jpg?enhanced';
	import homeBirdList from '$lib/images/birds/2026/09/2026-09-12-183312-1-PR.jpg?enhanced';
	import '$lib/styling/app.css';
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- <div class="outer"> -->
<div class="container">
	<header class="top-matter">
		<HomeIcon fontSize="3vw" />
		<!-- <div class="bird-type">Birds...</div> -->
		<!-- <Spacer fontSize="clamp(10px, 1.75vw, 20px)" /> -->
	</header>
	<div class="wrapper">
		<div class="home-page-links-container">
			<a href="/birds">
				<div class="photo-link">
					<enhanced:img src={homeBird} alt="cedar waxwing" />
					Birds...
				</div>
			</a>

			<a href="/jeannette">
				<div class="photo-link">
					<enhanced:img src={homeJeannette} alt="jeannette in berne" />
					Jeannette Elisabeth Morgan (n&eacute;e&nbsp;Blanc) 14th&nbsp;July,&nbsp;1932 &ndash; 13th&nbsp;November,&nbsp;2024
				</div>
			</a>

			<a href="/birdlist">
				<div class="photo-link">
					<!-- <div class="w-50"> -->
					<enhanced:img src={homeBirdList} alt="partial bird list" />
					My Bird List
					<!-- </div> -->
				</div>
			</a>

			<a href="/wallArt">
				<div class="photo-link">
					<enhanced:img src={homeBirdList} alt="partial bird list" />
					Wall Art
				</div>
			</a>
			<a href="/2024SpainAndPortugal">
				<div class="photo-link">
					<enhanced:img src={homeBirdList} alt="partial bird list" />
					2024 Spain and Portugal
				</div>
			</a>
		</div>
	</div>
</div>

<!-- </div> -->

<style>
	/* .outer {
		background: white;
		height: 100%;
		margin: 0;
		padding: 0;
	} */

	/* header {
	} */

	.container {
		display: flex;
		flex-direction: column;
		height: 100vh;
		overflow-y: scroll;
	}

	.wrapper {
		flex: 1;
		display: flex;
		flex-direction: column;
	}

	.home-page-links-container {
		align-items: center;
		display: flex;
		flex-wrap: wrap;
		gap: 2em;
		justify-content: space-evenly;
		width: 90%;
		margin-inline: auto;
		margin-bottom: 2em;

		a:link,
		a:visited,
		a:active {
			text-decoration: none;
			color: inherit;
		}

		.photo-link {
			font-family: 'text';
			text-align: center;
			width: 25vw;
		}
	}

	enhanced\:img {
		box-shadow: 2px 2px 15px 5px #999;
		height: auto;
		width: 100%;
		border: 2px solid black;
	}
</style>
