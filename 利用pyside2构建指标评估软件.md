# 利用pyside2构建指标评估软件


## 将建好的xml指标体系导入到treewidget

### 将指标体系加载进入到QTreeWidget
```
def loadxml(self,path):
     tree = ET.parse(path)
     root = tree.getroot()
     item_0 = QtWidgets.QTreeWidgetItem()
     self.xml2Qtree(root,self.treeWidget,item_0)

def xml2Qtree(self,root,item_f,item_c):
    for child in root:
        item_c = QtWidgets.QTreeWidgetItem(item_f)
        item_c.setText(0, child.get('name'))
        self.treeWidget.setItemExpanded(item_c, True)
        if len(list(child)) > 0:
           item_grandchild = QtWidgets.QTreeWidgetItem()
           self.xml2Qtree(child, item_c, item_grandchild)
```    
### 给节点添加右键评估菜单
```
def createContextMenu(self):
        self.treeWidget.setContextMenuPolicy(QtCore.Qt.CustomContextMenu)
        self.treeWidget.customContextMenuRequested.connect(
            self.showContextMenu)
        #创建菜单
        self.contextMenu = QtWidgets.QMenu(self.treeWidget)
        self.actionA = self.contextMenu.addAction(u'评估指标')
        self.actionA.triggered.connect(self.startEvaluate)
def showContextMenu(self, point):
        #判断是否点击在节点上
        index = self.treeWidget.indexAt(point)
        #如果不在则不显示菜单
        if not index.isValid():
            return
        self.currentSelectedNode = self.treeWidget.itemAt(point)
        # name = item.text(0)
        self.contextMenu.move(QtGui.QCursor().pos())
        self.contextMenu.show()
```
### 点击菜单评估按钮动作,创建打分页面和权重值设置页面
```
def startEvaluate(self):
        items = self.currentSelectedNode
        #以待评估指标为节点的树
        self.toEvalTree = items
        #3.1清空专家打分页面
        self.expertTab.clear()
        #获取所有叶节点
        nodes = self.get_last_nodes(items)
        self.lastNodes = nodes
        #nodeNames = []
        self.tableExperts = []
        for node in nodes:
            #创建打分table将tableWidget加到tab里面去
            self.tableExperts.append(self.createTableExpert())
            self.tableExperts[-1].cellClicked.connect(self.table_cell_clicked)
            self.expertTab.addTab(self.tableExperts[-1], node.text(0))

        #3.2清空权重页面
        self.weightTab.clear()
        #获取所有子节点
        allSubNodes = self.get_subtree_nodes(items)
        self.allSubNodes = allSubNodes
        #创建同一level节点的权重页面
        self.tableWeightsDict = {}
        for nd in allSubNodes:
            if nd.childCount() > 0:
                # self.tableWeights.append(self.createTableWeight(nd))
                # self.weightTab.addTab(self.tableWeights[-1],nd.text(0))
                tableWeights = self.createTableWeight(nd)
                self.weightTab.addTab(tableWeights, nd.text(0))
                self.tableWeightsDict[nd.text(0)] = tableWeights
```
打分页面
```
def createTableExpert(self):
        #创建打分table
        rows = 1
        cols = 5
        tableExpert = QTableWidget(rows, cols)
        tableExpert.setHorizontalHeaderLabels(self.nameLists)
        for row in range(rows):
            for column in range(cols):
                item = QTableWidgetItem()
                item.setFlags(QtCore.Qt.ItemIsUserCheckable |
                              QtCore.Qt.ItemIsEnabled)
                item.setCheckState(QtCore.Qt.Unchecked)
                tableExpert.setItem(row, column, item)
        #tableExpert.cellClicked.connect(self.cell_was_clicked)
        return tableExpert
```
权重值设置页面
```
def createTableWeight(self, nd):
        #按照nd的子节点创建权重表格
        childNum = nd.childCount()
        nameList = []
        for cn in range(childNum):
            nameList.append(nd.child(cn).text(0))

        table = QTableWidget(childNum, childNum)
        table.setHorizontalHeaderLabels(nameList)
        table.setVerticalHeaderLabels(nameList)

        #设置默认值，上三角为1
        #下三角cell不可编辑
        for row in range(childNum):
            for col in range(childNum):
                if (col-row) < 1:
                    item = QTableWidgetItem()
                    item.setFlags(QtCore.Qt.ItemIsEditable)
                    table.setItem(row, col, item)
                if (row-col) < 1:
                    item = QTableWidgetItem()
                    item.setText(str(1))
                    table.setItem(row, col, item)
        return table
```

### 开始利用迭代递推方式求解某一指标的评价向量
需要解决的问题：
1. pyside里的QtreeWidget不带node的level值，需要自己写函数判断当前节点的level
```
def getNodeLevel(self,tree_widget_item):
        node_level = {}
        node_name_level = {}
        nodes = self.get_subtree_nodes(tree_widget_item)   
        for node in nodes:
            level = 0
            cnode = node
            while node.parent():
                node = node.parent()
                level = level+1
                #break
            node_level[cnode]=level
            node_name_level[cnode.text(0)] = level
        return node_level,node_name_level
```
2. 从最大level层开始，计算所有节点的评价值,计算当前指标，只要关注其子指标权重及相应的评分即可
eval_value = weight_current_node_childs*[child1_value;child2_value;...]