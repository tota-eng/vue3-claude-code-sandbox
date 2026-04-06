<script setup lang="ts">
export interface Item {
  id: number
  name: string
  email: string
  role: string
  joinedAt: string
}

const props = defineProps<{
  item: Item
}>()

const emit = defineEmits<{
  close: []
}>()
</script>

<template>
  <div class="overlay" @click.self="emit('close')">
    <div class="modal">
      <header class="modal-header">
        <h2>詳細情報</h2>
        <button class="close-btn" @click="emit('close')">✕</button>
      </header>
      <dl class="detail-list">
        <div class="detail-row">
          <dt>ID</dt>
          <dd>{{ props.item.id }}</dd>
        </div>
        <div class="detail-row">
          <dt>名前</dt>
          <dd>{{ props.item.name }}</dd>
        </div>
        <div class="detail-row">
          <dt>メール</dt>
          <dd>{{ props.item.email }}</dd>
        </div>
        <div class="detail-row">
          <dt>役割</dt>
          <dd>{{ props.item.role }}</dd>
        </div>
        <div class="detail-row">
          <dt>入会日</dt>
          <dd>{{ props.item.joinedAt }}</dd>
        </div>
      </dl>
      <footer class="modal-footer">
        <button class="btn-close" @click="emit('close')">閉じる</button>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
}

.modal {
  background: #fff;
  border-radius: 8px;
  width: min(480px, 90vw);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
  overflow: hidden;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  border-bottom: 1px solid #e5e7eb;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 600;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1rem;
  cursor: pointer;
  color: #6b7280;
  padding: 4px 8px;
  border-radius: 4px;
  line-height: 1;
}

.close-btn:hover {
  background: #f3f4f6;
  color: #111827;
}

.detail-list {
  margin: 0;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.detail-row {
  display: flex;
  gap: 16px;
}

.detail-row dt {
  width: 80px;
  flex-shrink: 0;
  font-weight: 500;
  color: #6b7280;
  font-size: 0.875rem;
  padding-top: 2px;
}

.detail-row dd {
  margin: 0;
  color: #111827;
}

.modal-footer {
  padding: 12px 20px;
  border-top: 1px solid #e5e7eb;
  display: flex;
  justify-content: flex-end;
}

.btn-close {
  padding: 8px 20px;
  background: #3b82f6;
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 500;
}

.btn-close:hover {
  background: #2563eb;
}
</style>
