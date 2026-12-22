<script>
	import Header from "$components/Header.svelte";
	import Works from "$components/Works.svelte";
	import Footer from "$components/Footer.svelte";
	import Spacer from "$components/Spacer.svelte";
	import data from "$data/works.csv";
	import { group } from "d3";

	// Process data (runs at build time only)
	const groupedData = group(data, (d) => d.type);
</script>

<div class="wrapper">
	<Header />
	<main>
		<Works type={"portfolio"} data={groupedData.get("portfolio")} eagerCount={3} />
		<Spacer />
		<Works type={"sketches"} data={groupedData.get("sketches")} />
	</main>
	<Footer />
</div>

<style>
	.wrapper {
		min-height: 100%;
		display: flex;
		flex-direction: column;
	}
</style>
