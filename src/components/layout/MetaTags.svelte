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
	<meta property="og:image" content={banner} />

	<!-- Twitter Meta Tags -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta property="twitter:description" content={description} />
	<meta property="twitter:image" content={banner} />
</svelte:head>

<script lang="ts">
import { page } from "$app/state";

const baseTitle = "Evorp's Website";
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

const title = $derived(pageTitle ? `${pageTitle} • ${baseTitle}` : baseTitle);
const description = "idk at this point either";
const banner =
	"https://raw.githubusercontent.com/3vorp/3vorp.github.io/main/static/banner/embed.jpg";
const color = "#a3bec7";
</script>
