<script lang="ts">
	import { onMount } from 'svelte';
	import ExternalLink from '@lucide/svelte/icons/external-link';
	import LoaderCircle from '@lucide/svelte/icons/loader-circle';
	import Save from '@lucide/svelte/icons/save';
	import ShieldX from '@lucide/svelte/icons/shield-x';
	import X from '@lucide/svelte/icons/x';
	import { getConfig, getDetect, openExternal, putConfig } from '#lib/api.ts';
	import { showModalDialog } from '#lib/dialog.ts';
	import { t } from '#lib/i18n.svelte.ts';
	import {
		applyProjectDraft,
		FALLBACK_AGENTS,
		hasProject,
		projectDraft,
		releaseProblem,
		type ProjectDraft
	} from '#lib/project-config.ts';
	import type { ConfigPayload, DetectPayload } from '#lib/types.ts';
	import { cn } from '#lib/utils.ts';
	import Button from '#lib/components/ui/button.svelte';
	import Input from '#lib/components/ui/input.svelte';
	import Select from '#lib/components/ui/select.svelte';

	// One project's overrides, as a dialog over the projects list: the global
	// settings dialog keeps the shared keys, and this form owns only the keys of
	// the repo passed in. Mounted per open, so switching projects never reuses a
	// stale draft.

	const LANGUAGE_OPTIONS = [
		{ value: '', label: 'settings.agentFollowGlobal' },
		{ value: 'auto', label: 'settings.languageAuto' },
		{ value: 'zh', label: 'settings.languageZH' },
		{ value: 'en', label: 'settings.languageEN' }
	] as const;

	let {
		repo,
		onClose,
		onSaved
	}: { repo: string; onClose: () => void; onSaved?: () => void } = $props();

	let configDoc = $state<Record<string, unknown>>({});
	let configDefaults = $state<Record<string, unknown>>({});
	let draft = $state<ProjectDraft | null>(null);
	let agents = $state<{ id: string; version?: string }[]>([]);
	let models = $state<string[]>([]);

	let loading = $state(true);
	let saving = $state(false);
	let missing = $state(false);
	let error = $state('');
	let notice = $state('');

	let dialog = $state<HTMLDialogElement | null>(null);

	$effect(() => {
		if (!dialog) return;
		return showModalDialog(dialog);
	});

	let globalAgent = $derived(
		String(configDoc.codingAgent ?? configDefaults.codingAgent ?? 'opencode')
	);
	let globalModel = $derived(String(configDoc.model ?? configDefaults.model ?? ''));

	let agentOptions = $derived.by(() => {
		const installed: { id: string; version?: string }[] = agents.length ? agents : FALLBACK_AGENTS;
		const options = installed.map((agent) => ({
			value: agent.id,
			label: agent.version ? agent.id + ' · ' + agent.version : agent.id
		}));
		const own = draft?.agent ?? '';
		if (own && !options.some((option) => option.value === own)) {
			options.push({ value: own, label: own });
		}
		return [{ value: '', label: t('settings.agentFollowGlobal') }, ...options];
	});
	let languageOptions = $derived(
		LANGUAGE_OPTIONS.map((option) => ({ value: option.value, label: t(option.label) }))
	);

	function message(err: unknown): string {
		return err instanceof Error ? err.message : String(err);
	}

	function close(): void {
		dialog?.close();
	}

	function applyPayload(data: ConfigPayload): void {
		configDoc = data.config || {};
		configDefaults = data.defaults || {};
		missing = !repo || !hasProject(configDoc.repos, repo);
		draft = missing ? null : projectDraft(configDoc.repos, repo, configDefaults);
	}

	async function detectModels(): Promise<void> {
		try {
			const params = new URLSearchParams({ agent: draft?.agent || globalAgent });
			const data = (await getDetect(params)) as DetectPayload;
			agents = data.agents || [];
			models = data.models || [];
		} catch {
			/* the selects keep their fallback list */
		}
	}

	async function load(): Promise<void> {
		loading = true;
		error = '';
		try {
			applyPayload((await getConfig()) as ConfigPayload);
		} catch (err) {
			error = t('projects.configLoadFailed', { msg: message(err) });
		} finally {
			loading = false;
		}
	}

	// Saving restarts the daemon, so the listener answers with a connection
	// error for a moment. Retry instead of showing a daemon-down error for the
	// save the user just made; then re-seed the form from the new process.
	async function reloadAfterRestart(): Promise<boolean> {
		for (let attempt = 0; attempt < 60; attempt++) {
			await new Promise((resolve) => setTimeout(resolve, 1000));
			try {
				applyPayload((await getConfig()) as ConfigPayload);
				return true;
			} catch {
				/* still restarting */
			}
		}
		return false;
	}

	async function save(event: SubmitEvent): Promise<void> {
		event.preventDefault();
		if (!draft || !repo) return;
		const problem = releaseProblem(draft);
		if (problem) {
			error = t(problem);
			notice = '';
			return;
		}
		const doc = JSON.parse(JSON.stringify(configDoc || {})) as Record<string, unknown>;
		if (!applyProjectDraft(doc, configDefaults, repo, draft)) {
			notice = t('projects.configUnchanged');
			error = '';
			return;
		}
		saving = true;
		error = '';
		notice = t('projects.saved');
		try {
			await putConfig(doc);
			if (await reloadAfterRestart()) {
				notice = t('projects.configSaved');
				onSaved?.();
			} else {
				error = t('projects.configLoadFailed', { msg: 'timeout' });
			}
		} catch (err) {
			error = t('projects.failed', { msg: message(err) });
			notice = '';
		} finally {
			saving = false;
		}
	}

	// The form renders after the config arrives, so the dialog's own focusing
	// step has already run by then; move focus to the first field explicitly
	// (and leave it on the repo link when the project is missing).
	function focusFirstField(): void {
		const field = dialog?.querySelector<HTMLElement>(
			'#project-settings-form [data-testid="project-config-agent"]'
		);
		field?.focus();
	}

	onMount(() => {
		void load().then(async () => {
			await detectModels();
			focusFirstField();
		});
	});
</script>

<dialog
	bind:this={dialog}
	class="project-dialog"
	aria-labelledby="project-settings-title"
	data-testid="project-config-dialog"
	onclose={onClose}
>
	<header
		class="sticky top-0 z-10 flex items-start gap-3 border-b bg-card px-5 py-4"
	>
		<div class="min-w-0 flex-1">
			<h2 id="project-settings-title" class="font-sans text-lg font-semibold">
				{t('projects.settingsTitle')}
			</h2>
			<p class="mt-1 flex flex-wrap items-center gap-x-2 gap-y-1 text-xs text-muted-foreground">
				<button
					type="button"
					class="inline-flex min-w-0 cursor-pointer items-center gap-1 font-mono text-sm text-foreground underline-offset-4 hover:underline"
					aria-label={t('projects.openRepo', { repo })}
					onclick={() => openExternal('https://github.com/' + repo)}
					data-testid="project-config-name"
				>
					<span class="break-all">{repo}</span>
					<ExternalLink class="size-3.5 flex-none text-muted-foreground" aria-hidden="true" />
				</button>
			</p>
		</div>
		<Button
			variant="ghost"
			size="icon"
			class="ml-auto flex-none"
			aria-label={t('projects.settingsClose')}
			onclick={close}
		>
			<X class="size-4" aria-hidden="true" />
		</Button>
	</header>

	<div class="px-5 py-4">
		{#if loading}
			<p
				class="flex items-center gap-2 py-8 text-sm text-muted-foreground"
				data-testid="project-config-loading"
			>
				<LoaderCircle class="size-4 animate-spin" aria-hidden="true" />
				{t('projects.configLoading')}
			</p>
		{:else if missing}
			<p class="py-6 text-sm text-muted-foreground" data-testid="project-config-missing">
				{t('projects.configMissing', { repo: repo || '–' })}
			</p>
		{:else if draft}
			<div data-testid="project-config-body">
				<p class="mb-3 text-sm text-muted-foreground">
					{t('projects.configSubtitle', { repo })}
				</p>
				<p
					class="mb-3 text-xs text-muted-foreground"
					data-testid="project-config-global"
				>
					{t('projects.configGlobal', {
						value: globalAgent + (globalModel ? ' · ' + globalModel : '')
					})}
				</p>

				{#if error}
					<p
						class="mb-3 flex items-start gap-2 rounded-md border border-destructive/40 bg-destructive/5 px-3 py-2 text-sm text-destructive"
						role="alert"
						data-testid="project-config-error"
					>
						<ShieldX class="mt-0.5 size-4 flex-none" aria-hidden="true" />
						<span>{error}</span>
					</p>
				{/if}

				<form
					id="project-settings-form"
					class="flex flex-col gap-3"
					autocomplete="off"
					onsubmit={save}
					data-testid="project-config-form"
				>
					<div class="flex flex-wrap gap-3">
						<div class="flex min-w-[150px] flex-1 flex-col gap-1">
							<span class="text-xs tracking-[0.04em] text-muted-foreground">
								{t('settings.agent')}
							</span>
							<Select
								options={agentOptions}
								label={t('settings.agent')}
								testid="project-config-agent"
								bind:value={draft.agent}
							/>
						</div>
						<label class="flex min-w-[150px] flex-1 flex-col gap-1">
							<span class="text-xs tracking-[0.04em] text-muted-foreground">
								{t('settings.model')}
							</span>
							<Input
								list="project-config-models"
								spellcheck="false"
								placeholder={globalModel
									? t('settings.repoFollowWith', { value: globalModel })
									: t('settings.repoModelHint')}
								data-testid="project-config-model"
								bind:value={draft.model}
							/>
							<datalist id="project-config-models">
								{#each models as model (model)}
									<option value={model}></option>
								{/each}
							</datalist>
						</label>
						<div class="flex min-w-[140px] flex-1 flex-col gap-1">
							<span class="text-xs tracking-[0.04em] text-muted-foreground">
								{t('settings.language')}
							</span>
							<Select
								options={languageOptions}
								label={t('settings.language')}
								testid="project-config-language"
								bind:value={draft.language}
							/>
						</div>
					</div>

					<div class="rounded-lg border p-3" data-testid="project-config-release">
						<div class="flex flex-wrap items-baseline gap-2.5">
							<span class="text-xs tracking-[0.04em] text-muted-foreground">
								{t('settings.release')}
							</span>
							<small class="text-xs text-muted-foreground">{t('settings.releaseHint')}</small>
						</div>
						<div class="mt-2 flex flex-wrap items-end gap-2.5">
							<label class="flex items-center gap-1.5 pb-1 text-2xs text-muted-foreground">
								<input
									type="checkbox"
									class="accent-phase-work"
									data-testid="project-config-release-enabled"
									bind:checked={draft.releaseEnabled}
								/>
								{t('settings.releaseEnabled')}
							</label>
							<label class="flex items-center gap-1.5 pb-1 text-2xs text-muted-foreground">
								<input
									type="checkbox"
									class="accent-phase-work"
									data-testid="project-config-release-vprefix"
									bind:checked={draft.releaseVPrefix}
								/>
								{t('settings.releaseVPrefix')}
							</label>
							<label class="flex flex-col gap-1 text-2xs tracking-[0.03em] text-muted-foreground">
								{t('settings.releaseInterval')}
								<input
									type="number"
									min="1"
									step="1"
									class="h-9 w-20 rounded-md border border-input bg-transparent px-2 text-sm"
									data-testid="project-config-release-interval"
									bind:value={draft.releaseInterval}
								/>
							</label>
							<label class="flex flex-col gap-1 text-2xs tracking-[0.03em] text-muted-foreground">
								{t('settings.releaseTime')}
								<input
									type="time"
									class="h-9 w-[7.5rem] rounded-md border border-input bg-transparent px-2 text-sm"
									data-testid="project-config-release-time"
									bind:value={draft.releaseTime}
								/>
							</label>
						</div>
					</div>
				</form>
			</div>
		{/if}
	</div>

	<footer
		class="sticky bottom-0 z-10 flex flex-wrap items-center gap-2 border-t bg-card px-5 py-3"
	>
		{#if draft && !loading}
			<Button
				type="submit"
				form="project-settings-form"
				variant="default"
				disabled={saving}
				data-testid="project-config-save"
			>
				<Save class="size-4" aria-hidden="true" />
				{saving ? t('settings.saving') : t('settings.save')}
			</Button>
		{/if}
		<Button variant="outline" onclick={close}>{t('projects.close')}</Button>
		<span
			class={cn('ml-auto text-xs text-muted-foreground', notice && 'text-phase-done')}
			role="status"
			aria-live="polite"
			data-testid="project-config-notice"
		>
			{notice}
		</span>
	</footer>
</dialog>

<style>
	.project-dialog {
		inline-size: min(760px, 94vw);
		max-inline-size: none;
		max-block-size: min(88dvh, 760px);
		margin: auto;
		padding: 0;
		border: 1px solid var(--border);
		border-radius: var(--radius-lg);
		background: var(--card);
		color: var(--card-foreground);
		box-shadow: var(--shadow-float);
		/* The page behind a modal must not scroll when the dialog reaches its
		   end; overscroll-behavior on the dialog and its backdrop traps it. */
		overscroll-behavior: contain;
	}

	.project-dialog::backdrop {
		background: oklch(0 0 0 / 0.5);
		backdrop-filter: blur(2px);
		overflow: hidden;
		overscroll-behavior: contain;
	}
</style>
