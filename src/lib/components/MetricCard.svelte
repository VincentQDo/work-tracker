<script lang="ts">
	let {
		label,
		clock,
		milliseconds
	}: {
		label: string;
		clock: string;
		milliseconds: string;
	} = $props();
</script>

<div
	class="flex items-center justify-between gap-2 rounded-3xl border border-base-300 bg-base-100/80 px-4 py-2 text-base-content sm:block sm:py-4"
>
	<span class="text-[0.72rem] font-bold tracking-[0.24em] text-base-content/60 uppercase">
		{label}
	</span>
	<span
		class="block text-xl font-bold tracking-[-0.03em] whitespace-nowrap text-base-content sm:text-[1.45rem] sm:whitespace-normal"
	>
		{clock}
		<span class="text-[0.7em] text-base-content/55">.{milliseconds}</span>
	</span>
</div>
