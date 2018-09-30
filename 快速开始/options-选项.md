### 核心方法

语法: layui.treetable(options);

```
layui.use(['form', 'treetable', 'layer'], function(){
  layui.treetable(options);
});
```

> options是一个对象参数，可支持的key如下表

参数|类型|描述
---|---|---
elem|string|指定元素的选择器
nodes|object|节点数据，详细格式见下表
layout|object|列表头元素，详细格式见下表
spreadable|boolean|设置是否展开，默认false
checkbox|boolean|是否添加checkbox，默认false

> 节点数据格式nodes

| 参数 | 类型   | 描述   |
|------|--------|--------|
| name | string |节点名称 |
|spread|boolean |是否展开状态（默认false）|
|children|object|`children: [{name: '子节点',spread: true,children: [{name: '子子节点',children: [……]}]}, {……}]  `|
| id | string |id, 不能重复 |
|checked|boolean|在checkbox为true的情况下，设置该节点是否勾选|

> 列表头元素layout

| 参数        | 类型     | 描述                         |
|-------------|----------|------------------------------|
| name        | string   | 表头单元格名称               |
| headerClass | string   | 表头单元格样式               |
| colClass    | string   | 表单该列的样式               |
| style       | string   | 自定义风格                   |
| treeNodes   | boolean  | 对应的nodes,该列显示树形菜单 |
| render      | function | 自定义内容                   |

> 自定义的render


```
var layout = [
        {name: '菜单名称', treeNodes: true, headerClass: 'value_col', colClass: 'value_col', style: 'width: 60%'},
        {name: '操作', headerClass: 'value_col', colClass: 'value_col', style: 'width: 20%', render: function(row) {
            return '<a class="layui-btn layui-btn-danger layui-btn-mini" onclick="del('+row.id+')"><i class="layui-icon">&#xe640;</i> 删除</a>';   //列渲染
        }},
];
```

> 展示

![输入图片说明](https://images.gitee.com/uploads/images/2018/0914/105502_291c2cb8_980808.png "屏幕截图.png")


