<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
<!-- Copyright (C) 2025-2026 lin-snow -->
<template>
  <div class="share-card">
    <header class="share-card__head">
      <img class="share-card__avatar" :src="logoSrc" alt="" crossorigin="anonymous" />
      <div class="share-card__identity">
        <div class="share-card__name">
          <span class="share-card__site-name">{{ siteName }}</span>
          <span class="share-card__verified">
            <Verified />
          </span>
        </div>
        <span class="share-card__username">@{{ echo.username }}</span>
      </div>
    </header>

    <div class="share-card__body">
      <TheMdPreview :content="echo.content" />
      <div v-if="clipped" class="share-card__fade" aria-hidden="true"></div>
    </div>

    <div
      v-if="images.length"
      class="share-card__media"
      :class="{ 'is-single': images.length === 1 }"
    >
      <img v-for="(src, index) in images" :key="index" :src="src" alt="" crossorigin="anonymous" />
    </div>

    <footer class="share-card__foot">
      <div class="share-card__meta">
        <time class="share-card__date">{{ dateText }}</time>
        <span v-for="tag in tags" :key="tag.id" class="share-card__tag">#{{ tag.name }}</span>
      </div>
      <span v-if="props.showQr && props.qrDataUrl" class="share-card__qr">
        <img :src="props.qrDataUrl" alt="" />
      </span>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { storeToRefs } from 'pinia'
import Verified from '@/components/icons/verified.vue'
import { TheMdPreview } from '@/components/advanced/md'
import { useSettingStore } from '@/stores'
import { resolveAvatarUrl } from '@/service/request/shared'
import { formatDateTime, getFileUrl } from '@/utils/other'
import { getEchoImages } from '@/utils/echo'

type Echo = App.Api.Ech0.Echo

const props = defineProps<{
  echo: Echo
  showQr?: boolean
  qrDataUrl?: string
}>()

const settingStore = useSettingStore()
const { SystemSetting } = storeToRefs(settingStore)

const siteName = computed(() => SystemSetting.value?.server_name || 'Ech0')
const logoSrc = computed(() => resolveAvatarUrl(SystemSetting.value?.server_logo))
const dateText = computed(() => formatDateTime(props.echo.created_at))
const tags = computed(() => props.echo.tags ?? [])
const images = computed(() =>
  getEchoImages(props.echo)
    .slice(0, 2)
    .map((file) => getFileUrl(file))
    .filter(Boolean),
)

// The body is capped at a fixed height; long content fades out at the bottom.
const CLIP_LIMIT = 420
const clipped = computed(() => (props.echo.content?.length ?? 0) > CLIP_LIMIT)
</script>

<style scoped>
.share-card {
  box-sizing: border-box;
  width: 375px;
  padding: 20px;
  border-radius: 18px;
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border-subtle);
  color: var(--color-text-primary);
  overflow: hidden;
}

.share-card__head {
  display: flex;
  align-items: center;
  gap: 10px;
}

.share-card__avatar {
  flex: none;
  width: 44px;
  height: 44px;
  border-radius: 9999px;
  object-fit: cover;
  border: 1px solid var(--color-border-subtle);
}

.share-card__identity {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.share-card__name {
  display: flex;
  align-items: center;
  gap: 4px;
}

.share-card__site-name {
  font-size: 15px;
  font-weight: 700;
  line-height: 1.3;
  color: var(--color-text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.share-card__verified {
  flex: none;
  display: inline-flex;
  align-items: center;
}

.share-card__verified :deep(img) {
  width: 14px;
  height: 14px;
}

.share-card__username {
  font-size: 12px;
  line-height: 1.4;
  color: var(--color-text-muted);
}

.share-card__body {
  position: relative;
  margin-top: 14px;
  max-height: 520px;
  overflow: hidden;
  font-size: 15px;
  line-height: 1.75;
}

.share-card__fade {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 64px;
  background: linear-gradient(to bottom, transparent, var(--color-bg-surface));
  pointer-events: none;
}

.share-card__media {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 6px;
  margin-top: 12px;
}

.share-card__media.is-single {
  grid-template-columns: minmax(0, 1fr);
}

.share-card__media img {
  display: block;
  width: 100%;
  height: 110px;
  object-fit: cover;
  border-radius: 10px;
}

.share-card__media.is-single img {
  height: 190px;
}

.share-card__foot {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 12px;
  margin-top: 16px;
  padding-top: 12px;
  border-top: 1px solid var(--color-border-subtle);
  font-family: var(--font-family-mono);
  font-size: 11px;
  line-height: 1.4;
  color: var(--color-text-muted);
}

.share-card__meta {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px 10px;
}

.share-card__tag {
  color: var(--color-text-secondary);
}

.share-card__qr {
  flex: none;
  display: block;
  padding: 4px;
  border-radius: 8px;
  line-height: 0;
}

.share-card__qr img {
  display: block;
  width: 64px;
  height: 64px;
}
</style>
