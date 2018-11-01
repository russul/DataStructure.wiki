
---
ADT 树（tree）  
Data   
 &nbsp;&nbsp;树是由一个根结点和若干棵子树构成。树中结点具有相同数据类型及层次结构  
Operation  
 &nbsp;&nbsp;initTree（）：构造一棵空树  
 &nbsp;&nbsp;destroyTree():销毁树  
 &nbsp;&nbsp;createTree(definition):按照definition中给出的定义构造树  
 &nbsp;&nbsp;clearTree():若树存在将树T清为空树  
 &nbsp;&nbsp;isEmpty():是否为空树  
 &nbsp;&nbsp;treeDepth():树的深度  
 &nbsp;&nbsp;root（）：返回树的根  
 &nbsp;&nbsp;value（cur_e）:返回该节点的值  
 &nbsp;&nbsp;assign（cur_e,value）:给该节点赋值  
 &nbsp;&nbsp;parent(cur_e):返回非根结点的双亲  
 &nbsp;&nbsp;leftChild（cur_e）：返回该节点的左孩子  
 &nbsp;&nbsp;rightSibing(cur_e):返回该节点的右兄弟  
 &nbsp;&nbsp;insertChild(p,i,c)：插入c为树中p节点的第i棵子树  
 &nbsp;&nbsp;deleteChild(p,i):删除树中p节点的第i棵子树  
EndADT
 

---

ADT的Java实现

```
package tree;

/**
 * @author: create by kevinYang
 * @version: v1.0
 * @description: tree
 * @date:2018/10/14
 */
public interface Tree {
    Tree initTree();

    void destroyTree();

    Tree createTree(String definition);

    void clearTree();

    boolean isEmpty();

    int treeDepth();

    Node root();

    Object value(Node cur_e);

    void assign(Node cur_e, Object value);

    Node parent(Node cur_e);

    Node leftChild(Node cur_e);

    Node rightSibling(Node cur_e);

    void InsertChild(Node p, int i, Node c);

    void deleteChild(Node p, int i);
}

```

