<script setup lang="ts">
import { ref } from 'vue'
import DetailModal, { type Item } from './DetailModal.vue'

const items: Item[] = [
  { id: 1, name: '田中 太郎', email: 'tanaka@example.com', role: '管理者', joinedAt: '2023-04-01' },
  { id: 2, name: '鈴木 花子', email: 'suzuki@example.com', role: '編集者', joinedAt: '2023-06-15' },
  { id: 3, name: '佐藤 次郎', email: 'sato@example.com', role: '閲覧者', joinedAt: '2024-01-10' },
  { id: 4, name: '伊藤 美咲', email: 'ito@example.com', role: '編集者', joinedAt: '2024-03-22' },
  { id: 5, name: '渡辺 健一', email: 'watanabe@example.com', role: '閲覧者', joinedAt: '2025-07-08' },
]

const selectedItem = ref<Item | null>(null)

function openModal(item: Item): void {
  selectedItem.value = item
}

function closeModal(): void {
  selectedItem.value = null
}
</script>

<template>
  <div class="container">
    <h1 class="title">ユーザー一覧</h1>
    <p class="hint">行をクリックすると詳細を表示します</p>
    <div class="table-wrapper">
      <table class="table">
        <thead>
          <tr>
            <th>ID</th>
            <th>名前</th>
            <th>メール</th>
            <th>役割</th>
            <th>入会日</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="item in items"
            :key="item.id"
            class="table-row"
            tabindex="0"
            @click="openModal(item)"
            @keydown.enter="openModal(item)"
          >
            <td>{{ item.id }}</td>
            <td>{{ item.name }}</td>
            <td>{{ item.email }}</td>
            <td>
              <span class="badge" :class="`badge--${item.role}`">{{ item.role }}</span>
            </td>
            <td>{{ item.joinedAt }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <DetailModal
      v-if="selectedItem"
      :item="selectedItem"
      @close="closeModal"
    />
  </div>
</template>

<style scoped>
.container {
  max-width: 800px;
  margin: 40px auto;
  padding: 0 16px;
  font-family: system-ui, sans-serif;
}

.title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 4px;
  color: #111827;
}

.hint {
  font-size: 0.875rem;
  color: #6b7280;
  margin-bottom: 16px;
}

.table-wrapper {
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  overflow: hidden;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
}

.table thead {
  background: #f9fafb;
}

.table th {
  padding: 12px 16px;
  text-align: left;
  font-weight: 600;
  color: #374151;
  border-bottom: 1px solid #e5e7eb;
}

.table td {
  padding: 12px 16px;
  color: #111827;
  border-bottom: 1px solid #f3f4f6;
}

.table-row {
  cursor: pointer;
  transition: background-color 0.15s;
  outline: none;
}

.table-row:last-child td {
  border-bottom: none;
}

.table-row:hover {
  background-color: #eff6ff;
}

.table-row:focus-visible {
  background-color: #dbeafe;
  outline: 2px solid #3b82f6;
  outline-offset: -2px;
}

.badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 500;
}

.badge--管理者 {
  background: #fee2e2;
  color: #991b1b;
}

.badge--編集者 {
  background: #fef9c3;
  color: #854d0e;
}

.badge--閲覧者 {
  background: #dcfce7;
  color: #166534;
}
</style>
