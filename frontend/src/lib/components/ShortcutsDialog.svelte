<script lang="ts">
  // Curated keyboard-shortcut cheat sheet, toggled with Ctrl+? / Ctrl+/ from
  // App.svelte's global keydown handler. Deliberately a one-screen subset of
  // the ~60 chords in docs/KEYBOARD_SHORTCUTS.md — the footer links out to the
  // full reference. When rebinding any of these, update that doc too; it is
  // the authoritative list and this table is a hand-picked view of it.
  import * as Dialog from '$lib/components/ui/dialog'
  import { dialogGuardOpen, dialogGuardClose } from '$lib/stores/dialogGuard'
  import { _ } from '$lib/i18n'
  // @ts-ignore - wailsjs path
  import { OpenURL } from '../../../wailsjs/go/app/App.js'

  interface Props {
    open: boolean
  }

  let { open = $bindable(false) }: Props = $props()

  const REFERENCE_URL = 'https://github.com/hkdb/aerion/blob/main/docs/KEYBOARD_SHORTCUTS.md'

  interface Shortcut {
    keys: string[]
    labelKey: string
  }

  interface ShortcutGroup {
    titleKey: string
    shortcuts: Shortcut[]
  }

  // Key caps are literal, not translated — modifier names are printed on the
  // hardware. Only the action descriptions go through i18n. A single `keys`
  // entry containing a slash (e.g. '←/→') is one cap offering two
  // interchangeable keys.
  const GROUPS: ShortcutGroup[] = [
    {
      titleKey: 'shortcutsHelp.groups.compose',
      shortcuts: [
        { keys: ['Ctrl', 'N'], labelKey: 'shortcutsHelp.labels.newMessage' },
        { keys: ['Ctrl', 'R'], labelKey: 'shortcutsHelp.labels.reply' },
        { keys: ['Ctrl', 'Shift', 'R'], labelKey: 'shortcutsHelp.labels.replyAll' },
        { keys: ['Ctrl', 'F'], labelKey: 'shortcutsHelp.labels.forward' },
      ],
    },
    {
      titleKey: 'shortcutsHelp.groups.navigation',
      shortcuts: [
        { keys: ['Alt', '←/→'], labelKey: 'shortcutsHelp.labels.focusPane' },
        { keys: ['Alt', '↑/↓'], labelKey: 'shortcutsHelp.labels.folderNav' },
        { keys: ['J/K'], labelKey: 'shortcutsHelp.labels.listNav' },
        { keys: ['Enter'], labelKey: 'shortcutsHelp.labels.openConversation' },
      ],
    },
    {
      titleKey: 'shortcutsHelp.groups.actions',
      shortcuts: [
        { keys: ['S'], labelKey: 'shortcutsHelp.labels.star' },
        { keys: ['Ctrl', 'K'], labelKey: 'shortcutsHelp.labels.archive' },
        { keys: ['Del'], labelKey: 'shortcutsHelp.labels.trash' },
        { keys: ['Ctrl', 'U'], labelKey: 'shortcutsHelp.labels.markRead' },
      ],
    },
    {
      titleKey: 'shortcutsHelp.groups.searchSync',
      shortcuts: [
        { keys: ['Ctrl', 'S'], labelKey: 'shortcutsHelp.labels.focusSearch' },
        { keys: ['Ctrl', 'Shift', 'A'], labelKey: 'shortcutsHelp.labels.syncAll' },
        { keys: ['Ctrl', 'Tab'], labelKey: 'shortcutsHelp.labels.switchExtension' },
      ],
    },
  ]

  // Activate the dialog guard while open: suppresses background refreshes and
  // keeps global shortcuts (J/K, Ctrl+A) from driving the message list behind
  // the overlay. App.svelte's handler is bound to svelte:window, so focus
  // trapping alone would not stop them.
  $effect(() => {
    if (open) {
      dialogGuardOpen()
      return () => dialogGuardClose()
    }
  })

  // Open external links via the backend OpenURL: on Linux it tries the OpenURI
  // portal first, so links work inside the Flatpak sandbox (where xdg-open —
  // and thus Wails' BrowserOpenURL — can't reach the host browser).
  function openReference() {
    OpenURL(REFERENCE_URL).catch((err: unknown) => console.error('Failed to open URL:', err))
  }
</script>

<Dialog.Root bind:open>
  <Dialog.Content class="max-w-2xl">
    <Dialog.Header>
      <Dialog.Title>{$_('shortcutsHelp.title')}</Dialog.Title>
    </Dialog.Header>

    <div class="grid gap-x-8 gap-y-6 sm:grid-cols-2">
      {#each GROUPS as group (group.titleKey)}
        <div>
          <h3 class="mb-2 text-xs font-semibold uppercase tracking-wider text-muted-foreground">
            {$_(group.titleKey)}
          </h3>
          <ul class="space-y-1.5">
            {#each group.shortcuts as shortcut (shortcut.labelKey)}
              <li class="flex items-baseline justify-between gap-3">
                <span class="text-sm">{$_(shortcut.labelKey)}</span>
                <span class="flex shrink-0 items-center gap-1">
                  {#each shortcut.keys as key (key)}
                    <kbd class="rounded border bg-muted px-1.5 py-0.5 font-mono text-xs">{key}</kbd>
                  {/each}
                </span>
              </li>
            {/each}
          </ul>
        </div>
      {/each}
    </div>

    <div class="flex flex-wrap items-center justify-between gap-2 border-t pt-4 text-xs text-muted-foreground">
      <span>{$_('shortcutsHelp.closeHint')}</span>
      <button
        type="button"
        class="text-primary hover:underline focus:outline-none focus-visible:outline-none focus:ring-0"
        onclick={openReference}
      >
        {$_('shortcutsHelp.fullReference')} ↗
      </button>
    </div>
  </Dialog.Content>
</Dialog.Root>
