<!-- text wrapping gets weird on mobile without line height -->
<button
	class="h2 my-2 py-2 px-4 timer-info text-center"
	style="line-height: 1.5"
	onclick={switchLiveView}
>
	{#if showCurrent}
		Time working this session: <code>{fmtInterval(current)}</code>
	{:else}
		Total time working: <code>{fmtInterval(total)}</code>
	{/if}
</button>

<script lang="ts">
import { fmtInterval } from "#helpers/dateTime.ts";

const { current, total }: { current: number; total: number } = $props();

let showCurrent = $state(false);
function switchLiveView() {
	showCurrent = !showCurrent;
}
</script>

<style lang="scss">
@use "#css/variables.scss" as *;

.timer-info {
	background: none;
	border: none;
	cursor: pointer;
	color: $content-light;
	border-radius: $border-radius;
	transition: all $transition;

	&:hover {
		background: rgba($content-dark, 0.2);
	}
	&:active {
		background: rgba($content-dark, 0.5);
	}
}
</style>
