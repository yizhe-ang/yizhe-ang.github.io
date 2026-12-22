<script context="module">
	// The page is fully prerendered and ships no JavaScript.
	// Remove these two lines if a component ever needs to run in the browser.
	export const hydrate = false;
	export const router = false;
</script>

<script>
	import "$styles/app.css";
	import Meta from "$components/Meta.svelte";
	import App from "$components/App.svelte";
</script>

<Meta />
<App />
