<script lang="ts">
	import { getDAL, type AlbumItem } from '$lib/database.svelte';
	import { playerControl, playQueue } from '$lib/player-service.svelte';
	import { get } from 'svelte/store';
	import SvelteVirtualList from '@humanspeak/svelte-virtual-list';
	import LazyImage from './lazy-image.svelte';
	import { detectTextDirection } from '$lib/isrtl';
	import Icon from './icon.svelte';

	let { albums, coverSize }: { albums: AlbumItem[]; coverSize: number } = $props();

	function formatAlbumDuration(seconds: number): string {
		const minutes = Math.floor(seconds / 60);
		const remainingSeconds = seconds % 60;
		return `${minutes.toString().padStart(2, '0')}:${remainingSeconds.toString().padStart(2, '0')}`;
	}

	let dal = getDAL();

	async function playAlbum(album: AlbumItem) {
		playerControl.playlistClear();
		await appendAlbum(album);
		playerControl.play(0);
	}

	async function queueAlbum(album: AlbumItem) {
		playerControl.playlistInsert(await dal.albumSongs(album.id), get(playQueue).currentTrack + 1);
	}

	async function appendAlbum(album: AlbumItem) {
		await playerControl.playlistInsert(await dal.albumSongs(album.id));
	}

	let w = $state(1);
	let elementsPerRow = $derived(Math.max(1, Math.floor(w / coverSize)));
	let regroupedAlbums: AlbumItem[][] = $state([]);
	let padding = $state(0);
	$effect(() => {
		const result = [];
		for (let i = 0; i < albums.length; i += elementsPerRow) {
			result.push(albums.slice(i, i + elementsPerRow));
		}
		regroupedAlbums = result;
		padding = (w - elementsPerRow * coverSize) / 2;
		console.log(`${w} - ${elementsPerRow} * ${coverSize} = ${padding}`);
	});
</script>

<div bind:clientWidth={w} class="h-1/1" style="padding-left: {padding}px">
	<SvelteVirtualList
		items={regroupedAlbums}
		itemKey={(row) => row.map((i) => i.id).join()}
		defaultEstimatedItemHeight={coverSize}
		loadMoreThreshold={1}
		bufferSize={4}
	>
		{#snippet renderItem(row)}
			<div class="flex flex-row">
				{#each row as album, _index (album.id)}
					<div
						class="group image-full rounded-none bg-cover bg-center bg-no-repeat"
						style={`max-width: ${coverSize}px;`}
					>
						<figure class="figure backdrop-blur-xl">
							<LazyImage
								class="peer/lazy object-contain text-transparent filter-none"
								style={`min-width:${coverSize}px;min-height:${coverSize}px;max-width:${coverSize}px;max-height:${coverSize}px`}
								src={album.cover_art}
								alt={album.name}
								onload={(img, blob) => {
									const parent = img.closest('.group') as HTMLDivElement;
									if (!parent) {
										return;
									}

									parent.style.backgroundImage = `url(${blob})`;
								}}
							/>
						</figure>
						<div
							class="card-body hidden cursor-default rounded-md p-2 group-hover:flex [.figure:has([data-status='loading'])~&]:flex"
							style={`max-width: ${coverSize}px; min-height:${coverSize}`}
						>
							<div
								class="justify-start rounded-md border border-white/80 bg-black/50 p-2 backdrop-blur-md"
							>
								<table
									class="w-1/1 table-fixed"
									style={`direction: ${detectTextDirection(album.display_artist)}`}
								>
									<tbody class="text-white drop-shadow-[0_1px_1px_rgba(0,0,0,0.9)]">
										<tr>
											<td class="w-7"><Icon class="text-2xl">artist</Icon></td>
											<td class="w-1/1">
												<div class="ps-1">{album.display_artist}</div>
											</td>
										</tr>
										<tr>
											<td class="w-7"><Icon class="text-2xl">album</Icon></td>
											<td class="w1/1">
												<div class="ps-1">{album.name}</div>
											</td>
										</tr>
									</tbody>
								</table>
							</div>
							<div class="flex-1 justify-center"></div>
							<div class="hidden items-center gap-1 p-2 group-hover:flex">
								<div class="tooltip" data-tip="Play">
									<button
										class="btn btn-square border border-white/80 btn-primary"
										onclick={() => playAlbum(album)}
									>
										<span class="material-symbols-outlined align-middle">play_arrow</span>
									</button>
								</div>
								<div class="tooltip" data-tip="Queue">
									<button
										class="btn btn-square border border-white/80 btn-neutral"
										onclick={() => queueAlbum(album)}
									>
										<span class="material-symbols-outlined align-middle">playlist_play</span>
									</button>
								</div>
								<div class="tooltip" data-tip="Append">
									<button
										class="btn btn-square border border-white/80 btn-neutral"
										onclick={() => appendAlbum(album)}
									>
										<span class="material-symbols-outlined align-middle">playlist_add</span>
									</button>
								</div>
								<div class="flex-1"></div>
								<div class="flex flex-col gap-1">
									<div class="badge w-1/1 justify-start border border-white/80">
										<span class="material-symbols-outlined align-middle text-sm!">music_note</span>
										{album.song_count}
									</div>
									<div class="badge w-1/1 justify-start border border-white/80">
										<span class="material-symbols-outlined align-middle text-sm!">hourglass</span>
										{formatAlbumDuration(album.duration)}
									</div>
								</div>
							</div>
						</div>
					</div>
				{/each}
			</div>
		{/snippet}
	</SvelteVirtualList>
</div>
