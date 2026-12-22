<svelte:window bind:innerWidth />

<header>
	<nav>
		{#if isMobile}
			<div class="mobile-navbar">
				<a href="/" class="navigation-link">
					<h3 class="my-0">Evorp's Website</h3>
				</a>
				<button
					class="mobile-navbar-toggle navbar-link"
					type="button"
					title={open ? "Close Menu" : "Open Menu"}
					onclick={toggleOpen}
				>
					<Fa {icon} />
				</button>
			</div>
		{/if}
		<!-- always shown regardless of layout -->
		<div class={["navbar-item-container", { open }]}>
			{#each items as { href, title, icon } (title)}
				<a {href} class={["navigation-link", { "navbar-link": !isMobile }]} onclick={toggleOpen}>
					<Fa {icon} class="mr-2" />
					{title}
				</a>
			{/each}
		</div>
	</nav>
</header>

<script lang="ts">
import Fa from "svelte-fa";
import { faBars, faClose } from "@fortawesome/free-solid-svg-icons";

import type { NavigationItem } from "./types";

const { items }: { items: NavigationItem[] } = $props();

let innerWidth = $state(0);
let open = $state(false);

const icon = $derived(open ? faClose : faBars);
const isMobile = $derived(innerWidth <= 760);

function toggleOpen() {
	if (!isMobile) return;
	open = !open;
}
</script>

<style lang="scss">
@use "#css/variables.scss" as *;

// entire header must be sticky (otherwise the text moves without the background)
header {
	position: sticky;
	top: 0;
	z-index: 300;
	background-color: $fg-dark;
	filter: drop-shadow($drop-shadow);
}

.navbar-item-container {
	display: flex;
	flex-flow: row nowrap;
	justify-content: space-evenly;
	align-items: center;
	padding: 0 10%;
	height: 64px;
}

// smaller than h3, looks a bit nicer at scale
.navbar-link {
	font-weight: $weight-bold;
	color: $content-light;
	font-size: $size-title-small;
}

// prevents flash of mobile navbar before js loads
.mobile-navbar {
	display: none;
}

.mobile-navbar-toggle {
	background-color: transparent;
	border: none;
	cursor: pointer;
}

@media screen and (max-width: $breakpoint-lg) {
	// reduce margin calculation on side
	.navbar-item-container {
		justify-content: space-between;
	}
}

@media screen and (max-width: $breakpoint-sm) {
	// show mobile navbar
	.mobile-navbar {
		display: flex;
		flex-flow: row nowrap;
		justify-content: space-between;
		align-items: center;
		height: 64px;
		padding: 0 10%;
	}

	// main navbar becomes dropdown
	.navbar-item-container {
		display: none;
		flex-flow: column nowrap;
		justify-content: center;
		align-items: start;

		padding: 0 10% $padding-container 10%;
		margin-top: calc(12px - $padding-container);
		gap: 12px;
		height: auto;
	}

	.navbar-item-container.open {
		display: flex;
	}
}
</style>
