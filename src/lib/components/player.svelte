<script lang="ts">
	import { formatSongDuration } from '$lib/formatutils';
	import {
		playerControl,
		playerPosition,
		PlayerState,
		playerState,
		playQueue
	} from '$lib/player-service.svelte';
	import { get } from 'svelte/store';
	import Icon from './icon.svelte';
	import '$lib/media-session';
	import Marquee from './marquee.svelte';

	const PLAYER_PROGRESS_ID = 'player-progress';
	const ELEM_ID_ELAPSED_LABEL = 'label-time-elapsed';
	const ELEM_ID_DURATION_LABEL = 'label-time-duration';

	const current = $derived($playQueue.queue.at($playQueue.currentTrack));

	const updateProgress = () => {
		// Even though usually I am all for just updating things that are
		// idempotent. Here we check if the values on the elements have changed
		// before applying because some web layout engines will do a refresh even
		// if nothing changed.
		const pp = $playerPosition;
		let pos = Math.max(pp.position + (playerControl.getCurrentTime() - pp.base), 0);
		pos = Math.min(pos, pp.duration);
		const elaplsedElem = document.getElementById(ELEM_ID_ELAPSED_LABEL) as HTMLSpanElement;
		if (elaplsedElem) {
			const elapsedText = formatSongDuration(pos);
			if (elaplsedElem.textContent != elapsedText) {
				elaplsedElem.textContent = elapsedText;
			}
		}
		const durationElem = document.getElementById(ELEM_ID_DURATION_LABEL) as HTMLSpanElement;
		if (durationElem) {
			const durationText = formatSongDuration(pp.duration);
			if (durationElem.textContent != durationText) {
				durationElem.textContent = durationText;
			}
		}

		const progressElem = document.getElementById(PLAYER_PROGRESS_ID) as
			HTMLProgressElement | HTMLInputElement;
		if (progressElem) {
			// @ts-expect-error: this id ad-hoc addition
			if (progressElem.value != pos && !progressElem.isSeeking) {
				progressElem.value = pos;
			}
			if (progressElem.max != pp.duration) {
				progressElem.max = pp.duration;
			}
		}
	};

	document.addEventListener('visibilitychange', () => {
		if (document.visibilityState === 'visible') {
			updateProgress();
		}
	});

	const updateProgressLoop = () => {
		if (document.visibilityState === 'visible') {
			updateProgress();
		}
		window.requestAnimationFrame(updateProgressLoop);
	};

	updateProgressLoop();

	window.document.addEventListener(
		'keydown',
		(e: Event) => {
			const ev = e as KeyboardEvent;
			if (ev.code !== 'Space') {
				return;
			}
			var target = e.target;
			if (target && target instanceof HTMLInputElement) {
				return;
			}
			ev.preventDefault();
			const ps = get(playerState);
			if (ps === PlayerState.Paused) {
				playerControl.play();
			} else {
				playerControl.pause();
			}
		},
		false
	);
</script>

<div class="flex w-full p-2 max-lg:flex-col">
	<div class="flex min-w-0 flex-1 flex-row items-center gap-2">
		{#if current}
			<div class="m-0 p-0 size-24 min-w-24">
				<div class="tooltip tooltip-top tooltip-start">
					<div class="tooltip-content">
						<img alt={current.album_name} src={current.cover_art} />
					</div>
					<img
						class="size-24 min-w-24 border border-accent"
						alt={current.album_name}
						src={current.cover_art}
					/>
				</div>
			</div>
			<div class="flex min-w-0 flex-1 flex-col">
				<Marquee>
					<div class="cursor-default truncate text-xl text-ellipsis">
						{current.title}
					</div>
				</Marquee>
				<Marquee>
					<div class="cursor-default truncate text-xl text-ellipsis opacity-60">
						{current.album_name}
					</div>
				</Marquee>
				<Marquee>
					<div class="cursor-default truncate text-xl text-ellipsis opacity-60">
						{current.display_artist}
					</div>
				</Marquee>
			</div>
		{/if}
	</div>
	<div class="flex flex-1 flex-col gap-2 p-2">
		<div class="flex flex-row items-center gap-2">
			<span id={ELEM_ID_ELAPSED_LABEL} class="cursor-default font-mono text-xl">00:00</span>
			{#if $playerState === PlayerState.Waiting}
				<input type="range" class="range flex-1 range-primary" value="0" min="0" max="0" />
			{:else}
				<input
					oninput={(ev) => {
						const target = ev?.target;
						if (!target || !(target instanceof HTMLInputElement)) {
							return;
						}

						// @ts-expect-error: this id ad-hoc addition
						target.isSeeking = true;
					}}
					onchange={(ev) => {
						const target = ev?.target;
						if (!target || !(target instanceof HTMLInputElement)) {
							return;
						}

						// @ts-expect-error: this id ad-hoc addition
						target.isSeeking = false;
						playerControl.seek(Number(target.value));
					}}
					type="range"
					class="range flex-1 range-primary"
					id={PLAYER_PROGRESS_ID}
					value="0"
				/>
			{/if}
			<span id={ELEM_ID_DURATION_LABEL} class="cursor-default font-mono text-xl">00:00</span>
		</div>
		<div class="flex items-center justify-center gap-2">
			<button class="btn btn-circle btn-neutral" onclick={() => playerControl.skipPrevious()}>
				<Icon class="text-xl">skip_previous</Icon>
			</button>
			{#if $playerState === PlayerState.Paused}
				<button class="btn btn-circle btn-primary btn-xl" onclick={() => playerControl.play()}>
					<Icon class="text-4xl">play_arrow</Icon>
				</button>
			{:else if $playerState === PlayerState.Waiting}
				<button
					class="btn btn-circle btn-primary btn-xl"
					onclick={() => playerControl.pause()}
					aria-label="Waiting"
				>
					<span class="loading loading-xl loading-spinner"></span>
				</button>
			{:else}
				<button class="btn btn-circle btn-primary btn-xl" onclick={() => playerControl.pause()}>
					<Icon class="text-4xl">pause</Icon>
				</button>
			{/if}
			<button class="btn btn-circle btn-neutral" onclick={() => playerControl.skipNext()}>
				<Icon class="text-xl">skip_next</Icon>
			</button>
		</div>
	</div>
	<div class="flex-1"></div>
</div>
