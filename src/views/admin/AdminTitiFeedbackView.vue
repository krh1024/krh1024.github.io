<!-- 2026-12-03 22:17 신고 당시 후기 원문과 논리 삭제 처리 상태 표시 -->
<!-- 2026-12-02 22:29 후기, 별점, 신고 화면의 목록과 처리 동작 연결 -->
<!-- 2026-12-02 21:30 관리자용 티티 후기 목록과 공개·숨김 화면 추가 -->
<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import api from '@/composables/useApi'
import AdminLayout from '@/layouts/AdminLayout.vue'

const props = defineProps({ section: { type: String, default: 'reviews' } })
const panels = {
    reviews: {
        title: '티티후기관리',
        item: '후기',
        filters: [
            { key: 'pending', label: '검토 대기' },
            { key: 'published', label: '공개' },
            { key: 'hidden', label: '숨김' },
        ],
    },
    ratings: {
        title: '티티별점관리',
        item: '별점',
        filters: [
            { key: 'published', label: '공개' },
            { key: 'hidden', label: '숨김' },
        ],
    },
    reports: {
        title: '티티신고관리',
        item: '신고',
        filters: [
            { key: 'pending', label: '처리 대기' },
            { key: 'handled', label: '처리 완료' },
        ],
    },
}
const panel = panels[props.section]
const endpoint = '/api/admin/titi-feedback/' + props.section
const statusLabels = { pending: '검토 대기', published: '공개', hidden: '숨김' }
const reportScopes = { review: '후기 신고', author: '작성자 신고' }

const selectedStatus = ref(panel.filters[0].key)
const entries = ref([])
const page = ref(1)
const hasMore = ref(false)
const loading = ref(true)
const loadError = ref('')
const actionError = ref('')
const notice = ref('')
const savingId = ref(null)
let listRequest
let disposed = false

function errorText(error, fallback) {
    switch (error.response?.status) {
        case 403:
            return '티티 후기 관리 권한이 없습니다.'
        case 429:
            return '요청이 많습니다. 잠시 뒤 다시 시도해 주세요.'
        case 503:
            return '티티 후기 데이터에 연결할 수 없습니다.'
        default:
            return fallback
    }
}

async function loadEntries(requestedPage = page.value) {
    listRequest?.abort()
    const request = new AbortController()
    listRequest = request
    loading.value = true
    loadError.value = ''

    try {
        const { data } = await api.get(endpoint, {
            params: { status: selectedStatus.value, page: requestedPage },
            signal: request.signal,
        })
        if (request.signal.aborted) return
        const records = data[props.section]
        if (records.length === 0 && requestedPage > 1) {
            return loadEntries(requestedPage - 1)
        }
        entries.value = records
        page.value = data.page
        hasMore.value = data.has_more
    } catch (error) {
        if (!request.signal.aborted) {
            loadError.value = errorText(error, panel.item + ' 목록을 불러오지 못했습니다.')
        }
    } finally {
        if (listRequest === request) loading.value = false
    }
}

function selectStatus(status) {
    if (selectedStatus.value === status) return
    selectedStatus.value = status
    page.value = 1
    actionError.value = ''
    notice.value = ''
    void loadEntries()
}

function actionsFor(entry) {
    if (props.section === 'ratings') {
        return entry.status === 'hidden'
            ? [{ decision: 'restore', label: '복구', notice: '별점을 다시 공개했습니다.', primary: true }]
            : [{ decision: 'hide', label: '숨김', notice: '별점을 숨겼습니다.' }]
    }
    if (props.section === 'reports') {
        if (entry.handled_at) return []
        const canRestore = entry.deletion_reason === 'report' && entry.scope === 'review'
        const keep = {
            decision: 'keep',
            label: canRestore ? '공개 가능으로 처리' : entry.status === 'hidden' ? '처리 완료' : '유지하고 완료',
            notice: '신고를 처리 완료했습니다.',
        }
        return entry.status === 'hidden' && entry.deletion_reason !== 'report'
            ? [keep]
            : [keep, { decision: 'hide', label: '숨기고 완료', notice: '후기를 숨기고 신고를 처리 완료했습니다.', primary: true }]
    }
    if (entry.status === 'hidden') return []
    const hide = { decision: 'hide', label: '숨김', notice: '후기를 숨겼습니다.' }
    return entry.status === 'pending'
        ? [{ decision: 'publish', label: '공개 승인', notice: '후기를 공개했습니다.', primary: true }, hide]
        : [hide]
}

async function moderate(entry, action) {
    if (savingId.value !== null) return
    savingId.value = entry.id
    actionError.value = ''
    notice.value = ''
    try {
        await api.patch(endpoint + '/' + entry.id, { decision: action.decision, revision: entry.revision })
        if (disposed) return
        notice.value = action.notice
        await loadEntries()
    } catch (error) {
        if (disposed) return
        if (error.response?.status === 404 || error.response?.status === 409) {
            actionError.value = '항목의 내용이나 상태가 바뀌었습니다. 새 목록에서 다시 확인해 주세요.'
            await loadEntries()
        } else {
            actionError.value = errorText(error, panel.item + ' 처리에 실패했습니다.')
        }
    } finally {
        savingId.value = null
    }
}

onMounted(() => loadEntries())
onBeforeUnmount(() => {
    disposed = true
    listRequest?.abort()
})
</script>

<template>
    <div class="titi-admin-layout">
        <AdminLayout>
            <section class="titi-admin" aria-labelledby="titi-admin-title">
                <header class="heading">
                    <h1 id="titi-admin-title">{{ panel.title }}</h1>
                    <button type="button" class="button secondary" :disabled="loading || savingId !== null" @click="loadEntries()">
                        새로고침
                    </button>
                </header>

                <nav class="filters" :aria-label="panel.item + ' 상태'">
                    <button
                        v-for="status in panel.filters"
                        :key="status.key"
                        type="button"
                        :aria-pressed="selectedStatus === status.key"
                        :disabled="savingId !== null"
                        @click="selectStatus(status.key)"
                    >
                        {{ status.label }}
                    </button>
                </nav>

                <p v-if="notice" class="notice" role="status">{{ notice }}</p>
                <p v-if="actionError" class="error" role="alert">{{ actionError }}</p>

                <div :aria-busy="loading">
                    <p v-if="loading" class="message" role="status">{{ panel.item }} 목록을 불러오는 중입니다.</p>
                    <div v-else-if="loadError" class="message">
                        <p role="alert">{{ loadError }}</p>
                        <button type="button" class="button secondary" @click="loadEntries()">다시 시도</button>
                    </div>
                    <p v-else-if="entries.length === 0" class="message">표시할 {{ panel.item }} 항목이 없습니다.</p>

                    <template v-else>
                        <ul class="review-list">
                            <li v-for="entry in entries" :key="entry.id" class="review">
                                <div class="review-header">
                                    <div>
                                        <h2>화장실 #{{ entry.restroom_id }}</h2>
                                        <p class="metadata">
                                            {{ panel.item }} #{{ entry.id }}
                                            <template v-if="section === 'reports'">
                                                · 후기 #{{ entry.feedback_id }}
                                                <span v-if="entry.created_at"> · 접수 {{ entry.created_at.slice(0, 16) }}</span>
                                            </template>
                                            <span v-else-if="entry.updated_at"> · {{ entry.updated_at.slice(0, 16) }}</span>
                                        </p>
                                    </div>
                                    <span class="review-status" :data-status="entry.status">{{ statusLabels[entry.status] }}</span>
                                </div>

                                <p v-if="section === 'ratings'" class="review-body rating-value">{{ entry.rating }}점 / 5점</p>
                                <div v-else class="review-body">
                                    <p v-if="entry.has_snapshot" class="metadata">신고 당시 후기</p>
                                    <div>{{ entry.body }}</div>
                                    <template v-if="entry.current_body !== null && entry.current_body !== undefined">
                                        <p class="metadata">현재 후기</p>
                                        <div>{{ entry.current_body }}</div>
                                    </template>
                                </div>
                                <div class="review-footer">
                                    <p v-if="section === 'reviews'" class="report-counts">
                                        <span>후기 신고 {{ entry.review_reports }}건</span>
                                        <span>작성자 신고 {{ entry.author_reports }}건</span>
                                    </p>
                                    <p v-else-if="section === 'reports'" class="report-counts">
                                        <span>{{ reportScopes[entry.scope] }}</span>
                                        <span v-if="entry.handled_at">완료 {{ entry.handled_at.slice(0, 16) }}</span>
                                    </p>
                                    <div class="actions">
                                        <button
                                            v-for="action in actionsFor(entry)"
                                            :key="action.decision"
                                            type="button"
                                            class="button"
                                            :class="action.primary ? 'primary' : 'secondary'"
                                            :disabled="savingId !== null"
                                            @click="moderate(entry, action)"
                                        >
                                            {{ action.label }}
                                        </button>
                                    </div>
                                </div>
                            </li>
                        </ul>

                        <nav v-if="page > 1 || hasMore" class="pagination" :aria-label="panel.item + ' 목록 페이지'">
                            <button type="button" class="button secondary" :disabled="page <= 1 || savingId !== null" @click="loadEntries(page - 1)">
                                이전
                            </button>
                            <span>{{ page }}페이지</span>
                            <button type="button" class="button secondary" :disabled="!hasMore || savingId !== null" @click="loadEntries(page + 1)">
                                다음
                            </button>
                        </nav>
                    </template>
                </div>
            </section>
        </AdminLayout>
    </div>
</template>

<style scoped>
.titi-admin {
    max-width: 70rem;
    min-height: 100%;
    margin: 0 auto;
    padding: clamp(1rem, 4vw, 3rem);
    color: #172b43;
}

.heading,
.review-header,
.review-footer {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 0.75rem;
}

.heading {
    align-items: center;
    margin-bottom: 1rem;
}

.heading h1 {
    margin: 0;
    font-size: 1.65rem;
    font-weight: 700;
}

.filters {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.25rem;
    padding-bottom: 0.75rem;
    border-bottom: 1px solid #d8e1ed;
}

.button,
.filters button {
    border: 1px solid transparent;
    border-radius: 0.4rem;
    padding: 0.5rem 0.8rem;
    font: inherit;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
}

.filters button {
    background: transparent;
    color: #314967;
}

.filters button[aria-pressed="true"] {
    background: #e8f0fc;
    color: #1e3a5f;
}

.button.secondary {
    border-color: #ccd8e7;
    background: #fff;
    color: #283f5c;
}

.button.primary {
    background: #2a4f82;
    color: #fff;
}

.button:disabled,
.filters button:disabled {
    opacity: 0.54;
    cursor: default;
}

.button:focus-visible,
.filters button:focus-visible {
    outline: 2px solid #3a6baa;
    outline-offset: 3px;
}

.notice,
.error,
.message {
    margin: 0 0 1rem;
    padding: 0.8rem 1rem;
    border-radius: 0.45rem;
    background: #f2f6fb;
}

.notice {
    color: #1d5a3e;
    background: #e9f6ef;
}

.error {
    color: #861d26;
    background: #fff1f1;
}

.message p {
    margin: 0 0 0.6rem;
}

.review-list {
    display: grid;
    gap: 0.75rem;
    list-style: none;
    margin: 0;
    padding: 0;
}

.review {
    border: 1px solid #d8e1ed;
    border-radius: 0.55rem;
    padding: 1rem 1.1rem;
    background: #fff;
}

.review-header h2 {
    margin: 0;
    font-size: 1rem;
    font-weight: 700;
}

.metadata {
    margin: 0.25rem 0 0;
    color: #54647a;
    font-size: 0.82rem;
}

.review-status {
    padding: 0.23rem 0.55rem;
    border-radius: 0.4rem;
    background: #eff2f6;
    color: #3c4c60;
    font-size: 0.78rem;
    font-weight: 600;
}

.review-status[data-status="pending"] {
    background: #fff3db;
    color: #694800;
}

.review-status[data-status="published"] {
    background: #e9f6ef;
    color: #1d5a3e;
}

.review-body {
    margin: 0.9rem 0;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.rating-value {
    font-weight: 700;
}

.review-footer {
    align-items: center;
    padding-top: 0.8rem;
    border-top: 1px solid #e7edf5;
}

.report-counts,
.actions,
.pagination {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.6rem;
}

.report-counts {
    margin: 0;
    font-size: 0.85rem;
    color: #475971;
}

.pagination {
    justify-content: center;
    margin-top: 1.25rem;
}

@media (max-width: 720px) {
    .titi-admin-layout :deep(.admin-shell) {
        flex-direction: column;
    }

    .titi-admin-layout :deep(.admin-sidebar) {
        width: 100%;
        min-width: 0;
        min-height: 0;
    }

    .titi-admin-layout :deep(.sidebar-logo),
    .titi-admin-layout :deep(.sidebar-nav),
    .titi-admin-layout :deep(.sidebar-footer) {
        padding: 0.65rem 1rem;
    }

    .titi-admin-layout :deep(.sidebar-nav ul) {
        flex-direction: row;
        flex-wrap: wrap;
    }
}
</style>
<!-- 2026-12-02 21:33 작업 끝 -->
<!-- 2026-12-02 22:33 작업 끝 -->
<!-- 2026-12-03 22:23 작업 끝 -->
