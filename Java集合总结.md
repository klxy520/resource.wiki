# 1.Java集合总述
  ## 1.1在集合框架的类继承体系中，最顶层有两个接口：collection和Map
     Collection表示一组纯数据
     Map表示一组key-value对
# 2.collection集合
    ## 2.1Collection体系中有三种集合：Set、List、Queue
     Set(集)： 元素是无序的且不可重复。
     list(列表)：元素是有序的且可重复。
     Queue(队列)：封装了数据结构中的队列。
    ## 2.2List：元素是有序的，而且可以重复。通过索引可以访问每个元素。
     list集合分为ArrayList、LinkedList、Vector
     ### 2.2.1 ArrayList 
        1. 底层实现是数组, 问元素效率高,即查询快、插入、修改、删除元素慢 线程 不安全
        2. ArrayList数组是一个可变数组，可以存取包括null在内的所有元素
        3.每个ArrayList实例都有一个容量，该容量是指用来存储列表元素的数组的大小
        4.随着向ArrayList中不断增加元素，其容量自动增长
        5.自动增长会带来数据向新数组的重新拷贝
      ### 2.2.2LinkedList
      ### 2.2.3 Vector
   