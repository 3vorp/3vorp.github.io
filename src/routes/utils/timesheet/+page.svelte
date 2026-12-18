<svelte:window {onbeforeunload} />

<div class="container">
	<div class="all-center">
		<h1>Timesheet Manager</h1>
		<TimerInfo total={timer.totalLive} current={timer.currentLive} />
		<button class="btn btn-primary btn-lg my-3" onclick={toggleTime}>
			{buttonTitle}
		</button>
	</div>

	<h2>Session Information</h2>

	<div class="grid-3-reel my-4">
		<button class="btn block" onclick={openImportDialog}>
			<Fa icon={faArrowUpFromBracket} /> Upload Session
		</button>
		<button class="btn block" disabled={!timer.hasRecords} onclick={exportSession}>
			<Fa icon={faSave} /> Save Session
		</button>
		<button
			class="btn block"
			disabled={!timer.hasRecords}
			onclick={() => (confirmDialogOpen = true)}
		>
			<Fa icon={faRotateLeft} /> Reset Session
		</button>
	</div>
	{#if timer.hasRecords}
		{#each Object.entries(recordsByDay) as [title, records] (title)}
			<RecordGroup {records} {title} />
		{/each}
	{:else}
		<EmptyCard />
	{/if}
</div>

<Modal
	bind:open={nameDialogOpen}
	title={`Name Record (${fmtInterval(timer.uncommittedDelta, true)})`}
	// add no matter what
	oncancel={addRecord}
	onconfirm={addRecord}
>
	<input
		type="text"
		bind:value={recordName}
		class="text-field block"
		placeholder="Optional record name"
		bind:this={nameField}
	/>
</Modal>

<Modal bind:open={importDialogOpen} title="Upload Session" onconfirm={importSession}>
	{#if !safeToExit}
		<div class="mb-4">
			<Alert type="danger" title="This will override your existing session!" small>
				Did you want to save your session first?
			</Alert>
		</div>
	{/if}
	<input
		type="text"
		bind:value={importedSession}
		class="text-field import-text block"
		placeholder="Paste your previous session JSON here…"
		bind:this={importField}
	/>
</Modal>

<Modal bind:open={confirmDialogOpen} title="Confirm Reset" destructive onconfirm={resetSession}>
	<p class="my-0">Do you really want to reset your session?</p>
</Modal>

<script lang="ts">
import { tick } from "svelte";
import { beforeNavigate } from "$app/navigation";

import Fa from "svelte-fa";
import { faArrowUpFromBracket, faRotateLeft, faSave } from "@fortawesome/free-solid-svg-icons";

import TimerInfo from "./TimerInfo.svelte";
import RecordGroup from "./RecordGroup.svelte";
import EmptyCard from "./EmptyCard.svelte";

import Alert from "#components/Alert.svelte";
import Modal from "#components/popups/Modal.svelte";
import { showError, showSuccess } from "#helpers/snackbar.svelte.ts";

import { makeTimer, type TimeRecord } from "#helpers/timer.svelte.ts";
import { fmtInterval } from "#helpers/dateTime.ts";

const timer = makeTimer();

let safeToExit = $state(true);

// basically all of this state is just for the modals lol
let confirmDialogOpen = $state(false);

let importDialogOpen = $state(false);
let importedSession = $state("");
let importField: HTMLInputElement;

let nameDialogOpen = $state(false);
let recordName = $state("");
let nameField: HTMLInputElement;

const buttonTitle = $derived(timer.isRunning ? "Stop" : "Start");

const recordsByDay = $derived(
	Object.groupBy(Array.from(timer.records).reverse(), ({ start }) =>
		new Date(start).toLocaleDateString(),
	) as Record<string, TimeRecord[]>,
);

async function toggleTime() {
	if (!timer.isRunning) {
		safeToExit = false;
		return timer.start();
	}
	timer.stop();
	nameDialogOpen = true;
	await tick();
	nameField.focus();
}

function addRecord() {
	timer.addRecord(recordName);
	// reset
	recordName = "";
}

async function openImportDialog() {
	importDialogOpen = true;
	await tick();
	importField.focus();
}

function importSession() {
	try {
		timer.importJSONRecords(importedSession);
		// we saved over anything existing so it's now safe
		safeToExit = true;
	} catch (err) {
		showError("Failed to parse session", String(err));
	} finally {
		// reset
		importedSession = "";
	}
}

function exportSession() {
	navigator.clipboard.writeText(JSON.stringify(timer.records));
	safeToExit = true;
	showSuccess(
		"Copied session data to clipboard!",
		'You can upload this data again later using the "Upload Session" button.',
	);
}

function resetSession() {
	timer.resetRecords();
	safeToExit = true;
	showSuccess("Reset session data!", "It is now safe to exit the page.");
}

function onbeforeunload(ev: BeforeUnloadEvent) {
	if (!safeToExit) ev.preventDefault();
}

beforeNavigate(({ cancel }) => {
	// need to use our own confirm dialog since it's an internal router (pain)
	if (
		!safeToExit &&
		!confirm("You have an unsaved session. Are you sure you want to leave the page?")
	)
		return cancel();

	safeToExit = true;
});
</script>

<style lang="scss">
.import-text {
	font-family: monospace;
}
</style>
