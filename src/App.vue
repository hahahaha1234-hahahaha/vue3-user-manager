<template>
  <div class="container">
    <!-- 顶部搜索栏 -->
    <div class="search-box">
      <input v-model="kw" placeholder="搜索用户" />
      <button @click="handleSearch">搜索</button>
      <button @click="openAddModal" class="add-btn">新增</button>
    </div>

    <!-- 加载提示 -->
    <div v-if="loading" class="loading">加载中...</div>

    <!-- 表格 -->
    <table v-else>
      <thead>
        <tr>
          <th>ID</th>
          <th>姓名</th>
          <th>年龄</th>
          <th>操作</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in pageList" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.name }}</td>
          <td>{{ item.age }}</td>
          <td>
            <button @click="handleEdit(item)">编辑</button>
            <button @click="del(item.id)">删除</button>
          </td>
        </tr>
      </tbody>
    </table>

    <!-- 分页 -->
    <div class="page" v-if="!loading && list.length">
      <button @click="page--" :disabled="page <= 1">上一页</button>
      <span>{{ page }} / {{ totalPage }}</span>
      <button @click="page++" :disabled="page >= totalPage">下一页</button>
    </div>

    <!-- 新增/编辑弹窗 -->
    <div v-if="showModal" class="modal">
      <div class="modal-content">
        <h3>{{ modalTitle }}</h3>
        <input v-model="form.name" placeholder="姓名" />
        <input v-model="form.age" placeholder="年龄" type="number" />
        <div class="btns">
          <button @click="save">保存</button>
          <button @click="closeModal">取消</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// 数据
const kw = ref('')
const loading = ref(false)
const list = ref([])
const page = ref(1)
const size = 3 // 每页条数

// 弹窗相关
const showModal = ref(false)
const modalTitle = ref('新增')
const form = ref({ id: '', name: '', age: '' })

// 模拟 axios 请求
const axios = {
  get: () =>
    new Promise((resolve) => {
      setTimeout(() => {
        resolve({
          data: [
            { id: 1, name: '张三', age: 20 },
            { id: 2, name: '李四', age: 21 },
            { id: 3, name: '王五', age: 22 },
            { id: 4, name: '赵六', age: 23 },
            { id: 5, name: '孙七', age: 24 }
          ]
        })
      }, 500)
    })
}

// 获取列表（支持搜索）
const fetchList = async () => {
  loading.value = true
  const res = await axios.get()
  // 模拟搜索过滤
  list.value = res.data.filter((i) => i.name.includes(kw.value))
  loading.value = false
  page.value = 1 // 重置到第一页
}

// 搜索按钮点击
const handleSearch = () => {
  fetchList()
}

// 删除
const del = (id) => {
  if (confirm('确定删除吗？')) {
    list.value = list.value.filter((i) => i.id !== id)
  }
}

// 打开新增弹窗
const openAddModal = () => {
  modalTitle.value = '新增'
  form.value = { id: '', name: '', age: '' }
  showModal.value = true
}

// 打开编辑弹窗
const handleEdit = (row) => {
  modalTitle.value = '编辑'
  form.value = { ...row }
  showModal.value = true
}

// 关闭弹窗
const closeModal = () => {
  showModal.value = false
}

// 保存（新增或编辑）
const save = () => {
  if (!form.value.name || !form.value.age) {
    alert('姓名和年龄不能为空')
    return
  }
  if (modalTitle.value === '新增') {
    // 新增
    const newId = Date.now()
    list.value.unshift({ ...form.value, id: newId })
  } else {
    // 编辑
    const idx = list.value.findIndex((i) => i.id === form.value.id)
    if (idx !== -1) {
      list.value[idx] = { ...form.value }
    }
  }
  closeModal()
}

// 分页计算
const totalPage = computed(() => Math.ceil(list.value.length / size))
const pageList = computed(() => {
  const start = (page.value - 1) * size
  return list.value.slice(start, start + size)
})

// 初始化
onMounted(() => {
  fetchList()
})
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 30px auto;
  padding: 20px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
.search-box {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.search-box input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}
.search-box button {
  padding: 8px 16px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.search-box .add-btn {
  background: #ff6b6b;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}
th,
td {
  border: 1px solid #ddd;
  padding: 12px;
  text-align: center;
}
th {
  background: #f2f2f2;
}
td button {
  margin: 0 5px;
  padding: 5px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  background: #4a90e2;
  color: white;
}
td button:last-child {
  background: #ff6b6b;
}
.loading {
  text-align: center;
  padding: 30px;
  font-size: 16px;
  color: #666;
}
.page {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-top: 20px;
}
.page button {
  padding: 6px 12px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.page button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
}
.modal-content {
  background: white;
  padding: 25px;
  border-radius: 8px;
  width: 350px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}
.modal-content h3 {
  margin-bottom: 20px;
  text-align: center;
}
.modal-content input {
  width: 100%;
  padding: 8px;
  margin-bottom: 15px;
  border: 1px solid #ddd;
  border-radius: 4px;
}
.modal-content .btns {
  display: flex;
  justify-content: center;
  gap: 10px;
}
.modal-content .btns button {
  padding: 8px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.modal-content .btns button:first-child {
  background: #42b983;
  color: white;
}
.modal-content .btns button:last-child {
  background: #ccc;
  color: black;
}
</style>