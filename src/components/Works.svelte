<script>
	// Use world famous CSS grid layout?
	// TODO: Design the cards first?
	// Animate card in only when it scrolls into view
	// Grayscale the rest of the cards on hover
	// Scroll-snap on mobile
	// Add texture
	// Fade from a dark screen
	// TODO: Shadow from the left / right
	import Card from "$components/Card.svelte";

	export let type;
	export let data;
	// Number of leading cards visible on load, whose images should not be lazy
	export let eagerCount = 0;
</script>

<section class="works" id={type}>
	<!-- <div class="spacer" /> -->
	<div class="title-wrapper">
		<h2>{type}</h2>
	</div>
	<div class="horizontal-media-scroller">
		<!-- <Card data={datum} /> -->
		{#each data as d, i}
			<div class="card-wrapper" style:--i={Math.min(i, 5)}>
				<Card data={d} eager={i < eagerCount} />
			</div>
		{/each}
	</div>
</section>

<style>
	section {
		padding-top: 8px;

		background-color: var(--color-gray-50);
		/* Flattened onto --color-gray-50; re-export if that colour changes */
		background-image: url("/textures/redox-02.webp");
	}

	.spacer {
		height: 48px;
		background-color: var(--color-light-green);
		margin-bottom: 32px;
	}

	.title-wrapper {
		max-width: 960px;
		margin-left: auto;
		margin-right: auto;
		padding-left: 32px;
	}

	h2 {
		--size: var(--16px);
		--color: var(--color-gray-600);

		font-family: var(--font-decorative);
		font-size: var(--size);
		line-height: var(--size);

		font-weight: 900;
		text-transform: uppercase;
		color: var(--color);

		padding-left: 8px;

		border-left: 2px solid var(--color);
	}

	.horizontal-media-scroller {
		display: grid;
		grid-auto-flow: column;
		justify-content: left;
		margin: 0;

		overflow-x: auto;
		overscroll-behavior-inline: contain;

		padding: 16px 32px;
		padding-bottom: 0;
		scroll-padding: 0 32px 0 32px;
	}

	/* :global(.horizontal-media-scroller:hover img) {
		filter: grayscale(90%);
	} */
	.card-wrapper {
		border-right: 2px solid var(--color-gray-300);
	}

	@media (prefers-reduced-motion: no-preference) {
		.card-wrapper {
			animation: fade-in 0.5s ease-out
				calc(var(--content-delay) + var(--i) * 60ms) backwards;
		}
	}

	.card-wrapper:last-of-type {
		border: none;
	}

	.wrapper {
		display: grid;
		grid-template: auto 1fr auto / auto 1fr auto;
	}

	@media (max-width: 37.5rem) {
		h2 {
			font-size: var(--12px);
		}

		.card-wrapper {
			border: none;
		}
	}
</style>
