# 题目
写一个方法和测试用例。方法入参为两个列表，分别找出两个列表的所有元素中最大的和最小的3个元素（非重复）。
列表中元素为整型，且长度均不小于3。
注意：
1. 中间存储可以使用List，Set，Integer[]或其他基础类型，不允许使用jdk中其他数据类型。
2. 若要排序，请不要使用对象自带的任何排序方法，比如sort。

# 解答
```java

import java.util.*;

public class TestMain {

    public static class Result {
        List<Integer> maxThree;
        List<Integer> minThree;

        public Result(List<Integer> max, List<Integer> min) {
            this.maxThree = max;
            this.minThree = min;
        }
    }

    // 方法实现
    public static Result findMaxMinThree(List<Integer> list1, List<Integer> list2) {
        if (list1.size() < 3 || list2.size() < 3) {
            System.out.println("入参列表要求长度均不可以小于3。返回空");
            return null;
        }
        // 合并并去重
        Set<Integer> numbers = new HashSet<>();
        numbers.addAll(list1);
        numbers.addAll(list2);

        // 初始化最大和最小值
        Integer max1 = null, max2 = null, max3 = null;
        Integer min1 = null, min2 = null, min3 = null;

        for (Integer number : numbers) {
            // 更新最大值
            if (max1 == null || number > max1) {
                max3 = max2;
                max2 = max1;
                max1 = number;
            } else if (max2 == null || number > max2) {
                max3 = max2;
                max2 = number;
            } else if (max3 == null || number > max3) {
                max3 = number;
            }

            // 更新最小值
            if (min1 == null || number < min1) {
                min3 = min2;
                min2 = min1;
                min1 = number;
            } else if (min2 == null || number < min2) {
                min3 = min2;
                min2 = number;
            } else if (min3 == null || number < min3) {
                min3 = number;
            }
        }

        List<Integer> maxList = new ArrayList<>(3);
        if (max1 != null) maxList.add(max1);
        if (max2 != null) maxList.add(max2);
        if (max3 != null) maxList.add(max3);

        List<Integer> minList = new ArrayList<>(3);
        if (min1 != null) minList.add(min1);
        if (min2 != null) minList.add(min2);
        if (min3 != null) minList.add(min3);

        if(minList.size()<3 ){
            System.out.println("最终查找的最小3个数不足3个，size="+minList.size());
        }
        if(maxList.size()<3 ){
            System.out.println("最终查找的最大3个数不足3个，size="+maxList.size());
        }

        return new Result(maxList, minList);
    }

   // 测试用例
    public static void main(String[] args) {
        // 正向测试用例
        List<Integer> list1Positive = Arrays.asList(5, 2, 9, 1, 7, 3, 8, 4);
        List<Integer> list2Positive = Arrays.asList(6, 10, 1, 3, 2, 8, 5);
        Result resultPositive = findMaxMinThree(list1Positive, list2Positive);
        System.out.println("最大三个数: " + resultPositive.maxThree);
        System.out.println("最小三个数: " + resultPositive.minThree);
        System.out.println("-----------------");

        // 反向测试用例（包含重复元素）
        List<Integer> list1Reverse1 = Arrays.asList(1, 2, 3, 3, 4, 5, 5);
        List<Integer> list2Reverse1 = Arrays.asList(5, 6, 1, 2, 3, 7);
        Result resultReverse1 = findMaxMinThree(list1Reverse1, list2Reverse1);
        System.out.println("最大三个数: " + resultReverse1.maxThree);
        System.out.println("最小三个数: " + resultReverse1.minThree);
        System.out.println("-------用例分割线----------");

        // 反向测试用例（一个列表为空）
        List<Integer> list1Reverse3 = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> list2Reverse3 = new ArrayList<>();
        Result resultReverse3 = findMaxMinThree(list1Reverse3, list2Reverse3);
        if (resultReverse3 != null) {
            System.out.println("最大三个数: " + resultReverse3.maxThree);
            System.out.println("最小三个数: " + resultReverse3.minThree);
        }
        System.out.println("-------用例分割线----------");

        // 反向测试用例（空列表）
        List<Integer> list1Reverse2 = new ArrayList<>();
        List<Integer> list2Reverse2 = new ArrayList<>();
        Result resultReverse2 = findMaxMinThree(list1Reverse2, list2Reverse2);
        if (resultReverse2 != null) {
            System.out.println("最大三个数: " + resultReverse2.maxThree);
            System.out.println("最小三个数: " + resultReverse2.minThree);
        }
        System.out.println("-------用例分割线----------");

        // 反向测试用例（一个列表为空）
        List<Integer> list1Reverse4 = Arrays.asList(1, 2);
        List<Integer> list2Reverse4 = new ArrayList<>();
        Result resultReverse4 = findMaxMinThree(list1Reverse4, list2Reverse4);
        if (resultReverse4 != null) {
            System.out.println("最大三个数: " + resultReverse4.maxThree);
            System.out.println("最小三个数: " + resultReverse4.minThree);
        }
        System.out.println("-------用例分割线----------");

        // 反向测试用例（全为一个值）
        List<Integer> list1Reverse5 = Arrays.asList(1, 1, 1, 1, 1);
        List<Integer> list2Reverse5 = Arrays.asList(2, 2, 2);
        Result resultReverse5 = findMaxMinThree(list1Reverse5, list2Reverse5);
        if (resultReverse5 != null) {
            System.out.println("最大三个数: " + resultReverse5.maxThree);
            System.out.println("最小三个数: " + resultReverse5.minThree);
        }
        System.out.println("-------用例分割线----------");
    }

    // 时间复杂度分析：
    // 遍历两个列表并去重的时间复杂度为O(n)，其中n为两个列表元素总数
    // 在遍历过程中寻找最大和最小值的时间复杂度为O(1)
    // 因此，总时间复杂度为O(n)

    // 空间复杂度分析：
    // 储存两个列表元素的HashSet需要O(n)的空间
    // 存储最大和最小值的变量以及结果列表需要常数级别的空间
    // 因此，总空间复杂度为O(n)
}
```


# 测试结果
```java

最大三个数: [10, 9, 8]
最小三个数: [1, 2, 3]
-------用例分割线----------

最大三个数: [7, 6, 5]
最小三个数: [1, 2, 3]
-------用例分割线----------

入参列表要求长度均不可以小于3。返回空
-------用例分割线----------

入参列表要求长度均不可以小于3。返回空
-------用例分割线----------

入参列表要求长度均不可以小于3。返回空
-------用例分割线----------

最终查找的最小3个数不足3个，size=2
最终查找的最大3个数不足3个，size=2
最大三个数: [2, 1]
最小三个数: [1, 2]
-------用例分割线----------

```



