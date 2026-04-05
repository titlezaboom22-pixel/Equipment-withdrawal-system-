<script setup>
import { ref, onMounted } from 'vue'

const items = ref([])
const loading = ref(true)
const error = ref('')
const editingIndex = ref(-1)
const editQuantity = ref('')
const saveStatus = ref('')

const API_URL = 'https://titlezaboom22.app.n8n.cloud/webhook/equipment'

const fetchData = async () => {
  try {
    loading.value = true
    const response = await fetch(API_URL)
    const data = await response.json()
    items.value = data
    error.value = ''
  } catch (err) {
    error.value = 'ไม่สามารถดึงข้อมูลได้ กรุณาตรวจสอบ n8n Workflow'
  } finally {
    loading.value = false
  }
}

const getField = (item, key) => {
  for (const k of Object.keys(item)) {
    if (k.trim().includes(key)) return item[k]
  }
  return ''
}

const startEdit = (index) => {
  editingIndex.value = index
  editQuantity.value = getField(items.value[index], 'จำนวน')
}

const cancelEdit = () => {
  editingIndex.value = -1
  editQuantity.value = ''
}

const saveEdit = async (index) => {
  const item = items.value[index]
  const rowNumber = item.row_number

  try {
    saveStatus.value = 'กำลังบันทึก...'

    const response = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        row_number: rowNumber,
        quantity: editQuantity.value
      })
    })

    // อัพเดตค่าในตารางทันที
    for (const k of Object.keys(item)) {
      if (k.trim().includes('จำนวน')) {
        item[k] = Number(editQuantity.value)
        break
      }
    }

    editingIndex.value = -1
    saveStatus.value = 'บันทึกสำเร็จ!'
    setTimeout(() => { saveStatus.value = '' }, 2000)
  } catch (err) {
    saveStatus.value = 'เกิดข้อผิดพลาด'
    setTimeout(() => { saveStatus.value = '' }, 2000)
  }
}

onMounted(() => {
  fetchData()
})
</script>

<template>
  <div class="container">
    <div class="header">
      <div class="icon">📦</div>
      <h1>ระบบข้อมูลการเบิกอุปกรณ์</h1>
      <p class="subtitle">Equipment Requisition System</p>
    </div>

    <div v-if="saveStatus" class="status-bar">{{ saveStatus }}</div>

    <div v-if="loading" class="loading">
      <div class="spinner"></div>
      <p>กำลังโหลดข้อมูล...</p>
    </div>

    <div v-else-if="error" class="error">{{ error }}</div>

    <div v-else class="table-wrapper">
      <div class="table-header">
        <span class="record-count">ทั้งหมด {{ items.length }} รายการ</span>
        <button @click="fetchData" class="refresh-btn">
          🔄 รีเฟรช
        </button>
      </div>

      <table>
        <thead>
          <tr>
            <th>ลำดับ</th>
            <th>ชื่อ-นามสกุล (ผู้เบิก)</th>
            <th>รายการอุปกรณ์</th>
            <th>จำนวน</th>
            <th>วันที่เบิก</th>
            <th>จัดการ</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in items" :key="index">
            <td class="center">{{ index + 1 }}</td>
            <td>{{ getField(item, 'นามสกุล') }}</td>
            <td class="center">{{ getField(item, 'อุปกรณ์') }}</td>
            <td class="center">
              <template v-if="editingIndex === index">
                <input
                  v-model="editQuantity"
                  type="number"
                  class="edit-input"
                  min="1"
                  @keyup.enter="saveEdit(index)"
                  @keyup.escape="cancelEdit"
                />
              </template>
              <template v-else>
                {{ getField(item, 'จำนวน') }}
              </template>
            </td>
            <td class="center">{{ getField(item, 'วันที่เบิก') }}</td>
            <td class="center actions">
              <template v-if="editingIndex === index">
                <button @click="saveEdit(index)" class="btn-save">บันทึก</button>
                <button @click="cancelEdit" class="btn-cancel">ยกเลิก</button>
              </template>
              <template v-else>
                <button @click="startEdit(index)" class="btn-edit">แก้ไข</button>
              </template>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.container {
  background: white;
  border-radius: 16px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  overflow: hidden;
}

.header {
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
  color: white;
  padding: 30px;
  text-align: center;
}

.icon {
  font-size: 48px;
  margin-bottom: 10px;
}

h1 {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 5px;
}

.subtitle {
  font-size: 14px;
  opacity: 0.8;
}

.status-bar {
  background: #00b894;
  color: white;
  text-align: center;
  padding: 8px;
  font-weight: 600;
}

.table-wrapper {
  padding: 20px;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.record-count {
  color: #636e72;
  font-size: 14px;
}

.refresh-btn {
  padding: 8px 16px;
  background: #6c5ce7;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-family: 'Sarabun', sans-serif;
  cursor: pointer;
  transition: all 0.2s;
}

.refresh-btn:hover {
  background: #5a4bd1;
  transform: translateY(-1px);
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: linear-gradient(135deg, #6c5ce7, #a29bfe);
}

th {
  color: white;
  padding: 14px 12px;
  font-weight: 600;
  font-size: 15px;
  text-align: center;
}

td {
  padding: 12px;
  border-bottom: 1px solid #f1f2f6;
  font-size: 15px;
}

.center {
  text-align: center;
}

tbody tr {
  transition: background 0.2s;
}

tbody tr:hover {
  background: #f8f7ff;
}

tbody tr:nth-child(even) {
  background: #fafafa;
}

tbody tr:nth-child(even):hover {
  background: #f0eeff;
}

.edit-input {
  width: 80px;
  padding: 6px 8px;
  border: 2px solid #6c5ce7;
  border-radius: 6px;
  font-size: 15px;
  font-family: 'Sarabun', sans-serif;
  text-align: center;
  outline: none;
}

.actions {
  white-space: nowrap;
}

.btn-edit {
  padding: 6px 14px;
  background: #fdcb6e;
  color: #2d3436;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-family: 'Sarabun', sans-serif;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-edit:hover {
  background: #f9b234;
}

.btn-save {
  padding: 6px 12px;
  background: #00b894;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-family: 'Sarabun', sans-serif;
  font-weight: 600;
  cursor: pointer;
  margin-right: 4px;
}

.btn-save:hover {
  background: #00a381;
}

.btn-cancel {
  padding: 6px 12px;
  background: #e17055;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-family: 'Sarabun', sans-serif;
  font-weight: 600;
  cursor: pointer;
}

.btn-cancel:hover {
  background: #d63031;
}

.loading {
  text-align: center;
  padding: 60px 20px;
  color: #636e72;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f1f2f6;
  border-top: 4px solid #6c5ce7;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin: 0 auto 15px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error {
  text-align: center;
  padding: 30px;
  margin: 20px;
  color: #d63031;
  background: #ffeaa7;
  border-radius: 10px;
  font-weight: 600;
}
</style>
