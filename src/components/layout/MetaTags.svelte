<svelte:head>
	<!-- HTML Meta Tags -->
	<title>{title}</title>
	<meta name="description" content={description} />
	<meta name="theme-color" content={color} />
	<link rel="icon" href="/favicon.png" />

	<!-- Open Graph Meta Tags -->
	<meta property="og:type" content="website" />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:image" content={image} />

	<!-- Twitter Meta Tags -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta property="twitter:description" content={description} />
	<meta property="twitter:image" content={image} />
</svelte:head>

<script lang="ts">
import { page } from "$app/state";
import metaTags from "#data/meta.json";

const pageTitle = $derived.by<string | null>(() => {
	// custom page title, always use that
	if (page.data.title) return page.data.title;

	// no route matched, return 404 (also makes page.route.id safe to access)
	if (page.route.id === null) return "404";

	// home page, just show the base title on its own
	if (page.route.id === "/") return null;

	const slugParts = page.route.id.split("/");

	// take last part of slug and title case it
	return slugParts[slugParts.length - 1]
		.split(/(_| |-)/g)
		.map((word) => word[0].toUpperCase() + word.slice(1))
		.join(" ");
});

const title = $derived(pageTitle ? `${pageTitle} • ${metaTags.title}` : metaTags.title);
const description = $derived(page.data.description || metaTags.description);
const image = $derived(page.data.image || metaTags.image);
const color = metaTags.theme_color;
</script>
