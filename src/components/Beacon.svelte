<script lang="ts">
	import type { Snippet } from 'svelte';

	type TooltipSide = 'top' | 'right' | 'bottom' | 'left';

	type Props = {
		color?: string;
		pulseDuration?: number;
		pulseDelay?: number;
		size?: number;
		top?: string;
		right?: string;
		bottom?: string;
		left?: string;
		class?: string;
		tooltipSide?: TooltipSide;
		tooltipOffset?: number;
		tooltipBackground?: string;
		tooltipTextColor?: string;
		avoidCollisions?: boolean;
		disablePulse?: boolean;
		children?: Snippet;
	};

	let {
		color = 'rgb(59, 130, 246)',
		pulseDuration = 3000,
		pulseDelay = 3000,
		size = 12,
		top,
		right,
		bottom,
		left,
		class: className = '',
		tooltipSide = 'top',
		tooltipOffset = 8,
		tooltipBackground = '#ffffff',
		tooltipTextColor = '404040',
		avoidCollisions = true,
		disablePulse = false,
		children
	}: Props = $props();

	let visible = $state(false);
	let resolvedSide = $state<TooltipSide>(tooltipSide);

	let containerEl = $state<HTMLElement | null>(null);
	let tooltipEl = $state<HTMLElement | null>(null);

	const getRGBValues = (colorString: string): string => {
		const rgbMatch = colorString.match(/rgb\((\d+),\s*(\d+),\s*(\d+)\)/);
		if (rgbMatch) return `${rgbMatch[1]}, ${rgbMatch[2]}, ${rgbMatch[3]}`;
		if (colorString.startsWith('#')) {
			const hex = colorString.replace('#', '');
			const r = parseInt(hex.substring(0, 2), 16);
			const g = parseInt(hex.substring(2, 4), 16);
			const b = parseInt(hex.substring(4, 6), 16);
			return `${r}, ${g}, ${b}`;
		}
		return '59, 130, 246';
	};

	const rgbValues = $derived(getRGBValues(color));

	const positionStyles = $derived(
		[
			top !== undefined ? `top: ${top}` : null,
			right !== undefined ? `right: ${right}` : null,
			bottom !== undefined ? `bottom: ${bottom}` : null,
			left !== undefined ? `left: ${left}` : null
		]
			.filter(Boolean)
			.join('; ')
	);

	const TRANSFORM_ORIGINS: Record<TooltipSide, string> = {
		top: 'bottom center',
		bottom: 'top center',
		left: 'right center',
		right: 'left center'
	};

	const transformOrigin = $derived(TRANSFORM_ORIGINS[resolvedSide]);

	const FALLBACK_ORDER: Record<TooltipSide, TooltipSide[]> = {
		top: ['top', 'bottom', 'right', 'left'],
		bottom: ['bottom', 'top', 'right', 'left'],
		left: ['left', 'right', 'top', 'bottom'],
		right: ['right', 'left', 'top', 'bottom']
	};

	function fitsOnSide(
		side: TooltipSide,
		anchor: DOMRect,
		tooltip: DOMRect,
		offset: number
	): boolean {
		const vw = window.innerWidth;
		const vh = window.innerHeight;
		const pad = 8;

		switch (side) {
			case 'top':
				return anchor.top - tooltip.height - offset >= pad;
			case 'bottom':
				return anchor.bottom + tooltip.height + offset <= vh - pad;
			case 'left':
				return anchor.left - tooltip.width - offset >= pad;
			case 'right':
				return anchor.right + tooltip.width + offset <= vw - pad;
		}
	}

	function computeSide(): TooltipSide {
		if (!avoidCollisions || !containerEl || !tooltipEl) return tooltipSide;

		const anchor = containerEl.getBoundingClientRect();
		const tooltip = tooltipEl.getBoundingClientRect();

		for (const candidate of FALLBACK_ORDER[tooltipSide]) {
			if (fitsOnSide(candidate, anchor, tooltip, tooltipOffset)) {
				return candidate;
			}
		}

		return tooltipSide;
	}

	function onEnter() {
		visible = true;
		requestAnimationFrame(() => {
			resolvedSide = computeSide();
		});
	}

	function onLeave() {
		visible = false;
		setTimeout(() => {
			resolvedSide = tooltipSide;
		}, 150);
	}

	$effect(() => {
		resolvedSide = tooltipSide;
	});

	const tooltipStyles = $derived(
		(() => {
			const base = `background-color: ${tooltipBackground}; color: ${tooltipTextColor};`;
			const o = tooltipOffset;
			switch (resolvedSide) {
				case 'top':
					return `${base} bottom: calc(100% + ${o}px); left: 50%; transform: translateX(-50%);`;
				case 'bottom':
					return `${base} top: calc(100% + ${o}px); left: 50%; transform: translateX(-50%);`;
				case 'left':
					return `${base} right: calc(100% + ${o}px); top: 50%; transform: translateY(-50%);`;
				case 'right':
					return `${base} left: calc(100% + ${o}px); top: 50%; transform: translateY(-50%);`;
			}
		})()
	);
</script>

<div
	class="beacon-container {className}"
	style={positionStyles}
	role="tooltip"
	bind:this={containerEl}
	onmouseenter={onEnter}
	onmouseleave={onLeave}
	onfocus={onEnter}
	onblur={onLeave}
>
	<div class="beacon-wrapper" style="--beacon-size: {size}px;">
		<button
			class="beacon-core"
			style="background-color: {color};"
			aria-describedby="beacon-tooltip"
			aria-label="More information"
		></button>

		{#if !disablePulse}
			<div
				class="beacon-pulse"
				style="
            --pulse-color: {rgbValues};
            --pulse-duration: {pulseDuration}ms;
            animation-delay: {pulseDelay}ms;
          "
			></div>
		{/if}
	</div>

	{#if children}
		<div
			id="beacon-tooltip"
			class="beacon-tooltip"
			class:visible
			style="{tooltipStyles}; --tooltip-origin: {transformOrigin};"
			role="tooltip"
			aria-hidden={!visible}
			bind:this={tooltipEl}
		>
			{@render children()}
		</div>
	{/if}
</div>

<style>
	.beacon-container {
		position: absolute;
		z-index: 10;
		display: inline-flex;
		align-items: center;
		justify-content: center;
	}

	.beacon-wrapper {
		position: relative;
		width: var(--beacon-size);
		height: var(--beacon-size);
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.beacon-core {
		position: absolute;
		width: 100%;
		height: 100%;
		border-radius: 50%;
		z-index: 2;
		cursor: pointer;
		border: none;
		padding: 0;
		outline-offset: 2px;
	}

	.beacon-core:focus-visible {
		outline: 2px solid currentColor;
	}

	.beacon-pulse {
		position: absolute;
		width: 100%;
		height: 100%;
		border-radius: 50%;
		background-color: rgba(var(--pulse-color), 0.64);
		animation: pulse var(--pulse-duration) ease-out infinite;
		z-index: 1;
		pointer-events: none;
	}

	.beacon-wrapper:hover .beacon-pulse {
		animation-play-state: paused;
	}

	.beacon-wrapper:hover .beacon-core {
		filter: brightness(1.2);
		box-shadow: 0 0 12px rgba(var(--pulse-color), 0.6);
	}

	@keyframes pulse {
		0% {
			transform: scale(1);
			opacity: 1;
		}
		100% {
			transform: scale(2.5);
			opacity: 0;
		}
	}

	.beacon-tooltip {
		position: absolute;
		z-index: 50;
		max-width: 320px;
		width: max-content;
		padding: 6px 10px;
		border-radius: 6px;
		--tw-shadow: 0px 7px 12px 3px color-mix(in srgb, rgb(37, 37, 37) 8%, transparent);
		box-shadow: 0px 7px 12px 3px color-mix(in srgb, rgb(37, 37, 37) 8%, transparent);
		pointer-events: auto;
		font-size: 0.75rem;
		line-height: 1.6;
        transform-origin: var(--tooltip-origin, bottom center);
		opacity: 0;
		scale: 0.95;
		transition:
			opacity 150ms ease,
			scale 150ms ease;
	}

	.beacon-tooltip.visible {
		opacity: 1;
		scale: 1;
	}

	@media (min-width: 640px) {
		.beacon-tooltip {
			max-width: 448px;
			font-size: 0.875rem;
		}
	}
</style>
