<script lang="ts">
	import { browser } from '$app/environment';
	import type { SessionMode } from '$lib/types/work-tracker';
	import landscape from '$lib/assets/break-landscape.svg';

	let {
		mode,
		blockStart,
		onStartBreak
	}: {
		mode: SessionMode;
		blockStart: number | null;
		onStartBreak: () => void;
	} = $props();

	const storageKey = 'super-stopwatch.break-reminder';
	const intervals = [15, 20, 30, 45, 60, 0];
	const snoozeMinutes = 5;

	type Reminder = {
		minutes: number;
		blockStart?: number;
		snoozedUntil?: number;
	};

	function restore(raw: string | null): Reminder {
		if (raw) {
			try {
				const saved = JSON.parse(raw);
				if (intervals.includes(saved?.minutes)) {
					if (Number.isFinite(saved.blockStart) && Number.isFinite(saved.snoozedUntil)) {
						return saved;
					}
					return { minutes: saved.minutes };
				}
			} catch {
				// Use the default interval if the stored preference is unreadable.
			}
		}
		return { minutes: 30 };
	}

	let reminder = $state(restore(browser ? localStorage.getItem(storageKey) : null));
	let now = $state(Date.now());
	let dueAt = $derived.by(() => {
		if (mode !== 'work' || blockStart === null || !reminder.minutes) return null;
		if (reminder.blockStart === blockStart && reminder.snoozedUntil) return reminder.snoozedUntil;
		return blockStart + reminder.minutes * 60_000;
	});
	let remaining = $derived(dueAt === null ? null : Math.max(0, Math.ceil((dueAt - now) / 1000)));
	let due = $derived(remaining === 0);

	function save(next: Reminder) {
		reminder = next;
		localStorage.setItem(storageKey, JSON.stringify(next));
	}

	function snooze() {
		if (!due || blockStart === null) return;
		save({
			minutes: reminder.minutes,
			blockStart,
			snoozedUntil: Date.now() + snoozeMinutes * 60_000
		});
	}

	function syncReminder(event: StorageEvent) {
		if (event.key === storageKey) reminder = restore(event.newValue);
	}

	// The stopwatch uses animation frames, which pause in background tabs.
	$effect(() => {
		if (dueAt === null) return;
		now = Date.now();
		const timer = window.setInterval(() => (now = Date.now()), 1000);
		return () => window.clearInterval(timer);
	});

	$effect(() => {
		if (!due) return;
		const title = document.title;
		document.title = `Time to stretch · ${title}`;
		return () => {
			document.title = title;
		};
	});
</script>

<svelte:window onstorage={syncReminder} />

<section
	aria-labelledby="break-reminder"
	class={`relative mt-4 overflow-hidden rounded-3xl border p-4 sm:mt-5 sm:p-6 lg:grow ${due ? 'border-warning/60 bg-warning/10' : 'border-success/25 bg-success/5'}`}
>
	<img
		src={landscape}
		alt=""
		class="pointer-events-none absolute right-0 bottom-0 hidden w-[43%] max-w-80 sm:block"
	/>
	<div class="relative flex flex-wrap items-center justify-between gap-3">
		<h2
			id="break-reminder"
			class="flex items-center gap-1 text-[0.68rem] font-bold tracking-[0.08em] text-base-content/75 uppercase sm:gap-2 sm:text-[0.72rem] sm:tracking-[0.2em]"
		>
			<svg
				aria-hidden="true"
				class="size-5"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="1.8"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="M6 9a6 6 0 0 1 12 0c0 5 2 6 2 8H4c0-2 2-3 2-8ZM10 21h4M12 2v1" />
			</svg>
			Break reminders
		</h2>
		<select
			class="select w-auto rounded-full border-base-content/20 bg-base-100 select-sm font-semibold"
			aria-label="Break reminder interval"
			value={reminder.minutes}
			onchange={(event) => save({ minutes: Number(event.currentTarget.value) })}
		>
			{#each intervals as minutes (minutes)}
				<option value={minutes}>{minutes ? `Every ${minutes} min` : 'Off'}</option>
			{/each}
		</select>
	</div>

	<div class="relative mt-3 sm:mt-4 sm:w-[62%]">
		<p class="text-xl font-bold tracking-tight tabular-nums sm:text-2xl">
			{#if !reminder.minutes}
				Reminders are off
			{:else if mode === 'break'}
				Enjoy your break
			{:else if due}
				Time for a stretch
			{:else if remaining !== null}
				Next break in {Math.floor(remaining / 60)}:{String(remaining % 60).padStart(2, '0')}
			{:else}
				Make time to stretch
			{/if}
		</p>
		<p class="mt-2 max-w-sm text-sm leading-relaxed text-base-content/75">
			{#if !reminder.minutes}
				Choose an interval to get a reminder while you work.
			{:else if mode === 'idle'}
				Once you start work, we’ll remind you to stretch, rest your eyes and drink some water.
			{:else if mode === 'break'}
				Reach your arms overhead, then take a short walk or refill your water.
			{:else}
				Roll your shoulders, stretch your hands and look away from the screen for 20 seconds.
			{/if}
		</p>
		{#if due}
			<div class="mt-4 flex flex-wrap gap-2">
				<button class="btn btn-sm btn-warning" onclick={onStartBreak}>Take a break</button>
				<button class="btn btn-outline btn-sm" onclick={snooze}>Snooze {snoozeMinutes} min</button>
			</div>
		{/if}
	</div>
	<p role="status" class="sr-only">{due ? 'Time to take a break and stretch.' : ''}</p>
</section>
