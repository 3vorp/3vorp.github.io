<div class={["snackbar", snackbar.type]}>
	<h3 class="title my-0">
		<Fa {icon} class="mr-2" />
		{snackbar.title}
		<div class="spacer"></div>
		<button class="btn-icon" title="Close Snackbar" onclick={ondestroy}>
			<Fa icon={faClose} size="lg" />
		</button>
	</h3>
	{#if snackbar.description}
		<p class="description my-1">{snackbar.description}</p>
	{/if}
</div>

<script lang="ts">
import { onMount } from "svelte";

import Fa from "svelte-fa";
import { faCircleCheck, faCircleXmark } from "@fortawesome/free-regular-svg-icons";
import { faClose } from "@fortawesome/free-solid-svg-icons";

import type { Snackbar } from "#helpers/snackbar.svelte.ts";

const DEFAULT_DELAY_MS = 3000;

const { snackbar, ondestroy = () => {} }: { snackbar: Snackbar; ondestroy: () => void } = $props();
const icon = $derived(snackbar.type === "success" ? faCircleCheck : faCircleXmark);

onMount(() => {
	// have to use x button to cancel with persistent snackbars
	if (snackbar.delay !== -1) setTimeout(ondestroy, snackbar.delay || DEFAULT_DELAY_MS);
});
</script>

<style lang="scss">
@use "#css/variables.scss" as *;

$snackbar-width: 384px;

.snackbar {
	// fixes snackbar-container issue
	pointer-events: all;
	padding: calc($padding-container / 2) $padding-container;
	border-radius: $border-radius;
	background: $fg-light;
	width: $snackbar-width;
	filter: drop-shadow($drop-shadow);
	animation: open $transition;
}

.title {
	font-size: $size-title-small;
	display: flex;
	flex-flow: row nowrap;
	align-items: center;
	justify-content: start;
}

.description {
	font-size: $size-body-small;
}

.snackbar.success {
	border-left: 4px solid $accent-mid;
	.description {
		color: $accent-light;
	}
}

.snackbar.error {
	border-left: 4px solid $danger-mid;
	.description {
		color: $danger-light;
	}
}

@media screen and (max-width: $breakpoint-xs) {
	.snackbar {
		// remove two padding containers for the left and right sides
		width: calc(100% - $padding-container * 2);
	}
}
</style>
