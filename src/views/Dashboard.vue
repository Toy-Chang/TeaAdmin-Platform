<template>
  <div class="dashboard">
    <div class="dashboard-header">
      <h2>仪表盘</h2>
      <p>欢迎回来，管理员！今天是 {{ currentDate }}</p>
    </div>

    <!-- 数据统计卡片 -->
    <div class="stats-cards">
      <el-card class="stats-card">
        <div class="card-content">
          <div class="card-icon order-icon">
            <el-icon><ShoppingCart /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-value">{{ stats.todayOrders }}</div>
            <div class="card-label">今日订单</div>
          </div>
        </div>
      </el-card>

      <el-card class="stats-card">
        <div class="card-content">
          <div class="card-icon sales-icon">
            <el-icon><Money /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-value">¥{{ stats.todaySales }}</div>
            <div class="card-label">今日销售额</div>
          </div>
        </div>
      </el-card>

      <el-card class="stats-card">
        <div class="card-content">
          <div class="card-icon pending-icon">
            <el-icon><Box /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-value">{{ stats.pendingOrders }}</div>
            <div class="card-label">待发货订单</div>
          </div>
        </div>
      </el-card>

      <el-card class="stats-card">
        <div class="card-content">
          <div class="card-icon product-icon">
            <el-icon><Goods /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-value">{{ stats.totalProducts }}</div>
            <div class="card-label">商品总数</div>
          </div>
        </div>
      </el-card>
    </div>

    <!-- 快捷操作 -->
    <el-card class="quick-actions">
      <template #header>
        <span class="card-header">快捷操作</span>
      </template>
      <div class="actions-grid">
        <el-button type="primary" @click="$router.push('/products')">
          <el-icon><Plus /></el-icon>
          新增商品
        </el-button>
        <el-button type="success" @click="$router.push('/orders')">
          <el-icon><Document /></el-icon>
          查看订单
        </el-button>
        <el-button type="warning" @click="$router.push('/users')">
          <el-icon><User /></el-icon>
          用户管理
        </el-button>
        <el-button type="info">
          <el-icon><Setting /></el-icon>
          系统设置
        </el-button>
      </div>
    </el-card>

    <!-- 最近订单 -->
    <div class="recent-orders">
      <el-card>
        <template #header>
          <span class="card-header">最近订单</span>
        </template>
        <el-table :data="recentOrders" style="width: 100%">
          <el-table-column prop="orderNo" label="订单号" width="200" />
          <el-table-column prop="customer" label="客户" width="120" />
          <el-table-column prop="amount" label="金额" width="100">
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
          <el-table-column prop="createTime" label="下单时间" width="180" />
          <el-table-column label="操作" width="100">
            <template #default>
              <el-button type="primary" link>查看</el-button>
            </template>
          </el-table-column>
        </el-table>
      </el-card>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

// 当前日期
const currentDate = ref('')

// 统计数据
const stats = ref({
  todayOrders: 156,
  todaySales: '28,450',
  pendingOrders: 23,
  totalProducts: 89
})

// 最近订单数据
const recentOrders = ref([
  {
    orderNo: 'PO20231130001',
    customer: '张先生',
    amount: 1280,
    status: '待发货',
    createTime: '2023-11-30 10:23:45'
  },
  {
    orderNo: 'PO20231130002',
    customer: '李女士',
    amount: 560,
    status: '已发货',
    createTime: '2023-11-30 09:15:22'
  },
  {
    orderNo: 'PO20231129001',
    customer: '王先生',
    amount: 3200,
    status: '已完成',
    createTime: '2023-11-29 16:45:33'
  },
  {
    orderNo: 'PO20231128001',
    customer: '赵女士',
    amount: 890,
    status: '待付款',
    createTime: '2023-11-28 14:20:18'
  },
  {
    orderNo: 'PO20231128002',
    customer: '陈先生',
    amount: 1450,
    status: '已发货',
    createTime: '2023-11-28 11:05:47'
  }
])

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

// 初始化
onMounted(() => {
  const now = new Date()
  currentDate.value = now.toLocaleDateString('zh-CN', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    weekday: 'long'
  })
})
</script>

<style scoped>
.dashboard {
  padding: 0;
}

.dashboard-header {
  margin-bottom: 24px;
}

.dashboard-header h2 {
  margin: 0 0 8px 0;
  font-size: 24px;
  color: #303133;
}

.dashboard-header p {
  margin: 0;
  color: #909399;
  font-size: 14px;
}

.stats-cards {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 24px;
}

.stats-card {
  border-radius: 8px;
  border: none;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.card-content {
  display: flex;
  align-items: center;
  padding: 10px 0;
}

.card-icon {
  width: 60px;
  height: 60px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 16px;
  font-size: 24px;
  color: white;
}

.order-icon {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.sales-icon {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.pending-icon {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}

.product-icon {
  background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
}

.card-info {
  flex: 1;
}

.card-value {
  font-size: 24px;
  font-weight: bold;
  color: #303133;
  margin-bottom: 4px;
}

.card-label {
  font-size: 14px;
  color: #909399;
}

.quick-actions {
  margin-bottom: 24px;
  border-radius: 8px;
  border: none;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.card-header {
  font-size: 16px;
  font-weight: 600;
  color: #303133;
}

.actions-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.actions-grid .el-button {
  height: 80px;
  font-size: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.actions-grid .el-icon {
  font-size: 24px;
  margin-bottom: 8px;
}

.recent-orders {
  margin-bottom: 24px;
}

.recent-orders .el-card {
  border-radius: 8px;
  border: none;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .stats-cards {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .actions-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .stats-cards {
    grid-template-columns: 1fr;
  }
  
  .actions-grid {
    grid-template-columns: 1fr;
  }
}
</style>
