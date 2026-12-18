<li class="record my-1">
	<h4 class="record-title my-0 ml-n2">
		<code>{fmtInterval(record.stop - record.start, true)}</code>
		{#if record.label}{record.label}{:else}<i>Nameless</i>{/if}
	</h4>
	<p class="record-subtitle my-0">
		{fmtDate(record.start)} – {fmtDate(record.stop)}
	</p>
</li>

<script lang="ts">
import { fmtDate, fmtInterval } from "#helpers/dateTime.ts";
import type { TimeRecord } from "#helpers/timer.svelte.ts";

const { record }: { record: TimeRecord } = $props();
</script>

<style lang="scss">
@use "#css/variables.scss" as *;

.record {
	display: flex;
	flex-flow: column nowrap;
	gap: 4px;
}

// not quite title weight but like the next closest thing
.record-title {
	color: $content-light;
	font-weight: $weight-semibold;
	font-size: $size-title-small;
}

.record-subtitle {
	color: $content-mid;
}
</style>
