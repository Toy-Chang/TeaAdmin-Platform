<template>
  <div class="user-list">
    <div class="page-header">
      <h2>用户管理</h2>
      <p>管理普洱茶系统用户信息</p>
    </div>

    <!-- 搜索和操作栏 -->
    <el-card class="search-card">
      <div class="search-operations">
        <el-input
          v-model="searchForm.keyword"
          placeholder="输入用户昵称或手机号搜索"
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
          <el-button @click="handleRefresh">
            <el-icon><Refresh /></el-icon>
            刷新
          </el-button>
        </div>
      </div>
    </el-card>

    <!-- 用户列表 -->
    <el-card>
      <el-table
        :data="tableData"
        v-loading="loading"
        style="width: 100%"
        :default-sort="{ prop: 'registerTime', order: 'descending' }"
      >
        <el-table-column type="index" label="序号" width="60" />
        <el-table-column prop="avatar" label="头像" width="80">
          <template #default="scope">
            <el-avatar :size="40" :src="scope.row.avatar">
              {{ scope.row.nickname?.charAt(0) }}
            </el-avatar>
          </template>
        </el-table-column>
        <el-table-column prop="nickname" label="昵称" width="120" />
        <el-table-column prop="phone" label="手机号" width="130" />
        <el-table-column prop="email" label="邮箱" min-width="150" />
        <el-table-column prop="level" label="会员等级" width="100">
          <template #default="scope">
            <el-tag :type="getLevelType(scope.row.level)">
              {{ scope.row.level }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="orderCount" label="订单数" width="100" />
        <el-table-column prop="totalSpent" label="消费总额" width="120">
          <template #default="scope">
            ¥{{ scope.row.totalSpent }}
          </template>
        </el-table-column>
        <el-table-column prop="registerTime" label="注册时间" width="180" />
        <el-table-column prop="lastLogin" label="最后登录" width="180" />
        <el-table-column label="操作" width="150" fixed="right">
          <template #default="scope">
            <el-button type="primary" link @click="handleView(scope.row)">
              查看
            </el-button>
            <el-button 
              type="warning" 
              link 
              @click="handleEdit(scope.row)"
            >
              编辑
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

    <!-- 用户详情弹窗 -->
    <el-dialog
      v-model="detailVisible"
      title="用户详情"
      width="600px"
    >
      <div v-if="currentUser" class="user-detail">
        <div class="user-basic-info">
          <el-avatar :size="80" :src="currentUser.avatar" class="user-avatar">
            {{ currentUser.nickname?.charAt(0) }}
          </el-avatar>
          <div class="user-info">
            <h3>{{ currentUser.nickname }}</h3>
            <p class="user-level">
              <el-tag :type="getLevelType(currentUser.level)">
                {{ currentUser.level }}
              </el-tag>
            </p>
          </div>
        </div>

        <el-divider />

        <el-descriptions :column="1" border>
          <el-descriptions-item label="用户ID">
            {{ currentUser.id }}
          </el-descriptions-item>
          <el-descriptions-item label="手机号">
            {{ currentUser.phone }}
          </el-descriptions-item>
          <el-descriptions-item label="邮箱">
            {{ currentUser.email || '未设置' }}
          </el-descriptions-item>
          <el-descriptions-item label="注册时间">
            {{ currentUser.registerTime }}
          </el-descriptions-item>
          <el-descriptions-item label="最后登录">
            {{ currentUser.lastLogin }}
          </el-descriptions-item>
          <el-descriptions-item label="订单总数">
            {{ currentUser.orderCount }} 单
          </el-descriptions-item>
          <el-descriptions-item label="消费总额">
            ¥{{ currentUser.totalSpent }}
          </el-descriptions-item>
        </el-descriptions>
      </div>
      
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="detailVisible = false">关闭</el-button>
        </span>
      </template>
    </el-dialog>

    <!-- 编辑用户弹窗 -->
    <el-dialog
      v-model="editVisible"
      title="编辑用户"
      width="500px"
    >
      <el-form
        ref="editFormRef"
        :model="editForm"
        :rules="editRules"
        label-width="100px"
      >
        <el-form-item label="用户昵称" prop="nickname">
          <el-input v-model="editForm.nickname" placeholder="请输入用户昵称" />
        </el-form-item>
        
        <el-form-item label="手机号" prop="phone">
          <el-input v-model="editForm.phone" placeholder="请输入手机号" />
        </el-form-item>
        
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="editForm.email" placeholder="请输入邮箱" />
        </el-form-item>
        
        <el-form-item label="会员等级" prop="level">
          <el-select v-model="editForm.level" placeholder="请选择会员等级" style="width: 100%">
            <el-option label="普通会员" value="普通会员" />
            <el-option label="白银会员" value="白银会员" />
            <el-option label="黄金会员" value="黄金会员" />
            <el-option label="铂金会员" value="铂金会员" />
            <el-option label="钻石会员" value="钻石会员" />
          </el-select>
        </el-form-item>
      </el-form>
      
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="editVisible = false">取消</el-button>
          <el-button type="primary" @click="handleEditSubmit" :loading="editLoading">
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
import { Search, Refresh } from '@element-plus/icons-vue'

// 表单引用
const editFormRef = ref<FormInstance>()

// 加载状态
const loading = ref(false)
const editLoading = ref(false)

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
const detailVisible = ref(false)
const editVisible = ref(false)

// 当前用户
const currentUser = ref<any>(null)

// 编辑表单
const editForm = reactive({
  id: '',
  nickname: '',
  phone: '',
  email: '',
  level: ''
})

// 编辑表单验证规则
const editRules: FormRules = {
  nickname: [
    { required: true, message: '请输入用户昵称', trigger: 'blur' }
  ],
  phone: [
    { required: true, message: '请输入手机号', trigger: 'blur' },
    { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号', trigger: 'blur' }
  ],
  email: [
    { type: 'email', message: '请输入正确的邮箱地址', trigger: 'blur' }
  ],
  level: [
    { required: true, message: '请选择会员等级', trigger: 'change' }
  ]
}

// 模拟用户数据
const mockUsers = [
  {
    id: '1',
    nickname: '茶道人生',
    phone: '13812345678',
    email: 'chadao@example.com',
    avatar: '',
    level: '钻石会员',
    orderCount: 28,
    totalSpent: 15680,
    registerTime: '2023-01-15 10:30:45',
    lastLogin: '2023-11-30 09:15:22'
  },
  {
    id: '2',
    nickname: '普洱爱好者',
    phone: '13987654321',
    email: 'puer@example.com',
    avatar: '',
    level: '铂金会员',
    orderCount: 15,
    totalSpent: 8920,
    registerTime: '2023-03-20 14:25:33',
    lastLogin: '2023-11-29 16:40:18'
  },
  {
    id: '3',
    nickname: '茶香四溢',
    phone: '13611112222',
    email: 'chaxiang@example.com',
    avatar: '',
    level: '黄金会员',
    orderCount: 8,
    totalSpent: 4560,
    registerTime: '2023-05-10 08:45:12',
    lastLogin: '2023-11-28 11:20:05'
  },
  {
    id: '4',
    nickname: '古树茶韵',
    phone: '13733334444',
    email: 'gushu@example.com',
    avatar: '',
    level: '白银会员',
    orderCount: 5,
    totalSpent: 2340,
    registerTime: '2023-07-05 16:15:28',
    lastLogin: '2023-11-27 14:35:47'
  },
  {
    id: '5',
    nickname: '茶语清心',
    phone: '13555556666',
    email: 'chayu@example.com',
    avatar: '',
    level: '普通会员',
    orderCount: 3,
    totalSpent: 1280,
    registerTime: '2023-09-12 11:50:39',
    lastLogin: '2023-11-26 10:05:33'
  },
  {
    id: '6',
    nickname: '品茶大师',
    phone: '13477778888',
    email: 'pincha@example.com',
    avatar: '',
    level: '黄金会员',
    orderCount: 12,
    totalSpent: 6780,
    registerTime: '2023-02-28 13:20:15',
    lastLogin: '2023-11-25 15:45:22'
  },
  {
    id: '7',
    nickname: '茶缘未尽',
    phone: '13399990000',
    email: 'chayuan@example.com',
    avatar: '',
    level: '白银会员',
    orderCount: 6,
    totalSpent: 3120,
    registerTime: '2023-04-18 09:35:44',
    lastLogin: '2023-11-24 12:30:18'
  },
  {
    id: '8',
    nickname: '茶香满园',
    phone: '13222223333',
    email: 'man yuan@example.com',
    avatar: '',
    level: '普通会员',
    orderCount: 2,
    totalSpent: 890,
    registerTime: '2023-06-22 17:40:27',
    lastLogin: '2023-11-23 08:55:39'
  }
]

// 获取会员等级标签类型
const getLevelType = (level: string) => {
  const levelMap: Record<string, string> = {
    '普通会员': 'info',
    '白银会员': '',
    '黄金会员': 'warning',
    '铂金会员': 'success',
    '钻石会员': 'danger'
  }
  return levelMap[level] || ''
}

// 获取用户列表
const getUserList = async () => {
  loading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    // 模拟搜索过滤
    let data = [...mockUsers]
    if (searchForm.keyword) {
      data = data.filter(item => 
        item.nickname.includes(searchForm.keyword) ||
        item.phone.includes(searchForm.keyword)
      )
    }
    
    // 模拟分页
    const start = (pagination.current - 1) * pagination.size
    const end = start + pagination.size
    tableData.value = data.slice(start, end)
    pagination.total = data.length
    
  } catch (error) {
    ElMessage.error('获取用户列表失败')
  } finally {
    loading.value = false
  }
}

// 搜索
const handleSearch = () => {
  pagination.current = 1
  getUserList()
}

// 刷新
const handleRefresh = () => {
  getUserList()
}

// 查看用户详情
const handleView = (row: any) => {
  currentUser.value = row
  detailVisible.value = true
}

// 编辑用户
const handleEdit = (row: any) => {
  currentUser.value = row
  Object.assign(editForm, { ...row })
  editVisible.value = true
}

// 提交编辑
const handleEditSubmit = async () => {
  if (!editFormRef.value) return
  
  const valid = await editFormRef.value.validate()
  if (!valid) return

  editLoading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    // 更新用户信息
    const index = mockUsers.findIndex(item => item.id === editForm.id)
    if (index > -1) {
      Object.assign(mockUsers[index], {
        ...editForm,
        updateTime: new Date().toLocaleString()
      })
    }
    
    ElMessage.success('用户信息更新成功')
    editVisible.value = false
    getUserList()
  } catch (error) {
    ElMessage.error('更新失败')
  } finally {
    editLoading.value = false
  }
}

// 分页大小改变
const handleSizeChange = (size: number) => {
  pagination.size = size
  pagination.current = 1
  getUserList()
}

// 当前页改变
const handleCurrentChange = (current: number) => {
  pagination.current = current
  getUserList()
}

// 初始化
onMounted(() => {
  getUserList()
})
</script>

<style scoped>
.user-list {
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

.user-detail {
  padding: 0 20px;
}

.user-basic-info {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.user-avatar {
  margin-right: 20px;
}

.user-info h3 {
  margin: 0 0 8px 0;
  font-size: 20px;
  color: #303133;
}

.user-level {
  margin: 0;
}
</style>
