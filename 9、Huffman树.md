
---
#### Huffman编码 

>它是数据压缩的最基本的编码方式，它是一种不等长编码，出现概率大的符号用短码进行编码，出现概率小的符号用长码进行编码，以此来到达数据压缩的功能。是一种信源编码技术。而在Huffman编码的过程中用到的树就叫做Huffman树。  

>为了解码端方便解码（不像等长编码，解码端按固定长度进行解码），这就要使用前缀编码，前缀编码：任意一个字符的编码都不是另一个字符编码的前缀。这样解码端就可以根据这一个特点在加上编码和解码两端约定好的Huffman编码规则（字符对应的二进制前缀码）就可以进行解码了。  
>Huffman编码不做过多研究（通信领域问题）

---
#### Huffman树
##### 定义  
1. 情景
>给出下面的表格，是学生成绩的区间表格  

分数| 0~59|60~69|70~79|80~89|90~100
---|---|---|---|---|---
所占比例 | 5%|15%|40%|30%|10%

>现在要判断一个学生的成绩在哪个区间（成绩所在的等级），可以有这样的算法，如图。    

![image](https://note.youdao.com/yws/api/personal/file/45AFC9E72B1E4736BEFB533141EF14C0?method=download&shareKey=4b2c1e8fbfde698d20ce5fb2d2a654db)  

>这样判断有一定的缺陷，我们都知道成绩会大概率分布在中等和良好区间上，而算法从不及格开始判断，势必会造成判断次数的增加导致效率的低下。因此，我们可以优化一下算法。从判断80分以下开始。  

![image](https://note.youdao.com/yws/api/personal/file/A989D9CC11024FF6B00709BAB600C822?method=download&shareKey=8c3462bbc8a82f3a782c49b692186903)  
>这样的话效率就会大大的提高。   
2. Huffman树的原理  
>可以把上述的两个算法转换成对应的两颗二叉树。如下图  
![image](https://note.youdao.com/yws/api/personal/file/43C59113CFBB4242B643D1A9071ED661?method=download&shareKey=823d17bc552b6bad63ded3839047a8b4)
3. 结点的路径长度
>从一个结点到另一个结点之间额分支构成两个结点的路径，路径上的分支数目称为路径长度。  
>例如：图中左侧根结点到D的路径长度就是4.
4. 树的路径长度  
>树的根结点到各个结点的路径长度之和。  
>例如左侧树的路径长度就是1+1+2+2+3+3+4+4=20.右侧树的路径长度就是1+2+3+3+2+1+2+2=16.  
5. 权   
> 树结点的边相关树叫做权  
6. 树的带全路径长度  
>树中所有叶子结点的的带权路径长度之和  
7. Huffman树

<html>
<p><font color="#dd0000">每个结点的带权为wk,每个叶子结点的路径长度叫lk,则其中带全路径长度WPL最小的二叉树叫作Huffman树。计算上图两棵二叉树的WPL值：WPL1=5*1+15*2+40*3+30*4+10*4=315，WPL2=220。
</font></p>
<p><font color="#dd0000">这意味着，如果有10000名学生，需要判断他们的五级分制成绩，那么第一个算法需要31500次判断，而第二个算法只要22000次判断。
</font></p>
</html>

8. 怎么判断，我们构建的二叉树是不是最优的呢？（构建最优二叉树（Huffman树））  

![image](https://note.youdao.com/yws/api/personal/file/59FCE495D46D43DFACE83FD8C00272D8?method=download&shareKey=e014606aac0a283e8edc61698df2992c)  
![image](https://note.youdao.com/yws/api/personal/file/4218E759314840C5ADE6504C731C5146?method=download&shareKey=fdcdc1601c7ee80c2fc5ba4679621bf8)  
![image](https://note.youdao.com/yws/api/personal/file/EBBB0A3EA2E14FE9A94A8163E8FFAD36?method=download&shareKey=9b2e4158d4667943a60409716db4dcc7)  

>图6-12-8是Huffman树，但由于每次都要进行两次判断（比如根节点就是score(a)<80&&a>=70,两次比较才能得到结果），因此总体性能上不如我们上面讲的的方案二（WPL=220）。  

9. 构造Huffman树的Huffman算法描述  
>给定n个权值{```$ w_1,w_2,......,w_n$```}构成n棵二叉树的集合`$F=\{T_1,T_2,...,T_n\}$`，其中每棵二叉树`$T_i$`中只有一个带权为`$w_i$`的根结点，其左右子树均为空。  
>在F中选取两棵根结点的权值最小的树作为左右子树构造一棵新的二叉树，且置新的二叉树的根结点的权值为其左右子树上根结点的权值之和。   
>在F中删除这两棵树，同时将新得到的二叉树加入F中。  
>重复2和3直至F只含有一棵树为止，它就是Huffman树。  

--- 
### Huffman树的代码实现  


```java
package tree;

/**
 * @author: create by kevinYang
 * @version: v1.0
 * @description: tree
 * @date:2018/10/23
 */
public class HuffmanNode implements Node {
    private Object data;
    private int weight;
    private HuffmanNode leftChild;
    private HuffmanNode rightChild;

    public HuffmanNode() {
    }

    public HuffmanNode(Object data, int weight, HuffmanNode leftChild, HuffmanNode rightChild) {
        this.data = data;
        this.weight = weight;
        this.leftChild = leftChild;
        this.rightChild = rightChild;
    }

    public HuffmanNode(Object data, int weight) {
        this(data, weight, null, null);
    }

    public Object getData() {
        return data;
    }

    public void setData(Object data) {
        this.data = data;
    }

    public int getWeight() {
        return weight;
    }

    public void setWeight(int weight) {
        this.weight = weight;
    }

    public HuffmanNode getLeftChild() {
        return leftChild;
    }

    public void setLeftChild(HuffmanNode leftChild) {
        this.leftChild = leftChild;
    }

    public HuffmanNode getRightChild() {
        return rightChild;
    }

    public void setRightChild(HuffmanNode rightChild) {
        this.rightChild = rightChild;
    }


}


package tree;

import java.util.List;

/**
 * @author: create by kevinYang
 * @version: v1.0
 * @description: tree
 * @date:2018/10/23
 */
public class HuffmanTree {


    private HuffmanNode root;

    public HuffmanTree() {
    }

    public HuffmanTree(List<HuffmanNode> huffmanNodes) {
        createTree(huffmanNodes);
        this.root = huffmanNodes.get(0);
    }


    public void createTree(List<HuffmanNode> huffmanNodes) {
        int flag = 0;
        while (huffmanNodes.size() != 1) {

            /*将结点按照权值从小到大排序*/
            bubbleSort(huffmanNodes);
            //创建一个新结点
            HuffmanNode huffmanNode = new HuffmanNode();
            huffmanNode.setData("new node" + flag);
            /*给结点设置属性值*/
            huffmanNode.setLeftChild(huffmanNodes.get(0));
            huffmanNode.setRightChild(huffmanNodes.get(1));
            huffmanNode.setWeight(huffmanNodes.get(0).getWeight() + huffmanNodes.get(1).getWeight());
            //删除合并之前的两个结点（由于remove（index）方法删除后，后面的元素会自动向前移动，所以两次删除第一个元素即可）
            huffmanNodes.remove(0);
            huffmanNodes.remove(0);
            /*将新生成的结点加入结点集合*/
            huffmanNodes.add(0,huffmanNode);
            flag++;
        }

    }

    public void bubbleSort(int[] weights) {
        for (int j = weights.length - 1; j > 0; j--) {
            for (int i = 0; i < j; i++) {
                if (weights[i] > weights[i + 1]) {
                    int temp = weights[i];
                    weights[i] = weights[i + 1];
                    weights[i + 1] = temp;
                }
            }
        }

    }

    public void bubbleSort(List<HuffmanNode> huffmanNodes) {
        for (int j = huffmanNodes.size() - 1; j > 0; j--) {
            for (int i = 0; i < j; i++) {
                if (huffmanNodes.get(i).getWeight() > huffmanNodes.get(i + 1).getWeight()) {

                    /*List的add(int index,E element)在列表的指定位置插入指定元素（可选操作）。
                    将当前处于该位置的元素（如果有的话）和所有后续元素向右移动（在其索引中加 1）。 */
                    huffmanNodes.add(i, huffmanNodes.get(i + 1));
                    /*List的remove(int index)移除列表中指定位置的元素（可选操作）。
                    将所有的后续元素向左移动（将其索引减 1）。返回从列表中移除的元素。
                    所以这里删除i+2处的元素*/
                    huffmanNodes.remove(i+2);
                    /*这两行代码就可以完成元素位置的替换*/

                }
            }
        }

    }

    public void preOrderTraverse(HuffmanNode node) {

        if (node != null) {
            System.out.println(node.getData());
            preOrderTraverse(node.getLeftChild());
            preOrderTraverse(node.getRightChild());
        }

    }

    public HuffmanNode getRoot() {
        return root;
    }

    public void setRoot(HuffmanNode root) {
        this.root = root;
    }
}

package tree;

import org.junit.Before;
import org.junit.Test;

import java.util.ArrayList;
import java.util.List;

import static org.junit.Assert.*;

/**
 * @author: create by kevinYang
 * @version: v1.0
 * @description: tree
 * @date:2018/10/23
 */
public class HuffmanTreeTest {

    private HuffmanTree huffmanTree;

    @Before
    public void setUp() throws Exception {
        huffmanTree = new HuffmanTree();
    }

    @Test
    public void createTree() {
        List<HuffmanNode> huffmanNodes = new ArrayList<HuffmanNode>();
        HuffmanNode huffmanNode = new HuffmanNode("E",10);
        HuffmanNode huffmanNode1 = new HuffmanNode("D",30);
        HuffmanNode huffmanNode2 = new HuffmanNode("C",40);
        HuffmanNode huffmanNode3 =new HuffmanNode("B",15);
        HuffmanNode huffmanNode4=new HuffmanNode("A",5);
        huffmanNodes.add(huffmanNode);
        huffmanNodes.add(huffmanNode1);
        huffmanNodes.add(huffmanNode2);
        huffmanNodes.add(huffmanNode3);

        huffmanNodes.add(huffmanNode4);
        HuffmanTree huffmanTree1 = new HuffmanTree(huffmanNodes);
        huffmanTree1.preOrderTraverse(huffmanTree1.getRoot());

    }

}
```

```
测试结果：
new node3
C
new node2
new node1
new node0
A
E
B
D

```
>树的结构如图6-12-8。
---

