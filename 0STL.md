# `vector`变长数组

访问方式分为下标访问和迭代器访问

可以把迭代器看作是一种类似指针的东西：`vector<typename>::iterator it;`。它不是和Java中一样的“头”，而是表示一个位置。

可以通过`*it`访问内部的元素

```cpp
vector<int>::iterator it=vi.begin();
for(int i=0;i<vi.size();i++)
{
    cout<<*(it+i)<<endl;
}
```

除此之外，迭代器还实现了两种自加操作，`++it`和`it++`

```cpp
for(vector<int>::iterator it=vi.begin();it!=vi.end();ut++)
{
    cout<<*it<<endl;
}
```

实际使用更推荐后者，因为通过指针移位只能对随机访问迭代器如vector和string成立，对`list`、`set`、`map`就不行。另外，迭代器的类型`vector<typename>::iterator`可以使用`auto`代替。

## `push_back()`

在vector后面添加一个元素，时间复杂度为O(1)

## `pop_back()`

删除vector的尾元素，时间复杂度为O(1)

## `size()`

用来获取vector中元素的个数，时间复杂度为O(1)，返回的是unsigned类型，这一点对所有STL容器来说都是一样的

```cpp
#include<bits/stdc++.h>
using namespace std;
int main()
{
	vector<int> a(10005);
	a.push_back(1);
	cout<<*a.begin()<<endl;
	cout<<a.size()<<endl;
	return 0;
}
//0
//10006
```

## `clear()`

清空所有元素，时间复杂度为O(n)

## `insert()`

`insert(it,x)`向it处插入一个元素x，时间复杂度O(n)

## `erase()`

有两种用法，时间复杂度均是O(n)：

- `erase(it)`删除it处元素
- `erase(first,last)`删除[first,last)内的所有元素

# `set`的常见用法

set翻译为集合，是一个内部自动有序且不包含重复元素的容器。可以解决去掉重复元素的情况，而且这些元素比较大或不是interesting型而没法直接开列表。

`set<typename>`，内部元素自动递增排序。

访问内部元素使用迭代器自增。

## `insert()`

`insert(x)`将x插入set容器，自动递增排序和去重，时间复杂度O(logn)

## `find()`

`find(value)`返回set中对应值为value的迭代器，时间复杂度为O(logn)

```cpp
set<int> s;
s.insert(1);
s.insert(2);
s.insert(3);
cout<<*(s.find(2))<<endl;
```

## `erase()`

删除单个元素`st.erase(it)`，时间复杂度O(1)或者`st.erase(value)`，时间复杂度O(logn)，value为对应元素

删除区间元素：`st.erase(first,last)`，first和last都是迭代器。

## `size()`

获取元素个数，时间复杂度O(1)

## `clear()`

清空set中所有元素，时间复杂度为O(N)

-------------

## 常见用途

最主要作用是自动去重并按升序排序，碰到需要去重但是不方便直接开数组的情况可以尝试用set解决。

set中元素是唯一的，如果需要处理不唯一的情况，需要使用`multiset`。

处理只去重但不排序的情况，使用`unordered_set`，速度比set快得多。

----------

# `string`

定义方法和基本数据类型相同，string后面跟上变量名即可

加法实现字符串拼接，比较使用字典序。

## `length()/size()`

返回string长度

## `insert()`

- `insert(pos,string)`，在pos位置插入字符串string，时间复杂度为O(n)
- `insert(it,it2,it3)`，it为字符串的欲插入位置，it2和it3为待插字符串的首尾迭代器，表示串[it2,it3)被插到it位置上

## `erase()`

- `erase(it)`
- `erase(first,last)`，first和last是迭代器
- `erase(pos,length)`，从某个位置开始删除length个字符

## `clear()`

清除数据，时间复杂度为O(1)

## `substr()`

`substr(pos,len)`返回从pos号位开始、长度为len的子串，时间复杂度为O(len)

## `find()`

`str.find(str2)`返回str2在str中第一次出现的位置，如果str2不是str的子串，返回`string::npos`，这是一个常数，本身值为-1，类型是unsigned_int，实际上可看作4294967295

## `replace`

`str.replace(pos,len,str2)`，把从pos开始len长度的子串替换成str2

`str.replace(it1,it2,str2)`，同理，左闭右开

--------

# `map`

`map<typename1,typename2> mp`

## `find()`

`find(key)`返回键为key映射的迭代器，时间复杂度O(logn)

`mp.erase(find(key))`

`mp.erase(key)`

## `size()`

获取map中映射的对数，时间复杂度O(1)

## `clear()`

清空

--------

# `queue`

## `push()`

## `front()/back()`

## `pop()`

## `empty()`

## `size()`

## 注意

使用`front()`和`pop()`前需要用`empty()`判断队列是否为空

双端队列`deque`，前后都可以插入

```cpp
deque<int> dq;
dq.push_front(1);
dq.push_back(1);
dq.pop_back();
dq.pop_front();
```

-----------------------

# `priority_queue()`

优先队列，用堆实现

只能通过`top()`访问堆顶元素

## 函数

- `push()`
- `top()`
- `pop()`
- `empty()`
- `size()`

## 优先级设置

```cpp
priority_queue<int> q;//默认大顶堆
priority_queue<int,vector<int>,less<int> > q;//数字越大优先级越大
priority_queue<int,vector<int>,greater<int> > q2;//小顶堆
```

------

# `stack`

栈，可以通过模拟递归来防止爆栈。

- `push()`
- `top()`
- `pop()`
- `empty()`

----------

# `pair`

和结构体类似

```cpp
typedef struct pair{
    int first;
    int second;
}pair;
//初始化
pair a={1,2};
pair a(1,2);
```

```cpp
pair<int,int> a={1,2};
pair<int,int> a(1,2);
```

可以直接比较大小，规则是先比first再比second

---

# `algorithm`常用函数

- `max()、min()、abs()`

- `swap(x,y)`交换xy的值

- `reverse(it,it2)`将数组指针在[it,it2)中的元素翻转或者迭代器在[it,it2)范围内的元素反转

- `next_permutation()`给出一个序列在全排列中的下一个序列，会修改原序列且返回值是bool类型，当不存在下一个排列时返回false

  ```cpp
  #include<bits/stdc++.h>
  using namespace std;
  int main()
  {
  	vector<int> a(3);
  	a={1,2,3};
  	next_permutation(a.begin(),a.end());
  	for(auto it=a.begin();it!=a.end();it++)
  	{
  		cout<<*it<<' ';
  	}
  	return 0;
  }
  //输出1 3 2
  ```

  求一个序列的全排列如下

  ```cpp
  #include<bits/stdc++.h>
  using namespace std;
  int main()
  {
  	vector<int> a(3);
  	a={1,2,3};
  	do{
  		cout<<a[0]<<' '<<a[1]<<' '<<a[2]<<endl;
  	}while(next_permutation(a.begin(),a.end()));
  	return 0;
  }
  ```

- `fill()`把某一区间赋值为某个相同的值

- `sort()`排序：

  ```cpp
  sort(首地址元素(必填),尾元素的下一个地址(必填),比较函数(非必填));
  ```

  如果不写比较函数，默认求前面的区间递增排序

  比较函数的写法：

  ```cpp
  bool cmp(int a,int b)
  {
      return a>b;//降序
  }
  ```

  结构体数组排序：

  ```cpp
  struct node{
      int x;
      int y;
  };
  bool cmp(node a,node b)
  {
      if(a.x!=b.x)return a.x>b.x;
      else return a.y<b.y;
  }
  ```

  要注意的是只有vector、string、deque是可以使用sort的，本身有序的不允许使用

- `lower_bound()`和`upper_bound()`，需要在有序的数组或容器中使用

  `lower_bound(first,last,val)`用来寻找在数组或容器的[first,last)范围内第一个值大于等于val的元素的位置，如果是数组，返回该位置的指针，如果是容器，就返回该位置的迭代器

  `upper_bound(first,last,val)`用来寻找在数组或容器的[first,last)范围内第一个值大于val的元素的位置

  如果没有需要寻找的元素，均返回可以插入该元素的位置的指针或者迭代器