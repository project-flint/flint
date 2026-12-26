<!--
  A day in the setup of a bike as a button, and what belongs to it in a small
  window right there, or in a sheet on phones. What is picked holds at once.
-->
<script lang="ts">
	import type { Snippet } from 'svelte';
	import { MediaQuery } from 'svelte/reactivity';
	import { Popover } from 'bits-ui';
	import { CaretDownIcon, WarningCircleIcon } from 'phosphor-svelte';
	import Sheet from '#lib/components/sheet/sheet.svelte';
	import { Button } from '#lib/components/ui/button/index.js';
	import { cn } from '#lib/utils.js';

	let {
		text,
		set,
		wrong,
		label,
		title,
		subtitle,
		icon,
		class: className,
		onreset,
		children
	}: {
		/** What the button says, e.g. "Nov 2". */
		text: string;
		/** Whether it is the rider's own choice and not the usual. */
		set: boolean;
		/** Something in the window has to be corrected. */
		wrong: boolean;
		/** Accessible name of the button. */
		label: string;
		title: string;
		subtitle: string;
		icon?: Snippet;
		class?: string;
		onreset: () => void;
		children: Snippet;
	} = $props();

	const roomy = new MediaQuery('min-width: 40rem');
	let open = $state(false);

	/** Enter in a field is "Done" here, and does not send the page's form. */
	function onkeydown(event: KeyboardEvent): void {
		if (
			event.key === 'Enter' &&
			!event.ctrlKey &&
			!event.metaKey &&
			event.target instanceof HTMLInputElement
		) {
			event.preventDefault();
			open = false;
		}
	}
</script>

{#snippet face()}
	{#if wrong}
		<WarningCircleIcon aria-hidden="true" class="size-4" />
	{/if}
	<span class={cn(set && !wrong && 'font-medium text-foreground')}>{text}</span>
	<CaretDownIcon aria-hidden="true" class={cn('size-4', open && 'rotate-180')} />
{/snippet}

{#snippet content()}
	<div class="flex flex-col gap-3" role="presentation" {onkeydown}>
		{@render children()}
		<div class="flex items-center justify-between gap-2">
			<Button variant="ghost" class="px-3" disabled={!set} onclick={onreset}>Reset</Button>
			<Button
				variant={roomy.current ? 'tonal' : 'default'}
				class="min-w-24"
				onclick={() => {
					open = false;
				}}
			>
				Done
			</Button>
		</div>
	</div>
{/snippet}

{const look = $derived(
	cn(
		'flex-none gap-1 font-normal text-muted-foreground aria-expanded:bg-raised',
		wrong && 'text-destructive',
		className
	)
)}
{#if roomy.current}
	<Popover.Root bind:open>
		<Popover.Trigger>
			{#snippet child({ props })}
				<Button {...props} variant="ghost" aria-label={label} class={look}>
					{@render face()}
				</Button>
			{/snippet}
		</Popover.Trigger>
		<Popover.Portal>
			<Popover.Content
				align="start"
				sideOffset={4}
				collisionPadding={12}
				aria-label={`${title}: ${subtitle}`}
				class="z-50 max-h-(--bits-popover-content-available-height) w-80 origin-(--bits-popover-content-transform-origin) scroll-area overflow-y-auto rounded-xl border bg-card p-3.5 text-card-foreground shadow-lg outline-none data-closed:animate-out data-closed:fade-out-0 data-closed:zoom-out-95 data-open:animate-in data-open:fade-in-0 data-open:zoom-in-95 desktop:text-small"
			>
				{@render content()}
			</Popover.Content>
		</Popover.Portal>
	</Popover.Root>
{:else}
	<Button
		variant="ghost"
		aria-label={label}
		aria-haspopup="dialog"
		aria-expanded={open}
		class={look}
		onclick={() => {
			open = true;
		}}
	>
		{@render face()}
	</Button>
	{#if open}
		<Sheet
			{title}
			{subtitle}
			{icon}
			label={`${title}: ${subtitle}`}
			onclose={() => {
				open = false;
			}}
		>
			{@render content()}
		</Sheet>
	{/if}
{/if}
