<template>
  <div class="query-test-page">
    <!-- 查询条件区域（封装的 el-form 组件） -->
    <el-card class="query-card" shadow="hover">
      <div slot="header" class="card-header">
        <i class="el-icon-search"></i>
        <span>查询条件</span>
      </div>
      <QueryForm
        :id-validator="validateLong"
        :id-input-handler="handleIdInput"
        @search="handleSearch"
      />
    </el-card>

    <!-- 数据表格 -->
    <el-card class="table-card" shadow="hover">
      <div slot="header" class="card-header">
        <i class="el-icon-s-grid"></i>
        <span>数据列表</span>
      </div>
      <el-table :data="filteredData" border style="width: 100%">
        <el-table-column prop="id" label="ID" width="240" align="center" />
        <el-table-column prop="name" label="名称" align="center" />
        <el-table-column prop="status" label="状态" width="120" align="center">
          <template slot-scope="{ row }">
            <el-tag :type="row.status === '1' ? 'success' : 'info'">
              {{ row.status === '1' ? '启用' : '停用' }}
            </el-tag>
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
</template>

<script>
import QueryForm from './QueryForm.vue';

const LONG_MIN = -9223372036854775808n; // -2^63
const LONG_MAX = 9223372036854775807n; // 2^63 - 1

export default {
  name: 'QueryFormTest',
  components: {
    QueryForm
  },
  data() {
    return {
      // 全部数据（id 使用字符串，避免超长 long 精度丢失）
      tableData: [
        { id: '1', name: '张三', status: '1' },
        { id: '100', name: '李四', status: '0' },
        { id: '1000000', name: '王五', status: '1' },
        { id: '9223372036854775807', name: '赵六（long 最大值）', status: '1' },
        { id: '5', name: '孙七', status: '0' }
      ],
      filteredData: []
    };
  },
  created() {
    this.filteredData = this.tableData.slice();
  },
  methods: {
    // 自定义校验：判断输入是否为 long 类型（整数，且在 long 范围内）
    validateLong(rule, value, callback) {
      if (value === null || value === undefined || value === '') {
        callback();
        return;
      }
      const str = String(value).trim();
      if (!/^-?\d+$/.test(str)) {
        callback(new Error('请输入 long 类型整数'));
        return;
      }
      try {
        const n = BigInt(str);
        if (n < LONG_MIN || n > LONG_MAX) {
          callback(new Error('数值超出 long 类型范围（-2^63 ~ 2^63-1）'));
          return;
        }
        callback();
      } catch (e) {
        callback(new Error('请输入合法的 long 类型整数'));
      }
    },
    // ID 输入处理：只允许输入数字，并去除前导 0（保留单个 0）
    handleIdInput(val) {
      let filtered = String(val).replace(/\D/g, '');
      filtered = filtered.replace(/^0+(?=\d)/, '');
      return filtered;
    },
    handleSearch(params) {
      this.filteredData = this.tableData.filter((item) => {
        const idMatch = !params.id || item.id === params.id;
        const nameMatch = !params.name || item.name.indexOf(params.name) > -1;
        const statusMatch = !params.status || item.status === params.status;
        return idMatch && nameMatch && statusMatch;
      });
    }
  }
};
</script>

<style scoped>
.query-test-page {
  min-height: 100vh;
  padding: 24px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.query-card,
.table-card {
  max-width: 960px;
  margin: 0 auto 16px;
  border-radius: 12px;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 16px;
  font-weight: 600;
  color: #303133;
}

.card-header i {
  font-size: 18px;
  color: #409eff;
}
</style>
