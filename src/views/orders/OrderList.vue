<template>
  <div class="order-list">
    <div class="page-header">
      <h2>订单管理</h2>
      <p>管理普洱茶订单信息</p>
    </div>

    <!-- 搜索和筛选栏 -->
    <el-card class="search-card">
      <div class="search-operations">
        <div class="search-filters">
          <el-input
            v-model="searchForm.keyword"
            placeholder="输入订单号或客户名搜索"
            style="width: 300px"
            clearable
            @clear="handleSearch"
            @keyup.enter="handleSearch"
          >
            <template #append>
              <el-button :icon="Search" @click="handleSearch" />
            </template>
          </el-input>
          
          <el-select
            v-model="searchForm.status"
            placeholder="订单状态"
            clearable
            style="width: 150px"
            @change="handleSearch"
          >
            <el-option label="待付款" value="待付款" />
            <el-option label="待发货" value="待发货" />
            <el-option label="已发货" value="已发货" />
            <el-option label="已完成" value="已完成" />
            <el-option label="已取消" value="已取消" />
          </el-select>

          <el-date-picker
            v-model="searchForm.dateRange"
            type="daterange"
            range-separator="至"
            start-placeholder="开始日期"
            end-placeholder="结束日期"
            style="width: 300px"
            @change="handleSearch"
          />
        </div>
        
        <div class="operation-buttons">
          <el-button @click="handleRefresh">
            <el-icon><Refresh /></el-icon>
            刷新
          </el-button>
          <el-button @click="handleExport">
            <el-icon><Download /></el-icon>
            导出
          </el-button>
        </div>
      </div>
    </el-card>

    <!-- 订单列表 -->
    <el-card>
      <el-table
        :data="tableData"
        v-loading="loading"
        style="width: 100%"
        :default-sort="{ prop: 'createTime', order: 'descending' }"
      >
        <el-table-column type="index" label="序号" width="60" />
        <el-table-column prop="orderNo" label="订单号" width="200" />
        <el-table-column prop="customer" label="客户" width="120" />
        <el-table-column prop="phone" label="手机号" width="130" />
        <el-table-column prop="amount" label="金额" width="120">
          <template #default="scope">
            ¥{{ scope.row.amount }}
          </template>
        </el-table-column>
        <el-table-column prop="status" label="状态" width="100">
          <template #default="scope">
            <el-tag :type="getStatusType(scope.row.status)">
              {{ scope.row.status }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="products" label="商品信息" min-width="200">
          <template #default="scope">
            <div class="product-info">
              <div 
                v-for="product in scope.row.products" 
                :key="product.id"
                class="product-item"
              >
                {{ product.name }} × {{ product.quantity }}
              </div>
            </div>
          </template>
        </el-table-column>
        <el-table-column prop="createTime" label="下单时间" width="180" />
        <el-table-column label="操作" width="200" fixed="right">
          <template #default="scope">
            <el-button type="primary" link @click="handleView(scope.row)">
              查看
            </el-button>
            <el-button 
              v-if="scope.row.status === '待发货'"
              type="success" 
              link 
              @click="handleShip(scope.row)"
            >
              发货
            </el-button>
            <el-button 
              v-if="scope.row.status === '待付款'"
              type="warning" 
              link 
              @click="handleCancel(scope.row)"
            >
              取消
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

    <!-- 订单详情弹窗 -->
    <el-dialog
      v-model="detailVisible"
      title="订单详情"
      width="800px"
    >
      <div v-if="currentOrder" class="order-detail">
        <el-descriptions title="基本信息" :column="2" border>
          <el-descriptions-item label="订单号">
            {{ currentOrder.orderNo }}
          </el-descriptions-item>
          <el-descriptions-item label="订单状态">
            <el-tag :type="getStatusType(currentOrder.status)">
              {{ currentOrder.status }}
            </el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="客户姓名">
            {{ currentOrder.customer }}
          </el-descriptions-item>
          <el-descriptions-item label="手机号">
            {{ currentOrder.phone }}
          </el-descriptions-item>
          <el-descriptions-item label="订单金额">
            ¥{{ currentOrder.amount }}
          </el-descriptions-item>
          <el-descriptions-item label="下单时间">
            {{ currentOrder.createTime }}
          </el-descriptions-item>
          <el-descriptions-item label="收货地址" :span="2">
            {{ currentOrder.address }}
          </el-descriptions-item>
        </el-descriptions>

        <el-divider />

        <h4>商品信息</h4>
        <el-table :data="currentOrder.products" style="width: 100%">
          <el-table-column prop="name" label="商品名称" />
          <el-table-column prop="price" label="单价" width="100">
            <template #default="scope">
              ¥{{ scope.row.price }}
            </template>
          </el-table-column>
          <el-table-column prop="quantity" label="数量" width="80" />
          <el-table-column label="小计" width="120">
            <template #default="scope">
              ¥{{ (scope.row.price * scope.row.quantity).toFixed(2) }}
            </template>
          </el-table-column>
        </el-table>
      </div>
      
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="detailVisible = false">关闭</el-button>
        </span>
      </template>
    </el-dialog>

    <!-- 发货弹窗 -->
    <el-dialog
      v-model="shipVisible"
      title="订单发货"
      width="500px"
    >
      <el-form
        ref="shipFormRef"
        :model="shipForm"
        :rules="shipRules"
        label-width="100px"
      >
        <el-form-item label="快递公司" prop="expressCompany">
          <el-select v-model="shipForm.expressCompany" placeholder="请选择快递公司" style="width: 100%">
            <el-option label="顺丰速运" value="顺丰速运" />
            <el-option label="圆通快递" value="圆通快递" />
            <el-option label="中通快递" value="中通快递" />
            <el-option label="韵达快递" value="韵达快递" />
            <el-option label="申通快递" value="申通快递" />
          </el-select>
        </el-form-item>
        
        <el-form-item label="快递单号" prop="trackingNumber">
          <el-input v-model="shipForm.trackingNumber" placeholder="请输入快递单号" />
        </el-form-item>
        
        <el-form-item label="备注">
          <el-input
            v-model="shipForm.remark"
            type="textarea"
            :rows="3"
            placeholder="请输入发货备注（可选）"
          />
        </el-form-item>
      </el-form>
      
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="shipVisible = false">取消</el-button>
          <el-button type="primary" @click="handleShipSubmit" :loading="shipLoading">
            确认发货
          </el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, computed } from 'vue'
import { ElMessage, ElMessageBox, type FormInstance, type FormRules } from 'element-plus'
import { Search, Refresh, Download } from '@element-plus/icons-vue'

// 表单引用
const shipFormRef = ref<FormInstance>()

// 加载状态
const loading = ref(false)
const shipLoading = ref(false)

// 搜索表单
const searchForm = reactive({
  keyword: '',
  status: '',
  dateRange: []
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
const detailVisible = ref(false)
const shipVisible = ref(false)

// 当前订单
const currentOrder = ref<any>(null)

// 发货表单
const shipForm = reactive({
  expressCompany: '',
  trackingNumber: '',
  remark: ''
})

// 发货表单验证规则
const shipRules: FormRules = {
  expressCompany: [
    { required: true, message: '请选择快递公司', trigger: 'change' }
  ],
  trackingNumber: [
    { required: true, message: '请输入快递单号', trigger: 'blur' }
  ]
}

// 模拟订单数据
const mockOrders = [
  {
    id: '1',
    orderNo: 'PO20231130001',
    customer: '张先生',
    phone: '138****1234',
    amount: 1280,
    status: '待发货',
    address: '北京市朝阳区建国门外大街1号',
    products: [
      { id: '1', name: '2023年古树生普洱', price: 1280, quantity: 1 }
    ],
    createTime: '2023-11-30 10:23:45'
  },
  {
    id: '2',
    orderNo: 'PO20231130002',
    customer: '李女士',
    phone: '139****5678',
    amount: 560,
    status: '已发货',
    address: '上海市浦东新区陆家嘴环路1000号',
    products: [
      { id: '2', name: '熟普洱老茶头', price: 280, quantity: 2 }
    ],
    createTime: '2023-11-30 09:15:22',
    expressCompany: '顺丰速运',
    trackingNumber: 'SF1234567890'
  },
  {
    id: '3',
    orderNo: 'PO20231129001',
    customer: '王先生',
    phone: '136****9012',
    amount: 3200,
    status: '已完成',
    address: '广州市天河区珠江新城华夏路10号',
    products: [
      { id: '3', name: '2018年班章茶饼', price: 1600, quantity: 2 }
    ],
    createTime: '2023-11-29 16:45:33'
  },
  {
    id: '4',
    orderNo: 'PO20231128001',
    customer: '赵女士',
    phone: '137****3456',
    amount: 890,
    status: '待付款',
    address: '深圳市南山区科技园南区',
    products: [
      { id: '4', name: '冰岛散茶', price: 890, quantity: 1 }
    ],
    createTime: '2023-11-28 14:20:18'
  },
  {
    id: '5',
    orderNo: 'PO20231128002',
    customer: '陈先生',
    phone: '135****7890',
    amount: 1450,
    status: '已发货',
    address: '杭州市西湖区文三路369号',
    products: [
      { id: '5', name: '勐海熟茶饼', price: 450, quantity: 1 },
      { id: '2', name: '熟普洱老茶头', price: 280, quantity: 1 },
      { id: '1', name: '2023年古树生普洱', price: 720, quantity: 1 }
    ],
    createTime: '2023-11-28 11:05:47',
    expressCompany: '圆通快递',
    trackingNumber: 'YT9876543210'
  }
]

// 获取状态标签类型
const getStatusType = (status: string) => {
  const statusMap: Record<string, string> = {
    '待付款': 'warning',
    '待发货': 'info',
    '已发货': '',
    '已完成': 'success',
    '已取消': 'danger'
  }
  return statusMap[status] || ''
}

// 获取订单列表
const getOrderList = async () => {
  loading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    // 模拟搜索过滤
    let data = [...mockOrders]
    
    // 关键词搜索
    if (searchForm.keyword) {
      data = data.filter(item => 
        item.orderNo.includes(searchForm.keyword) ||
        item.customer.includes(searchForm.keyword)
      )
    }
    
    // 状态筛选
    if (searchForm.status) {
      data = data.filter(item => item.status === searchForm.status)
    }
    
    // 日期筛选
    if (searchForm.dateRange && searchForm.dateRange.length === 2) {
      const [start, end] = searchForm.dateRange
      data = data.filter(item => {
        const orderDate = new Date(item.createTime.split(' ')[0])
        return orderDate >= start && orderDate <= end
      })
    }
    
    // 模拟分页
    const start = (pagination.current - 1) * pagination.size
    const end = start + pagination.size
    tableData.value = data.slice(start, end)
    pagination.total = data.length
    
  } catch (error) {
    ElMessage.error('获取订单列表失败')
  } finally {
    loading.value = false
  }
}

// 搜索
const handleSearch = () => {
  pagination.current = 1
  getOrderList()
}

// 刷新
const handleRefresh = () => {
  getOrderList()
}

// 导出
const handleExport = () => {
  ElMessage.info('导出功能开发中...')
}

// 查看订单详情
const handleView = (row: any) => {
  currentOrder.value = row
  detailVisible.value = true
}

// 发货
const handleShip = (row: any) => {
  currentOrder.value = row
  Object.assign(shipForm, {
    expressCompany: '',
    trackingNumber: '',
    remark: ''
  })
  shipVisible.value = true
}

// 取消订单
const handleCancel = async (row: any) => {
  try {
    await ElMessageBox.confirm(
      '确定要取消该订单吗？',
      '提示',
      {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟API调用
    row.status = '已取消'
    ElMessage.success('订单已取消')
    getOrderList()
  } catch {
    // 用户取消操作
  }
}

// 提交发货
const handleShipSubmit = async () => {
  if (!shipFormRef.value) return
  
  const valid = await shipFormRef.value.validate()
  if (!valid) return

  shipLoading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    if (currentOrder.value) {
      currentOrder.value.status = '已发货'
      currentOrder.value.expressCompany = shipForm.expressCompany
      currentOrder.value.trackingNumber = shipForm.trackingNumber
    }
    
    ElMessage.success('发货成功')
    shipVisible.value = false
    getOrderList()
  } catch (error) {
    ElMessage.error('发货失败')
  } finally {
    shipLoading.value = false
  }
}

// 分页大小改变
const handleSizeChange = (size: number) => {
  pagination.size = size
  pagination.current = 1
  getOrderList()
}

// 当前页改变
const handleCurrentChange = (current: number) => {
  pagination.current = current
  getOrderList()
}

// 初始化
onMounted(() => {
  getOrderList()
})
</script>

<style scoped>
.order-list {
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

.search-filters {
  display: flex;
  gap: 12px;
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

.product-info {
  max-width: 200px;
}

.product-item {
  font-size: 12px;
  color: #606266;
  margin-bottom: 4px;
}

.product-item:last-child {
  margin-bottom: 0;
}

.order-detail h4 {
  margin: 0 0 16px 0;
  color: #303133;
}
</style>
