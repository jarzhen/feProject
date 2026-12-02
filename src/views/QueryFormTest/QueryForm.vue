<template>
  <el-form ref="form" :model="form" :rules="rules" inline>
    <el-form-item label="ID" prop="id">
      <el-input
        v-model="form.id"
        placeholder="请输入 long 类型 ID"
        class="control-input"
        clearable
        @input="onIdInput"
      />
    </el-form-item>

    <el-form-item label="名称" prop="name">
      <el-input
        v-model="form.name"
        placeholder="请输入名称"
        class="control-input"
        clearable
      />
    </el-form-item>

    <el-form-item label="状态" prop="status">
      <el-select
        v-model="form.status"
        placeholder="请选择状态"
        class="control-input"
        clearable
      >
        <el-option label="启用" value="1" />
        <el-option label="停用" value="0" />
      </el-select>
    </el-form-item>

    <el-form-item>
      <el-button type="primary" icon="el-icon-search" @click="handleSearch">
        查询
      </el-button>
      <el-button icon="el-icon-refresh" @click="handleReset">
        重置
      </el-button>
    </el-form-item>
  </el-form>
</template>

<script>
export default {
  name: 'QueryForm',
  props: {
    // 由父页面传入：ID 自定义校验函数
    idValidator: {
      type: Function,
      required: true
    },
    // 由父页面传入：ID 输入处理函数（过滤 + 去前导零）
    idInputHandler: {
      type: Function,
      required: true
    }
  },
  data() {
    return {
      form: {
        id: '',
        name: '',
        status: ''
      },
      rules: {
        id: [{ validator: this.idValidator, trigger: 'blur' }],
        name: [
          { max: 20, message: '长度不能超过 20 个字符', trigger: 'blur' }
        ]
      }
    };
  },
  methods: {
    onIdInput(val) {
      const processed = this.idInputHandler(val);
      if (processed !== val) {
        this.form.id = processed;
      }
    },
    handleSearch() {
      this.$refs.form.validate((valid) => {
        if (!valid) {
          return;
        }
        this.$emit('search', { ...this.form });
      });
    },
    handleReset() {
      this.$refs.form.resetFields();
      this.$emit('search', { id: '', name: '', status: '' });
    }
  }
};
</script>

<style scoped>
.control-input {
  width: 200px;
}
</style>
