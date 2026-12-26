<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
<!-- Copyright (C) 2025-2026 lin-snow -->
<template>
  <Teleport to="body">
    <TransitionRoot :show="visible" as="template">
      <Dialog class="relative z-5000" @close="visible = false">
        <TransitionChild
          enter="duration-300 ease-out"
          enter-from="opacity-0"
          enter-to="opacity-100"
          leave="duration-200 ease-in"
          leave-from="opacity-100"
          leave-to="opacity-0"
        >
          <div class="fixed inset-0 bg-black/30" aria-hidden="true" />
        </TransitionChild>

        <div class="fixed inset-0 overflow-y-auto">
          <div class="flex min-h-full items-center justify-center p-4">
            <TransitionChild
              enter="duration-300 ease-out"
              enter-from="opacity-0 scale-95"
              enter-to="opacity-100 scale-100"
              leave="duration-200 ease-in"
              leave-from="opacity-100 scale-100"
              leave-to="opacity-0 scale-95"
            >
              <DialogPanel class="share-dialog">
                <header class="share-dialog__head">
                  <DialogTitle class="share-dialog__title">
                    {{ t('echoDetail.shareAsImage') }}
                  </DialogTitle>
                  <button
                    type="button"
                    class="share-dialog__close"
                    :aria-label="t('echoDetail.shareImageClose')"
                    @click="visible = false"
                  >
                    <Close class="w-4 h-4" />
                  </button>
                </header>

                <div class="share-dialog__preview">
                  <img v-if="previewUrl" :src="previewUrl" :alt="t('echoDetail.shareAsImage')" />
                  <div v-else class="share-dialog__loading">
                    <TheLoadingIndicator size="sm" :label="t('echoDetail.shareImageGenerating')" />
                  </div>
                </div>

                <div class="share-dialog__footer">
                  <label class="share-option">
                    <input v-model="showQr" type="checkbox" class="share-option__input" />
                    <span>{{ t('echoDetail.shareImageOptionQr') }}</span>
                  </label>
                  <button
                    type="button"
                    class="share-action"
                    :disabled="!imageBlob"
                    @click="handleCopyImage"
                  >
                    {{ t('echoDetail.shareImageCopy') }}
                  </button>
                </div>
              </DialogPanel>
            </TransitionChild>
          </div>
        </div>
      </Dialog>
    </TransitionRoot>

    <!-- Off-screen card rendered into a PNG by modern-screenshot. -->
    <div ref="captureHost" class="share-capture-host" aria-hidden="true">
      <ShareEchoCard
        v-if="captureEcho"
        :echo="captureEcho"
        :show-qr="captureQr"
        :qr-data-url="qrDataUrl"
      />
    </div>
  </Teleport>
</template>

<script setup lang="ts">
import { computed, nextTick, ref, watch } from 'vue'
import { Dialog, DialogPanel, DialogTitle, TransitionChild, TransitionRoot } from '@headlessui/vue'
import { useI18n } from 'vue-i18n'
import QRCode from 'qrcode'
import { domToBlob } from 'modern-screenshot'
import Close from '@/components/icons/close.vue'
import TheLoadingIndicator from '@/components/common/TheLoadingIndicator.vue'
import ShareEchoCard from '@/components/advanced/echo/cards/ShareEchoCard.vue'
import { preloadMarkdown } from '@/editor/core/loader'
import { theToast } from '@/utils/toast'

type Echo = App.Api.Ech0.Echo

const props = defineProps<{
  echo: Echo
}>()

const visible = defineModel<boolean>({ default: false })

const { t } = useI18n()

const showQr = ref(false)
const previewUrl = ref('')
const imageBlob = ref<Blob | null>(null)
const generating = ref(false)
const captureEcho = ref<Echo | null>(null)
const captureHost = ref<HTMLElement | null>(null)
const captureQr = ref(false)
const qrDataUrl = ref('')

const shareUrl = computed(() => `${window.location.origin}/echo/${props.echo.id}`)

// QR images need concrete colors: resolve a theme CSS variable through a 1x1
// canvas, because computed values may come back as oklch().
const resolveThemeHex = (name: string, fallback: string) => {
  try {
    const raw = getComputedStyle(document.documentElement).getPropertyValue(name).trim()
    if (!raw) return fallback
    const canvas = document.createElement('canvas')
    canvas.width = 1
    canvas.height = 1
    const ctx = canvas.getContext('2d')
    if (!ctx) return fallback
    ctx.fillStyle = fallback
    ctx.fillStyle = raw
    ctx.fillRect(0, 0, 1, 1)
    const [r, g, b] = ctx.getImageData(0, 0, 1, 1).data
    return `#${[r, g, b].map((v) => v.toString(16).padStart(2, '0')).join('')}`
  } catch {
    return fallback
  }
}

const revokePreview = () => {
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
  previewUrl.value = ''
}

const ensureQr = async () => {
  const dark = resolveThemeHex('--color-text-primary', '#000000')
  const light = resolveThemeHex('--color-bg-surface', '#ffffff')
  qrDataUrl.value = await QRCode.toDataURL(shareUrl.value, {
    margin: 0,
    width: 256,
    errorCorrectionLevel: 'M',
    color: { dark, light },
  })
}

const waitForImages = async (root: HTMLElement) => {
  const images = Array.from(root.querySelectorAll('img'))
  await Promise.all(
    images.map(
      (img) =>
        new Promise<void>((resolve) => {
          if (img.complete) return resolve()
          img.addEventListener('load', () => resolve(), { once: true })
          img.addEventListener('error', () => resolve(), { once: true })
        }),
    ),
  )
}

let pending = false

const generate = async () => {
  if (!visible.value) return
  if (generating.value) {
    pending = true
    return
  }
  generating.value = true
  pending = false
  captureQr.value = showQr.value
  try {
    // The markdown renderer swaps raw text for HTML asynchronously when its
    // core is not loaded yet; preload so the captured card has final markup.
    await preloadMarkdown()
    if (captureQr.value) await ensureQr()
    captureEcho.value = props.echo
    await nextTick()
    await document.fonts.ready
    const host = captureHost.value
    const card = host?.firstElementChild as HTMLElement | null
    if (!card) throw new Error('share card not mounted')
    await waitForImages(card)
    await nextTick()
    const blob = await domToBlob(card, { scale: 2, type: 'image/png' })
    if (!blob) throw new Error('share card capture failed')
    if (!visible.value) return
    revokePreview()
    previewUrl.value = URL.createObjectURL(blob)
    imageBlob.value = blob
  } catch {
    if (visible.value) theToast.error(String(t('echoDetail.shareImageFailed')))
  } finally {
    generating.value = false
    captureEcho.value = null
    if (pending) {
      pending = false
      void generate()
    }
  }
}

const handleCopyImage = async () => {
  const blob = imageBlob.value
  if (!blob) return
  try {
    if (!navigator.clipboard?.write || typeof ClipboardItem === 'undefined') {
      throw new Error('clipboard image write unsupported')
    }
    await navigator.clipboard.write([new ClipboardItem({ 'image/png': Promise.resolve(blob) })])
    theToast.success(String(t('echoDetail.shareImageCopied')))
  } catch {
    theToast.error(String(t('echoDetail.shareImageCopyFailed')))
  }
}

watch(visible, (open) => {
  if (open) {
    showQr.value = false
    imageBlob.value = null
    revokePreview()
    void generate()
  } else {
    pending = false
    revokePreview()
    imageBlob.value = null
  }
})

watch(showQr, () => {
  if (visible.value) void generate()
})
</script>

<style scoped>
.share-dialog {
  width: 100%;
  max-width: 420px;
  border-radius: var(--radius-lg);
  background: var(--dialog-bg-color);
  padding: 18px;
  box-shadow:
    0 0 0 1px var(--color-border-subtle),
    var(--shadow-md);
  text-align: left;
}

.share-dialog__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.share-dialog__title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--dialog-title-color);
}

.share-dialog__close {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  flex: none;
  border-radius: 9999px;
  color: var(--color-text-muted);
  transition:
    color 150ms ease,
    background-color 150ms ease;
}

.share-dialog__close:hover {
  color: var(--color-text-primary);
  background: var(--color-bg-muted);
}

.share-dialog__close:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--color-border-strong);
}

.share-dialog__preview {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 14px;
  padding: 12px;
  min-height: 180px;
  border-radius: var(--radius-md);
  background: var(--color-bg-muted);
  overflow: hidden;
}

.share-dialog__preview img {
  display: block;
  max-width: 100%;
  max-height: min(52vh, 380px);
  width: auto;
  height: auto;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-sm);
}

.share-dialog__loading {
  display: flex;
  align-items: center;
  justify-content: center;
}

.share-dialog__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-top: 12px;
}

.share-option {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: var(--color-text-secondary);
  cursor: pointer;
  user-select: none;
}

.share-option__input {
  width: 14px;
  height: 14px;
  margin: 0;
  accent-color: var(--color-accent);
  cursor: pointer;
}

.share-option__input:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--color-border-strong);
}

.share-action {
  flex: none;
  margin-left: auto;
  padding: 0.34rem 0.9rem;
  border: none;
  border-radius: var(--radius-sm);
  background: var(--color-text-primary);
  color: var(--color-bg-canvas);
  font-size: 0.78rem;
  font-weight: 600;
  white-space: nowrap;
  cursor: pointer;
  transition: opacity 0.15s ease;
}

.share-action:hover {
  opacity: 0.9;
}

.share-action:focus-visible {
  outline: 1px solid var(--color-text-muted);
  outline-offset: 2px;
  border-radius: 4px;
}

.share-action:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.share-capture-host {
  position: fixed;
  top: 0;
  left: -10000px;
  z-index: -1;
  pointer-events: none;
}
</style>
