<template>
  <div class="p-4 bg-white min-h-screen">
    <div class="mb-6 flex flex-wrap gap-2 items-center">
      <input v-model="searchText" placeholder="輸入怪物名稱" class="border px-4 py-2 rounded w-64" />
      <select v-model="selectedExpMin" class="border px-2 py-2 rounded w-32">
        <option value="">最低經驗值</option>
        <option v-for="n in 10" :key="n" :value="(n - 1) * 100">{{ (n - 1) * 100 }}</option>
      </select>
      <select v-model="selectedExpMax" class="border px-2 py-2 rounded w-32">
        <option value="">最高經驗值</option>
        <option v-for="n in 10" :key="n" :value="n * 100">{{ n * 100 }}</option>
      </select>
      <select v-model="selectedLevelRange" class="border px-2 py-2 rounded w-36">
        <option value="">選擇等級區間</option>
        <option v-for="range in levelRanges" :key="range" :value="range">
          {{ range }}
        </option>
      </select>
      <input v-model="itemSearchText" placeholder="輸入掉落物名稱" class="border px-4 py-2 rounded w-64" />
      <button @click="search" class="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700">查詢</button>
      <button @click="sortByExpAsc" :class="{ 'bg-blue-500 text-white': currentSort === 'expAsc' }" class="border px-3 py-1 rounded">經驗值升冪</button>
      <button @click="sortByExpDesc" :class="{ 'bg-blue-500 text-white': currentSort === 'expDesc' }" class="border px-3 py-1 rounded">經驗值降冪</button>
      <button @click="sortByHpAsc" :class="{ 'bg-blue-500 text-white': currentSort === 'hpAsc' }" class="border px-3 py-1 rounded">血量升冪</button>
      <button @click="sortByHpDesc" :class="{ 'bg-blue-500 text-white': currentSort === 'hpDesc' }" class="border px-3 py-1 rounded">血量降冪</button>
    </div>

    <div v-if="loading" class="text-blue-600 text-sm mb-4">載入中...</div>
    <div v-else-if="filteredMonsters.length === 0" class="text-gray-500">查無資料</div>
    <div v-else class="mb-4 text-sm text-gray-600">共 {{ filteredMonsters.length }} 筆資料</div>

    <div v-else class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4">
      <div
        v-for="m in filteredMonsters"
        :key="m.id"
        class="border rounded-lg p-4 shadow hover:shadow-md transition bg-white flex flex-col"
      >
        <img :src="m.img_file" alt="monster" class="w-20 h-20 object-contain mx-auto mb-2" />
        <h2 class="text-lg font-bold text-center mb-1">{{ m.name }}</h2>
        <p class="text-sm text-center text-gray-700 mb-3">等級：{{ m.level }}</p>

        <div class="text-xs space-y-1">
          <p>血量：{{ m.hp }}</p>
          <p>魔力：{{ m.mp }}</p>
          <p>經驗值：{{ m.exp }}</p>
          <p>迴避：{{ m.avoid }}</p>
          <p>物理防禦：{{ m.def_ }}</p>
          <p>魔法防禦：{{ m.mdef }}</p>
          <p>命中需求：{{ m.hitrate }}</p>
        </div>

        <details class="mt-2 text-sm">
          <summary class="cursor-pointer text-blue-600">出沒地圖：{{ m.map_names.length }} 張（點我展開）</summary>
          <ul class="list-disc list-inside ml-2 text-xs">
            <li v-for="map in m.map_names" :key="map">{{ map }}</li>
          </ul>
        </details>

        <details class="mt-2 text-sm">
          <summary class="cursor-pointer text-blue-600">掉落物品：{{ m.items.length }} 樣（點我展開）</summary>
          <ul class="list-disc list-inside ml-2 text-xs">
            <li v-for="item in m.items" :key="item" class="flex items-center gap-1">
              <img :src="getItemImage(item)" alt="item" class="w-5 h-5" />
              <span>{{ item }}</span>
            </li>
          </ul>
        </details>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  data() {
    return {
      monsters: [],
      filteredMonsters: [],
      searchText: '',
      selectedExpMin: '',
      selectedExpMax: '',
      selectedLevelRange: '',
      itemSearchText: '',
      loading: false,
      currentSort: 'expAsc',
      levelRanges: Array.from({ length: 11 }, (_, i) => `${i * 20 + 1}~${(i + 1) * 20}`)
    }
  },
  methods: {
    async fetchAll() {
      this.loading = true
      try {
        const res = await axios.get('http://localhost:8000/api/monsters')
        this.monsters = res.data
        this.filteredMonsters = [...this.monsters]
      } catch (err) {
        console.error('初始化失敗', err)
      } finally {
        this.loading = false
      }
    },
    search() {
      this.loading = true
      setTimeout(() => {
        const [levelMin, levelMax] = this.selectedLevelRange
          ? this.selectedLevelRange.split('~').map(Number)
          : [null, null]
        const expMin = this.selectedExpMin ? Number(this.selectedExpMin) : null
        const expMax = this.selectedExpMax ? Number(this.selectedExpMax) : null
        this.filteredMonsters = this.monsters.filter(m => {
          const nameMatch = this.searchText ? m.name.includes(this.searchText) : true
          const levelMatch = levelMin && levelMax ? (m.level >= levelMin && m.level <= levelMax) : true
          const expMatch =
            expMin !== null && expMax !== null ? m.exp >= expMin && m.exp <= expMax : true
          const itemMatch = this.itemSearchText
            ? m.items.some(i => i.includes(this.itemSearchText))
            : true
          return nameMatch && levelMatch && expMatch && itemMatch
        })
        this.loading = false
      }, 300)
    },
    sortByExpAsc() {
      this.filteredMonsters.sort((a, b) => a.exp - b.exp)
      this.currentSort = 'expAsc'
    },
    sortByExpDesc() {
      this.filteredMonsters.sort((a, b) => b.exp - a.exp)
      this.currentSort = 'expDesc'
    },
    sortByHpAsc() {
      this.filteredMonsters.sort((a, b) => a.hp - b.hp)
      this.currentSort = 'hpAsc'
    },
    sortByHpDesc() {
      this.filteredMonsters.sort((a, b) => b.hp - a.hp)
      this.currentSort = 'hpDesc'
    },
    getItemImage(name) {
      return `http://localhost:5173/images/${encodeURIComponent(name)}.png`
    }
  },
  mounted() {
    this.fetchAll()
  }
}
</script>

<style scoped>
body {
  background-color: #f9fafb;
}
</style>
