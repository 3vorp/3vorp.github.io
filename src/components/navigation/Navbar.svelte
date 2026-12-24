<svelte:window bind:innerWidth />

<header>
	<nav>
		{#if isMobile}
			<div class="mobile-navbar">
				<a href="/">
					<h3 class="my-0">Evorp's Website</h3>
				</a>
				<button
					class="mobile-navbar-toggle h3"
					type="button"
					title={open ? "Close Menu" : "Open Menu"}
					onclick={toggleOpen}
				>
					<Fa {icon} />
				</button>
			</div>
		{/if}
		<!-- always shown regardless of layout -->
		<div
			class={["navbar-item-container", { open }]}
			bind:clientHeight={itemContainerHeight}
			style={`--bound-height: ${boundHeight}px`}
		>
			{#each items as { href, title, icon } (title)}
				<a
					{href}
					class={["navigation-link", { "navbar-link": !isMobile }]}
					tabindex={open ? 0 : -1}
					onclick={toggleOpen}
				>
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

// start container hidden way above the page to prevent the navbar flashing closed on mobile
const HIDDEN_HEIGHT = 9999;

const { items }: { items: NavigationItem[] } = $props();

let innerWidth = $state(0);
let open = $state(false);
let itemContainerHeight = $state(HIDDEN_HEIGHT);

const isMobile = $derived(innerWidth <= 760);
const boundHeight = $derived(isMobile ? itemContainerHeight : HIDDEN_HEIGHT);
const icon = $derived(open ? faClose : faBars);

function toggleOpen() {
	if (!isMobile) return;
	open = !open;
}
</script>

<style lang="scss">
@use "#css/variables.scss" as *;

$navbar-height: 64px;

// entire header must be sticky (otherwise the text moves without the background)
header {
	position: sticky;
	top: 0;
	z-index: 300;
	filter: drop-shadow($drop-shadow);
}

nav {
	position: relative;
}

.navbar-item-container {
	display: flex;
	flex-flow: row nowrap;
	justify-content: space-evenly;
	align-items: center;
	padding: 0 10%;
	height: $navbar-height;
	background-color: $fg-dark;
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
		position: relative;
		display: flex;
		flex-flow: row nowrap;
		justify-content: space-between;
		background-color: $fg-dark;
		align-items: center;
		height: $navbar-height;
		padding: 0 10%;
		z-index: 301;
	}

	.navbar-item-container {
		position: absolute;
		top: calc((-1 * var(--bound-height)) + $navbar-height);
		width: 100%;
		transition: all $transition;

		display: flex;
		flex-flow: column nowrap;
		justify-content: center;
		align-items: start;

		border-radius: 0 0 $border-radius $border-radius;
		padding: 0 10% $padding-container 10%;
		gap: 12px;
		height: auto;
	}

	.navbar-item-container.open {
		top: $navbar-height;
	}
}
</style>
