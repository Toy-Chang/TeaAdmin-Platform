<template>
  <div class="product-list">
    <div class="page-header">
      <h2>商品管理</h2>
      <p>管理普洱茶商品信息</p>
    </div>

    <!-- 搜索和操作栏 -->
    <el-card class="search-card">
      <div class="search-operations">
        <el-input
          v-model="searchForm.keyword"
          placeholder="输入商品名称搜索"
          style="width: 300px"
          clearable
          @clear="handleSearch"
          @keyup.enter="handleSearch"
        >
          <template #append>
            <el-button :icon="Search" @click="handleSearch" />
          </template>
        </el-input>
        
        <div class="operation-buttons">
          <el-button type="primary" @click="handleAdd">
            <el-icon><Plus /></el-icon>
            新增商品
          </el-button>
          <el-button @click="handleRefresh">
            <el-icon><Refresh /></el-icon>
            刷新
          </el-button>
        </div>
      </div>
    </el-card>

    <!-- 商品列表 -->
    <el-card>
      <el-table
        :data="tableData"
        v-loading="loading"
        style="width: 100%"
        :default-sort="{ prop: 'createTime', order: 'descending' }"
      >
        <el-table-column type="index" label="序号" width="60" />
        <el-table-column prop="name" label="商品名称" min-width="200" />
        <el-table-column prop="category" label="类目" width="120">
          <template #default="scope">
            <el-tag>{{ scope.row.category }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="price" label="价格" width="120">
          <template #default="scope">
            ¥{{ scope.row.price }}
          </template>
        </el-table-column>
        <el-table-column prop="stock" label="库存" width="100" />
        <el-table-column prop="status" label="状态" width="100">
          <template #default="scope">
            <el-tag :type="scope.row.status === '上架' ? 'success' : 'info'">
              {{ scope.row.status }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="sales" label="销量" width="100" />
        <el-table-column prop="createTime" label="创建时间" width="180" />
        <el-table-column label="操作" width="200" fixed="right">
          <template #default="scope">
            <el-button type="primary" link @click="handleEdit(scope.row)">
              编辑
            </el-button>
            <el-button 
              type="warning" 
              link 
              @click="handleToggleStatus(scope.row)"
            >
              {{ scope.row.status === '上架' ? '下架' : '上架' }}
            </el-button>
            <el-button 
              type="danger" 
              link 
              @click="handleDelete(scope.row)"
            >
              删除
            </el-button>
          </template>
        </el-table-column>
      </el-table>

      <!-- 分页 -->
      <div class="pagination">
        <el-pagination
          v-model:current-page="pagination.current"
          v-model:page-size="pagination.size"
          :page-sizes="[10, 20, 50, 100]"
          :total="pagination.total"
          layout="total, sizes, prev, pager, next, jumper"
          @size-change="handleSizeChange"
          @current-change="handleCurrentChange"
        />
      </div>
    </el-card>

    <!-- 新增/编辑商品弹窗 -->
    <el-dialog
      v-model="dialogVisible"
      :title="dialogTitle"
      width="600px"
      :before-close="handleClose"
    >
      <el-form
        ref="formRef"
        :model="form"
        :rules="rules"
        label-width="100px"
      >
        <el-form-item label="商品名称" prop="name">
          <el-input v-model="form.name" placeholder="请输入商品名称" />
        </el-form-item>
        
        <el-form-item label="商品类目" prop="category">
          <el-select v-model="form.category" placeholder="请选择类目" style="width: 100%">
            <el-option label="生普洱" value="生普洱" />
            <el-option label="熟普洱" value="熟普洱" />
            <el-option label="古树茶" value="古树茶" />
            <el-option label="年份茶" value="年份茶" />
            <el-option label="茶饼" value="茶饼" />
            <el-option label="散茶" value="散茶" />
          </el-select>
        </el-form-item>
        
        <el-form-item label="价格" prop="price">
          <el-input-number
            v-model="form.price"
            :min="0"
            :precision="2"
            :step="10"
            style="width: 100%"
            placeholder="请输入价格"
          />
        </el-form-item>
        
        <el-form-item label="库存" prop="stock">
          <el-input-number
            v-model="form.stock"
            :min="0"
            :step="1"
            style="width: 100%"
            placeholder="请输入库存数量"
          />
        </el-form-item>
        
        <el-form-item label="商品描述" prop="description">
          <el-input
            v-model="form.description"
            type="textarea"
            :rows="3"
            placeholder="请输入商品描述"
          />
        </el-form-item>
        
        <el-form-item label="状态" prop="status">
          <el-radio-group v-model="form.status">
            <el-radio label="上架">上架</el-radio>
            <el-radio label="下架">下架</el-radio>
          </el-radio-group>
        </el-form-item>
      </el-form>
      
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="handleClose">取消</el-button>
          <el-button type="primary" @click="handleSubmit" :loading="submitLoading">
            确认
          </el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, computed } from 'vue'
import { ElMessage, ElMessageBox, type FormInstance, type FormRules } from 'element-plus'
import { Search, Plus, Refresh } from '@element-plus/icons-vue'

// 表单引用
const formRef = ref<FormInstance>()

// 加载状态
const loading = ref(false)
const submitLoading = ref(false)

// 搜索表单
const searchForm = reactive({
  keyword: ''
})

// 分页配置
const pagination = reactive({
  current: 1,
  size: 10,
  total: 0
})

// 表格数据
const tableData = ref<any[]>([])

// 弹窗控制
const dialogVisible = ref(false)
const isEdit = ref(false)

// 表单数据
const form = reactive({
  id: '',
  name: '',
  category: '',
  price: 0,
  stock: 0,
  description: '',
  status: '上架'
})

// 表单验证规则
const rules: FormRules = {
  name: [
    { required: true, message: '请输入商品名称', trigger: 'blur' }
  ],
  category: [
    { required: true, message: '请选择商品类目', trigger: 'change' }
  ],
  price: [
    { required: true, message: '请输入价格', trigger: 'blur' },
    { type: 'number', min: 0, message: '价格不能为负数', trigger: 'blur' }
  ],
  stock: [
    { required: true, message: '请输入库存', trigger: 'blur' },
    { type: 'number', min: 0, message: '库存不能为负数', trigger: 'blur' }
  ]
}

// 弹窗标题
const dialogTitle = computed(() => {
  return isEdit.value ? '编辑商品' : '新增商品'
})

// 模拟商品数据
const mockProducts = [
  {
    id: '1',
    name: '2023年古树生普洱',
    category: '古树茶',
    price: 1280,
    stock: 50,
    status: '上架',
    sales: 156,
    createTime: '2023-11-01 10:00:00',
    description: '精选2023年古树原料，传统工艺制作'
  },
  {
    id: '2',
    name: '熟普洱老茶头',
    category: '熟普洱',
    price: 680,
    stock: 100,
    status: '上架',
    sales: 89,
    createTime: '2023-11-02 14:30:00',
    description: '陈年熟普洱，口感醇厚'
  },
  {
    id: '3',
    name: '2018年班章茶饼',
    category: '年份茶',
    price: 2580,
    stock: 20,
    status: '上架',
    sales: 34,
    createTime: '2023-11-03 09:15:00',
    description: '5年陈化班章茶饼，香气独特'
  },
  {
    id: '4',
    name: '冰岛散茶',
    category: '散茶',
    price: 980,
    stock: 0,
    status: '下架',
    sales: 67,
    createTime: '2023-11-04 16:45:00',
    description: '冰岛产区散茶，回甘明显'
  },
  {
    id: '5',
    name: '勐海熟茶饼',
    category: '茶饼',
    price: 450,
    stock: 80,
    status: '上架',
    sales: 123,
    createTime: '2023-11-05 11:20:00',
    description: '勐海产区熟茶饼，性价比高'
  }
]

// 获取商品列表
const getProductList = async () => {
  loading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    // 模拟搜索过滤
    let data = [...mockProducts]
    if (searchForm.keyword) {
      data = data.filter(item => 
        item.name.includes(searchForm.keyword)
      )
    }
    
    // 模拟分页
    const start = (pagination.current - 1) * pagination.size
    const end = start + pagination.size
    tableData.value = data.slice(start, end)
    pagination.total = data.length
    
  } catch (error) {
    ElMessage.error('获取商品列表失败')
  } finally {
    loading.value = false
  }
}

// 搜索
const handleSearch = () => {
  pagination.current = 1
  getProductList()
}

// 刷新
const handleRefresh = () => {
  getProductList()
}

// 新增商品
const handleAdd = () => {
  isEdit.value = false
  Object.assign(form, {
    id: '',
    name: '',
    category: '',
    price: 0,
    stock: 0,
    description: '',
    status: '上架'
  })
  dialogVisible.value = true
}

// 编辑商品
const handleEdit = (row: any) => {
  isEdit.value = true
  Object.assign(form, { ...row })
  dialogVisible.value = true
}

// 切换商品状态
const handleToggleStatus = async (row: any) => {
  try {
    await ElMessageBox.confirm(
      `确定要${row.status === '上架' ? '下架' : '上架'}该商品吗？`,
      '提示',
      {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟API调用
    row.status = row.status === '上架' ? '下架' : '上架'
    ElMessage.success('操作成功')
    getProductList()
  } catch {
    // 用户取消操作
  }
}

// 删除商品
const handleDelete = async (row: any) => {
  try {
    await ElMessageBox.confirm(
      '确定要删除该商品吗？',
      '提示',
      {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟API调用
    const index = mockProducts.findIndex(item => item.id === row.id)
    if (index > -1) {
      mockProducts.splice(index, 1)
    }
    
    ElMessage.success('删除成功')
    getProductList()
  } catch {
    // 用户取消操作
  }
}

// 分页大小改变
const handleSizeChange = (size: number) => {
  pagination.size = size
  pagination.current = 1
  getProductList()
}

// 当前页改变
const handleCurrentChange = (current: number) => {
  pagination.current = current
  getProductList()
}

// 关闭弹窗
const handleClose = () => {
  dialogVisible.value = false
  formRef.value?.clearValidate()
}

// 提交表单
const handleSubmit = async () => {
  if (!formRef.value) return
  
  const valid = await formRef.value.validate()
  if (!valid) return

  submitLoading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    if (isEdit.value) {
      // 编辑
      const index = mockProducts.findIndex(item => item.id === form.id)
      if (index > -1) {
        Object.assign(mockProducts[index], {
          ...form,
          updateTime: new Date().toLocaleString()
        })
      }
      ElMessage.success('编辑成功')
    } else {
      // 新增
      const newProduct = {
        ...form,
        id: Date.now().toString(),
        sales: 0,
        createTime: new Date().toLocaleString()
      }
      mockProducts.unshift(newProduct)
      ElMessage.success('新增成功')
    }
    
    dialogVisible.value = false
    getProductList()
  } catch (error) {
    ElMessage.error('操作失败')
  } finally {
    submitLoading.value = false
  }
}

// 初始化
onMounted(() => {
  getProductList()
})
</script>

<style scoped>
.product-list {
  padding: 0;
}

.page-header {
  margin-bottom: 24px;
}

.page-header h2 {
  margin: 0 0 8px 0;
  font-size: 24px;
  color: #303133;
}

.page-header p {
  margin: 0;
  color: #909399;
  font-size: 14px;
}

.search-card {
  margin-bottom: 16px;
  border-radius: 8px;
  border: none;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.search-operations {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.operation-buttons {
  display: flex;
  gap: 12px;
}

.pagination {
  margin-top: 20px;
  display: flex;
  justify-content: flex-end;
}
</style>
