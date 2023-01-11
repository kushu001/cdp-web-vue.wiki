#### 说明
cdp-table 表格组件是自已封装的一个表格组件，通过配置化的方案，快速实现一个列表页面，扩展性强
##### 一、表格组件功能结构如下
![image.png](https://cdn.nlark.com/yuque/0/2023/png/1028386/1673355964119-58d1432f-b9c3-4273-9221-f6bc68a5fa0c.png#averageHue=%23fdf3f1&clientId=u5b099748-bbab-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=459&id=u63c57fc1&margin=%5Bobject%20Object%5D&name=image.png&originHeight=918&originWidth=2500&originalType=binary&ratio=1&rotation=0&showTitle=false&size=231930&status=done&style=none&taskId=ue202ed89-49ed-4bd3-a007-5ecf4c8a56c&title=&width=1250)

- 查询区域：用来设置条件查询的区域
- 表格操作区域： 针对多行记录(或者其它功能)操作的区域
- 表格行内操作区域： 对单行记录(或者其它功能)操作的区域
- 表格分页区域：用于进行表格记录分页设置的区域
##### 二、列表页面配置
```html
<template>
  <div>
    <cdp-table :table-config="tableConfig" />
  </div>
</template>
```
```javascript
<script>
import CdpTable from '@/components/cdp-ui/cdp-template/cdp-table' //引入组件

export default {
  components: {
    CdpTable
  },
  data() {
    return {
      tableConfig: {
        title: '账户', // 新增｜修改｜编辑 时弹窗标题
        // url: '/api/v1/account', // 用于列表|新增｜编辑｜查看 的接口 后台接口需要设置同一接口的不同请求GET|POST|UPDATE|DELETE
        url: {        // url也可以针对不同的功能设置不同的接口（只针对默认操作有效）
          queryUrl:'',
          addUrl:'',
          editUrl:'',
          viewUrl:'',
          deleteUrl:''
        },
        hOpn: {  //用于配置默认组件和扩展组件
          extra: [
            { name: 'ResetPassword', path: 'system/account' }
          ]
        },
        rOpn: {  //用于配置默认组件和扩展组件
          extra: [
            { name: 'ResetPassword', path: 'system/account' }
          ]
        },
        permissions: { 'AddButton': ['system:account:add'], 'EditButton': ['system:account:edit'], 'ViewButton': ['system:account:view'], 'DeleteButton': ['system:account:delete'], 'ResetPassword': ['system:account:resetPassword'] }, //设置操作权限
        columns: [ // 设置表格列信息、新增表单、编辑表单、查看信息的配置
          {
            name: 'username',
            type: 'input',
            label: '账号',
            formConfig: { //表单配置信息
              rules: [{ required: true, message: '账号不能为空' }] // 设置表单校验规则
            }
          },
          {
            name: 'name',
            formConfig: {
              name: 'user_id',
              type: 'user-select-table'	// 设置表单组件类型
            },
            label: '用户名'
          },
          {
            name: 'nickname',
            type: 'input',
            label: '昵称'
          },
          {
            name: 'role_name', //表格列属性｜也是表单默认prop属性值
            width: 250, //表格列宽度
            formConfig: {
              name: 'role_ids', // 表单的prop
              type: 'select',
              key: 'id', 	// 下拉组件的key属性
              value: 'name', // 下拉组件的value 属性
              multiple: true, // 是否多选
              url: '/api/v1/role/all', //下拉组件数据接口
              rules: [{ required: true, message: '角色不能为空', trigger: 'blur' }]
            },
            searchConfig: { //查询表单配置
              hidden: true
            },
            label: '角色'
          },
          {
            name: 'enabled',
            label: '启用状态',
            type: 'switch',
            align: 'center',
            formConfig: {
              type: 'switch'
            },
            searchConfig: {
              type: 'select'
            },
            data: [ 
              { key: false, value: '禁用', type: 'info' },
              { key: true, value: '启用', type: 'success' }
            ]
          },
          {
            name: 'create_time',
            type: 'date',
            label: '创建时间',
            width: 180,
            formConfig: {
              type: 'date',
              hidden: true
            },
            searchConfig: {
              type: 'date',
              hidden: true
            }
          }
        ]
      }
    }
  }
}
</script>

```


