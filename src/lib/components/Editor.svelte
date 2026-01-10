<script lang="ts">
	import { LOGO } from '$lib/logo';
	import { oneDarkTheme } from '$lib/theme';
	import { vim } from '@replit/codemirror-vim';
	import { basicSetup, EditorView } from 'codemirror';
	import { onMount } from 'svelte';

	let container = $state<HTMLDivElement>();
	let editorView = $state<EditorView>();

	const fullHeightTheme = EditorView.theme({
		'&': {
			height: '100%',
			fontFamily: 'Fira Code',
			fontFeatureSettings: '"liga" 1, "calt" 1',
			fontSize: '14px'
		},
		'.cm-scroller': {
			overflow: 'auto'
		}
	});

	onMount(() => {
		editorView = new EditorView({
			parent: container,
			doc: LOGO,
			extensions: [basicSetup, vim(), fullHeightTheme, oneDarkTheme]
		});

		return () => {
			editorView!.destroy();
		};
	});
</script>

<div class="h-screen w-full" bind:this={container}></div>
