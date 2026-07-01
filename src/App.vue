<template>
  <div class="app-container">
    <h1>🌱 豆芽極速記帳</h1>

    <div class="info-section">
      <div class="input-group">
        <label>📆 記帳日期</label>
        <input type="date" v-model="selectedDate" class="big-input" />
      </div>

      <!-- 更新：店家名稱記憶輸入框 -->
      <div class="input-group">
        <label>🏪 店家名稱</label>
        <input 
          type="text" 
          v-model="selectedShop" 
          list="store-list" 
          placeholder="請輸入或選擇店家 (打字自動記憶)"
          class="big-input"
        >
        <!-- 記憶清單，瀏覽器會自動提供建議 -->
        <datalist id="store-list">
          <option v-for="store in savedStores" :key="store" :value="store"></option>
        </datalist>
      </div>
    </div>

    <div class="item-grid">
      <button
        v-for="item in items"
        :key="item.name"
        @click="selectItem(item)"
        :class="['item-btn', currentItem?.name === item.name ? 'active' : '']"
      >
        {{ item.name }}
        <span class="price-tag">${{ item.price }}/{{ item.unitLabel }}</span>
      </button>
    </div>

    <div class="input-area" v-if="currentItem">
      <div v-if="currentItem.type === 'weight'" class="number-row">
        <div class="weight-group">
          <input type="number" v-model="inputJin" min="0" class="number-input">
          <label>斤</label>
        </div>
        <div class="weight-group">
          <input type="number" v-model="inputLiang" min="0" max="15" class="number-input">
          <label>兩</label>
        </div>
      </div>

      <div v-if="currentItem.type === 'bundle'" class="number-row">
        <div class="weight-group">
          <input type="number" v-model="inputBundle" min="1" class="number-input">
          <label>把</label>
        </div>
      </div>

      <div class="total-box">
        <div class="total-price">總價：${{ totalPrice }}</div>
        <button @click="submitOrder" class="submit-btn" :disabled="isSubmitting">
          {{ isSubmitting ? '傳送中...' : '✅ 記一筆' }}
        </button>
      </div>
    </div>

    <div class="history-box" v-if="history.length > 0">
      <h3>📜 今日已傳送紀錄</h3>
      <ul>
        <li v-for="(record, index) in history" :key="index">
          <div class="record-left">
            <div class="record-date">{{ record.date }}</div>
            <div class="record-info">
              <strong>{{ record.shop }}</strong> - {{ record.itemName }} ({{ record.qtyText }})
            </div>
          </div>
          <div class="record-total">${{ record.total }}</div>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// ==========================================
// 🔴 您的 Google Apps Script 網址保持原樣
const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbwP_8eEHSzmM-i8ERUSYQyZhraPv4rKFuHgXowAdl2zzveqgTItOeVWWTWG8BopZlZ1iA/exec'
// ==========================================

const today = new Date().toISOString().split('T')[0]
const selectedDate = ref(today)
const selectedShop = ref('')
const isSubmitting = ref(false)

// 更新 1：初始化為空陣列，刪除原本的測試資料 ['', '', '']
const savedStores = ref([])
const history = ref([])

onMounted(() => {
  // --- 店家記憶清單載入 ---
  const storedShops = localStorage.getItem('myShopList')
  if (storedShops) {
    savedStores.value = JSON.parse(storedShops)
  }

  // --- 更新 3：當日資料保留與 0 點重置 ---
  const todayStr = new Date().toLocaleDateString() // 取得今天的本機日期字串
  const savedDate = localStorage.getItem('record_date')

  if (savedDate === todayStr) {
    // 若還在同一天，就把暫存的今日歷史紀錄抓出來顯示
    const savedHistory = localStorage.getItem('daily_history')
    if (savedHistory) {
      history.value = JSON.parse(savedHistory)
    }
  } else {
    // 若跨日了 (0點過後)，清空歷史紀錄，並寫入新日期
    localStorage.removeItem('daily_history')
    localStorage.setItem('record_date', todayStr)
  }
})

// 更新 2：韭菜價格已確認為 100
const items = ref([
  { name: '豆芽', price: 15, type: 'weight', unitLabel: '斤' },
  { name: '黃豆芽', price: 30, type: 'weight', unitLabel: '斤' },
  { name: '銀芽', price: 120, type: 'weight', unitLabel: '斤' },
  { name: '韭菜零賣', price: 40, type: 'weight', unitLabel: '斤' },
  { name: '韭菜', price: 100, type: 'bundle', unitLabel: '把' }
])

const currentItem = ref(null)
const inputJin = ref(0)
const inputLiang = ref(0)
const inputBundle = ref(1)

function selectItem(item) {
  currentItem.value = item
  inputJin.value = 0
  inputLiang.value = 0
  inputBundle.value = 1
}

const totalPrice = computed(() => {
  if (!currentItem.value) return 0
  if (currentItem.value.type === 'weight') {
    const jin = inputJin.value || 0
    const liang = inputLiang.value || 0
    return Math.round(currentItem.value.price * (jin + (liang / 16)))
  } else {
    const bundle = inputBundle.value || 0
    return Math.round(currentItem.value.price * bundle)
  }
})

async function submitOrder() {
  if (!selectedShop.value) {
    alert('⚠️ 請輸入或選擇送貨店家！')
    return
  }
  if (totalPrice.value === 0) {
    alert('⚠️ 數量不能為零喔！')
    return
  }

  isSubmitting.value = true

  let qtyText = ''
  if (currentItem.value.type === 'weight') {
    qtyText = `${inputJin.value}斤${inputLiang.value}兩`
  } else {
    qtyText = `${inputBundle.value}把`
  }

  const orderData = {
    date: selectedDate.value,
    shop: selectedShop.value,
    itemName: currentItem.value.name,
    qtyText: qtyText,
    total: totalPrice.value
  }

  try {
    const response = await fetch(GOOGLE_SCRIPT_URL, {
      method: 'POST',
      body: JSON.stringify(orderData)
    })
    
    const result = await response.json()

    if (result.status === 'success') {
      // --- 更新 4：送出時自動記憶新店家 ---
      if (!savedStores.value.includes(selectedShop.value)) {
        savedStores.value.push(selectedShop.value)
        localStorage.setItem('myShopList', JSON.stringify(savedStores.value))
      }

      // --- 更新 3：將新紀錄加進歷史區塊，並存入手機/電腦的 localStorage ---
      history.value.unshift({
        date: selectedDate.value,
        shop: selectedShop.value,
        itemName: currentItem.value.name,
        qtyText: qtyText,
        total: totalPrice.value
      })
      localStorage.setItem('daily_history', JSON.stringify(history.value))

      // 送出成功後，清空品項與店家，方便父母直接輸入下一筆
      currentItem.value = null
      selectedShop.value = '' 

    } else {
      alert('❌ 發生錯誤：' + result.message)
    }

  } catch (error) {
    alert('❌ 傳送失敗，請檢查網路連線或網址是否正確！')
    console.error(error)
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
/* 樣式完全保留您原本的設計，無需更動 */
.app-container {
  font-family: sans-serif;
  padding: 15px;
  max-width: 450px;
  margin: 0 auto;
  background-color: #f9fafb;
  min-height: 100vh;
}

h1 {
  text-align: center;
  color: #1f2937;
  font-size: 24px;
}

.info-section {
  background-color: white;
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  margin-bottom: 20px;
}

.input-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

.input-group:last-child {
  margin-bottom: 0;
}

.input-group label {
  font-weight: bold;
  color: #475569;
  margin-bottom: 8px;
  font-size: 16px;
}

.big-input {
  width: 100%;
  padding: 12px;
  font-size: 18px;
  border-radius: 8px;
  border: 2px solid #cbd5e1;
  box-sizing: border-box;
}

input[type="date"] {
  font-family: sans-serif;
}

.item-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 20px;
}

.item-btn {
  padding: 15px 10px;
  font-size: 20px;
  font-weight: bold;
  border-radius: 12px;
  border: 2px solid #e2e8f0;
  background-color: white;
  color: #475569;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  transition: all 0.2s;
}

.price-tag {
  font-size: 14px;
  color: #64748b;
  font-weight: normal;
}

.item-btn.active {
  background-color: #dcfce7;
  border-color: #22c55e;
  color: #166534;
}

.input-area {
  background-color: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
}

.number-row {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.weight-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.number-input {
  width: 100%;
  text-align: center;
  font-size: 32px;
  font-weight: bold;
  padding: 10px;
  border: 2px solid #94a3b8;
  border-radius: 8px;
  box-sizing: border-box;
}

.weight-group label {
  margin-top: 5px;
  font-size: 18px;
  color: #64748b;
  font-weight: bold;
}

.total-box {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 2px dashed #e2e8f0;
  padding-top: 15px;
}

.total-price {
  font-size: 24px;
  font-weight: bold;
  color: #dc2626;
}

.submit-btn {
  background-color: #3b82f6;
  color: white;
  font-size: 20px;
  font-weight: bold;
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.submit-btn:disabled {
  background-color: #94a3b8;
  cursor: not-allowed;
}

.history-box {
  background-color: white;
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.history-box h3 {
  margin-top: 0;
  color: #333;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f1f5f9;
}

li:last-child {
  border-bottom: none;
}

.record-left {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.record-date {
  font-size: 12px;
  color: #94a3b8;
}

.record-info {
  font-size: 16px;
  color: #475569;
}

.record-total {
  font-weight: bold;
  font-size: 18px;
  color: #1e293b;
}
</style>