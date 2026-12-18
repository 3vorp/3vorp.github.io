<div class="card mb-4">
	<button class="record-header" onclick={toggleVisibility}>
		<div class="record-header-title">
			<span class="btn-icon btn-toggle" title={visible ? "Close Records" : "Open Records"}>
				<Fa icon={visible ? faChevronDown : faChevronRight} size="lg" />
			</span>
			<h3 class="my-0 ml-n2">
				<code>{fmtInterval(sumDuration(records), true)}</code>
				on
				{title}
			</h3>
		</div>
		<div class="spacer"></div>
		<p class="record-header-subtitle my-0">
			{records.length}
			{records.length === 1 ? "record" : "records"}
		</p>
	</button>
	{#if visible}
		<hr class="mx-4 my-0" />
		<ul class="record-container my-0">
			{#each records as record (record.start)}
				<RecordItem {record} />
			{/each}
		</ul>
	{/if}
</div>

<script lang="ts">
import Fa from "svelte-fa";
import { faChevronDown, faChevronRight } from "@fortawesome/free-solid-svg-icons";

import { sumDuration, type TimeRecord } from "#helpers/timer.svelte.ts";
import { fmtInterval } from "#helpers/dateTime.ts";
import RecordItem from "./RecordItem.svelte";

const { title, records }: { title: string; records: TimeRecord[] } = $props();

let visible = $state(true);

function toggleVisibility() {
	visible = !visible;
}
</script>

<style lang="scss">
@use "#css/variables.scss" as *;

$list-indent: 48px;

.record-header {
	// entire header is clickable
	background: transparent;
	border: none;
	cursor: pointer;
	padding: $padding-container;
	border-radius: $border-radius;

	display: flex;
	flex-flow: row wrap;
	align-items: center;
	justify-content: space-between;
	width: 100%;

	transition: all $transition;

	&:hover {
		background-color: $bg-light;
	}

	&:active {
		background-color: $content-dark;
	}
}

.record-header-title {
	display: flex;
	flex-flow: row nowrap;
	align-items: center;
	gap: $padding-container;
}

.record-header-subtitle {
	margin-left: $list-indent;
}

.btn-toggle {
	// subtract gap for real size
	width: calc($list-indent - $padding-container);
}

.record-container {
	padding: $padding-container $padding-container $padding-container
		calc($padding-container + $list-indent);
	display: flex;
	flex-flow: column nowrap;
	gap: 8px;
}

.record-header-subtitle {
	color: $content-mid;
}
</style>
