# Maximum Subarray

## Leet code Link - https://leetcode.com/problems/maximum-subarray/description/

## Complexity - Medium

## Description
Given an integer array nums, find the 
subarray
 with the largest sum, and return its sum.

 

#### Example 1:
```
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: The subarray [4,-1,2,1] has the largest sum 6.
```
#### Example 2:
```
Input: nums = [1]
Output: 1
Explanation: The subarray [1] has the largest sum 1.
```
#### Example 3:
```
Input: nums = [5,4,-1,7,8]
Output: 23
Explanation: The subarray [5,4,-1,7,8] has the largest sum 23.
 ```

#### Constraints:
```
1 <= nums.length <= 105
-104 <= nums[i] <= 104
 ```

Follow up: If you have figured out the O(n) solution, try coding another solution using the divide and conquer approach, which is more subtle.

## Solution
We can use brute force algorithm where we can have 2 loops and 3rd inner loop to calculate sum from i to j of above loops. This approach is very costly and takes O(n^3).

Instead we can store the prefix sum and just add the num while moving the loop that way we only need 2 loops.

But there is even better approach where we can use two pointers and as we move the window decrement the window size if the prefix is negative. This way we gt  rid of all the negative sum and leads to max value.

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int prefix= 0; int maxsum = Integer.MIN_VALUE;
        int l=0; int r =0;
        while(r<nums.length){
            if(prefix<0){
                prefix-=nums[l];
                l++;
                continue;
            }
            prefix+=nums[r];
            maxsum = Math.max(maxsum,prefix);
            r++;
        }
        return maxsum;
    }
}

```
Time complexity: O(N), where N is the length of nums.

We iterate through every element of nums exactly once.

Space complexity: O(1)

No matter how long the input is, we are only ever using 2 variables: currentSubarray and maxSubarray.