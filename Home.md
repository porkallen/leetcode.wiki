# Leetcode Notes.md

Created By: Allen Chen
Last Edited: Apr 05, 2020 11:16 PM
Tags: Coding

## Terminology

- List
    - palindromic (回文)
    - dic order /lexicographical order (A->Z)
    - in-place algorithm (No memory utilized)
    - coordinate (座標)
    - parentheses (括號)
    - quotient (商)
    - dividend (被除數)/divisor(除數)
    - permutation (排列)
    - concatenate (串聯)
    - sub array sum = K # Practices —

## Topic

- Binary Search
    - [Leetcode][911] Online Election In an election, the i-th vote was cast for persons[i] at time times[i].

            Now, we would like to implement the following query function: TopVotedCandidate.q(int t) will return the number of the person that was leading the election at time t.
            
            Votes cast at time t will count towards our query. In the case of a tie, the most recent vote (among tied candidates) wins.
            
            Example 1:
            
            Input: ["TopVotedCandidate","q","q","q","q","q","q"], [[[0,1,1,0,0,1,0],[0,5,10,15,20,25,30]],[3],[12],[25],[15],[24],[8]]
            Output: [null,0,1,1,0,0,1]
            Explanation: 
            At time 3, the votes are [0], and 0 is leading.
            At time 12, the votes are [0,1,1], and 1 is leading.
            At time 25, the votes are [0,1,1,0,0,1], and 1 is leading (as ties go to the most recent vote.)
            This continues for 3 more queries at time 15, 24, and 8.
            
            Note:
            
            1 <= persons.length = times.length <= 5000 0 <= persons[i] <= persons.length times is a strictly increasing array with all elements in [0, 10^9]. TopVotedCandidate.q is called at most 10000 times per test case. TopVotedCandidate.q(int t) is always called with t >= times[0].

        Solution

            class TopVotedCandidate(object):
            
            def __init__(self, persons, times):
                """
                :type persons: List[int]
                :type times: List[int]
                """
                self.dp = []
                self.dp.append((times[0],persons[0]))
                curVoter = persons[0]
                maxVal = 1
                d = collections.defaultdict(int)
                d[persons[0]] += 1
                for i in range(1,len(persons)):
                    d[persons[i]] += 1
                    if maxVal <= d[persons[i]] + 1:
                        maxVal = d[persons[i]] + 1
                        voter = persons[i]
                    if curVoter != voter:
                        #print times[i],curVoter,voter
                        self.dp.append((times[i],voter))
                        curVoter = voter
            
            def q(self, t):
                """
                :type t: int
                :rtype: int
                """
                left,right = 0, len(self.dp)
                while left < right:
                    m = left + (right - left)/ 2
                    #print m,self.dp[m][0],t
                    if self.dp[m][0] < t:
                        left = m + 1
                    else:
                        right = m
                #print t,left
                if (left != len(self.dp) and self.dp[left][0] == t) or left == 0:
                    return self.dp[left][1]
                else:
                    return self.dp[left - 1][1]

    - [Leetcode][33] Search in Rotated Sorted Array

            Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.
            
            (i.e., [0,1,2,4,5,6,7] might become [4,5,6,7,0,1,2]).
            
            You are given a target value to search. If found in the array return its index, otherwise return -1.
            
            You may assume no duplicate exists in the array.
            
            Your algorithm’s runtime complexity must be in the order of O(log n).
            
            Example 1:
            
            Input: nums = [4,5,6,7,0,1,2], target = 0
            Output: 4
            Example 2:
            
            Input: nums = [4,5,6,7,0,1,2], target = 3
            Output: -1

        Solution: - Since there are two ordered arrays in one array and the smallest one must be in the right one, use Bsearch to search the right array and find idx - Divide this array by the idx, and do B search to find the target in this two arrays.

            public int search(int[] nums, int target) {
                int ret = -1;
                if(nums.length <= 0)
                    return ret;
                int left = 0, right = nums.length - 1;
                while(left < right) {
                    int mid = left + (right - left)/2;
                    if(nums[mid] < nums[right]) {
                        right = mid; 
                    }
                    else {
                        left = mid + 1;
                    }
                }
                int sIdx = left;
                if(target < nums[sIdx])
                    return ret;
            
            
                int leftTarget = lowerbound(nums, 0, sIdx, target);
                int rightTarget = lowerbound(nums, sIdx , nums.length, target);
            
                //System.out.printf("%d %d \n", leftTarget, rightTarget);
                if(leftTarget != sIdx && nums[leftTarget] == target)
                    return leftTarget;
                if(rightTarget != nums.length && nums[rightTarget] == target)
                    return rightTarget;
                return ret;  
            }

    - [Leetcode][34] Find First and Last Position of Element in Sorted Array

            Given an array of integers nums sorted in ascending order, find the starting and ending position of a given target value.
            
            Your algorithm’s runtime complexity must be in the order of O(log n).
            
            If the target is not found in the array, return [-1, -1].
            
            Example 1:
            
            Input: nums = [5,7,7,8,8,10], target = 8
            Output: [3,4]
            Example 2:
            
            Input: nums = [5,7,7,8,8,10], target = 6
            Output: [-1,-1]

        Solution: - Use lowerbound and upperbound bsearch to resolve this issue

            public int lowbound(int[] nums, int target) {
                int left = 0, right = nums.length;
                while(left < right) {
                    int m = left + (right -left)/2;
                    if(target > nums[m])
                        left = m + 1;
                    else 
                        right = m;
                }
                return left;
            }
            public int upperbound(int[] nums, int target) {
                int left = 0, right = nums.length;
                while(left < right) {
                    int m = left + (right -left)/2;
                    if(target >= nums[m])
                        left = m + 1;
                    else 
                        right = m;
                }
                return left;
            }
            ...
            
            int leftBound = lowbound(nums,target);
            int rightBound = upperbound(nums,target);
            //System.out.printf("%d %d \n",leftBound,rightBound);
            if(leftBound < nums.length && nums[leftBound] == target){
                int[] ret = {leftBound, rightBound - 1};
                return ret;

    - [Leetcode][524] Longest Word in Dictionary through Deleting

        Given a string and a string dictionary, find the longest string in the dictionary that can be formed by deleting some characters of the given string. If there are more than one possible results, return the longest word with the smallest lexicographical order. If there is no possible result, return the empty string.

            Example 1:
            Input:
            s = "abpcplea", d = ["ale","apple","monkey","plea"]
            
            Output: 
            "apple"
            Example 2:
            Input:
            s = "abpcplea", d = ["a","b","c"]
            
            Output: 
            "a"

        Note: All the strings in the input will only contain lower-case letters. The size of the dictionary won’t exceed 1,000. The length of all the strings in the input won’t exceed 1,000.

        Solution: - There are multple ways to resolve it - Brute Force - Scan the provided string and compare with each element of dict. - O(nxm) - n: string length; m: the sum of string length of all of dict strings. - Improve: Sort. the first hit is target - Hash Table - Scan the string once and make a table to record idx of each char. - Scan each string in dict and look for char idx shown in the string. - the hit critiria is each char’s idx should be greater than previous one. - Depends on list size stored in Hash - TC: it might vary from O(m) - O(nxm) - SC: O(n) - Two p - Use two pointer to scan the string and each string in dict - TC: O(n/2 * m/2)

            for(String dict : d) {
                left = 0;
                right = s.length() - 1;
                dictLeft = 0;
                dictRight = dict.length() - 1;
                int vLen = 0;
                while((left <= right) && (dictLeft <= dictRight)) {
                    if(dict.charAt(dictLeft) == s.charAt(left)) {
                        vLen ++;
                        dictLeft++;
                    }
                    left++;
            
                    if(dict.charAt(dictRight) == s.charAt(right)) {
                        vLen ++;
                        dictRight--;
                    }
                    right--;
                }
                //System.out.printf("dict:%s %d \n",dict,vLen);
                if(vLen >= dict.length() && dict.length() >= sb.length()) {
                    if((sb.length() != 0) && (dict.length() == sb.length()) && (dict.compareTo(sb.toString()) > 0)) {
                        continue;
                    }
                    sb = new StringBuffer(dict);
                }
            }

    - [Leetcode][16] three sum closet

        Given an array nums of n integers and an integer target, find three integers in nums such that the sum is closest to target. Return the sum of the three integers. You may assume that each input would have exactly one solution.

            Example:
            
            Given array nums = [-1, 2, 1, -4], and target = 1.
            
            The sum that is closest to the target is 2. (-1 + 2 + 1 = 2).

        Solution: O(n^2)

        - Sort
        - pick up an element from left to right
        - run a while loop to do 2 pointer search
            - if pin + a[left] + a[right] < target, do left++;
            - else do right–;

            public int threeSumClosest(int[] nums, int target) {
                int ret = 0, minDiff = Integer.MAX_VALUE;
                if(nums.length <= 0)
                    return 0;
                Arrays.sort(nums);
                for(int i = 0; i < nums.length; i++) {
                    int left = i + 1, right = nums.length - 1;
                    while(left < right) {
                        int sum = nums[i] + nums[left] + nums[right];
                        if(minDiff > Math.abs(target - sum)) {
                            ret = sum;
                            minDiff = Math.abs(target - sum);
                        }
                        if(sum < target) {
                            left++;
                        }
                        else {
                            right--;
                        }
                    }
                }
                return ret;
            }

    - [Leetcode][Binary Search][11] Container With Most Water

        Given n non-negative integers a1, a2, …, an , where each represents a point at coordinate (i, ai). n vertical lines are drawn such that the two endpoints of line i is at (i, ai) and (i, 0). Find two lines, which together with x-axis forms a container, such that the container contains the most water.

        **Note: You may not slant the container and n is at least 2.**

        ![https://i.imgur.com/TypettU.png](https://i.imgur.com/TypettU.png)

        The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.

            Example:
            
            Input: [1,8,6,2,5,4,8,3,7]
            Output: 49

        Soluion: - Use two pointer, from extreme left and extreme right - calcuate the container, and shift the smaller height

            public int maxArea(int[] height) {
                int ret = Integer.MIN_VALUE, l = 0, r = height.length - 1;
                if(height.length <= 1)
                    return ret;
                while(l < r) {
                    int val = Math.min(height[l], height[r]) * Math.abs(l - r);
                    ret = Math.max(ret, val);
                    if(height[l] < height[r]) {
                        l += 1;
                    }
                    else
                        r -=1;
                }
                return ret;
            }

    - [Leetcode][Hash/two pointer][15] 3Sum

        Given an array nums of n integers, are there elements a, b, c in nums such that a + b + c = 0? Find all unique triplets in the array which gives the sum of zero.

        Note:

        The solution set must not contain duplicate triplets.

            Example:
            
            Given array nums = [-1, 0, 1, 2, -1, -4],
            
            A solution set is:
            [
              [-1, 0, 1],
              [-1, -1, 2]
            ]

            Arrays.sort(nums);//Sort beforehand, it can avoid duplicated list
            for(int i = 0; i < nums.length; i++) {
                for(int j = i + 1; j < nums.length; j++) {
                    int thirdNum = -(nums[i] + nums[j]);
                    if(hm.get(thirdNum) != null) {
                        int v = hm.get(thirdNum);
                        List<Integer> l = new LinkedList<Integer>();
                        l.add(nums[i]);
                        l.add(nums[j]);
                        l.add(thirdNum);
                        hs.add(l);
                        hm.put(thirdNum,v);
                    }
                }
                int val = hm.getOrDefault(nums[i], 0);
                /*Build the hashmap while going through the list, it can avoid duplicated elements*/
                hm.put(nums[i], ++val);
            }
            retList = new LinkedList<List<Integer>>(hs); 
            return retList;

        - 2 pointer solution
            - Run a loop from 0 -> n-2
                - to avoid duplcated calculation, move idx until nums[i - 1] != nums[i]
                - use left = i+1 n right = len - 1 and run a loop with condition left < right
                - if 3 sum >0 then right - 1
                - else 3 sum < 0 then left + 1
                - else add list
                    - Note that do the same deduping thing like for loop. ```java= public List<List

                        > threeSum(int[] nums) { List<List> retList = new LinkedList<List>(); if(nums.length == 0) return retList;

            Arrays.sort(nums); for(int i = 0; i < nums.length - 2; i++){ int left = i + 1, right = nums.length - 1; if(i > 0 && nums[i - 1] == nums[i]) continue;

                while(left < right){
                      int sum = nums[i] + nums[left] + nums[right];
                      if(sum > 0){
                          right --;
                      }
                      else if(sum < 0){
                          left ++;
                      }
                      else{
                          List<Integer> l = new LinkedList<Integer>(Arrays.asList(nums[i],nums[left],nums[right]));
                          //System.out.printf("%d %d %d \n",l.get(0),l.get(1),l.get(2));
                          retList.add(l);
                          while(left < right && nums[left] == nums[left + 1]) left++;
                          while(left < right && nums[right] == nums[right - 1]) right--;
                          left++;
                          right--;
                      }
                  }

            } return retList; } ``` ## [Leetcode][String][146] LRU Cache Design and implement a data structure for Least Recently Used (LRU) cache. It should support the following operations: get and put.

        get(key) - Get the value (will always be positive) of the key if the key exists in the cache, otherwise return -1. put(key, value) - Set or insert the value if the key is not already present. When the cache reached its capacity, it should invalidate the least recently used item before inserting a new item.

        Follow up: Could you do both operations in O(1) time complexity?

            Example:
            
            LRUCache cache = new LRUCache( 2 /* capacity */ );
            
            cache.put(1, 1);
            cache.put(2, 2);
            cache.get(1);       // returns 1
            cache.put(3, 3);    // evicts key 2
            cache.get(2);       // returns -1 (not found)
            cache.put(4, 4);    // evicts key 1
            cache.get(1);       // returns -1 (not found)
            cache.get(3);       // returns 3
            cache.get(4);       // returns 4

        Solution: - Create a hashmap, to return value of key - Create a double linked list and initialize head and tail beforehand, which can avoid unnecceary null pointer judgement. It can remove and add in O(1) - Insert - Add node to right after head - Remove - Remove any node in the linklist - Get function - remove the node and insert it again if it existed in hashmap - Put function - if there is no key existed - Create a new node and insert it into queue - if it is over capacity after insertion, remove the node left before tail - else - update the value - remove the node and insert it again.

            //initialzation
            public LRUCache(int capacity) {
                this.hm = new HashMap<Integer,Node>();
                this.curSz = 0;
                this.sz = capacity;
                this.head = new Node();
                this.head.prev = null;
                this.tail = new Node();
                this.tail.next = null;
                head.next = tail;
                tail.prev = head;
            }
            //get
            public int get(int key) {
                int retVal = (-1);
                if(this.hm.containsKey(key)) {
                    Node n = this.hm.get(key);
                    remove(n);
                    insert(n);
                    retVal = this.hm.get(key).val;
                }
                return retVal;
            }
            //put
            public void put(int key, int value) {
                Node node = hm.get(key);
                if(node == null) {
                    node = new Node();
                    node.key = key;
                    node.val = value;
                    hm.put(key, node);
                    this.insert(node);
                    if(this.isQFull()) {
                        Node n = popTail();
                        hm.remove(n.key);
                    }
                }
                else {
                    node.val = value;
                    this.remove(node);
                    this.insert(node);
                }
            }
            /*Queue Operation*/
            public boolean isQFull() {
                return (this.curSz > this.sz);
            }
            public void insert(Node n) {//always insert after head
                n.prev = this.head;
                n.next = this.head.next;
                if(this.head.next != null) {
                    this.head.next.prev = n;
                }
                this.head.next = n;
                this.curSz++;
            }
            private Node popTail(){
                Node n = tail.prev;
                this.remove(n);
                return n;
            }
            public void remove(Node n) {
                if(n.prev != null)
                    n.prev.next = n.next;
                if(n.next != null)
                    n.next.prev = n.prev;
                this.curSz--;
            }

    - [Leetcode][209] Minimum Size Subarray Sum

        Given an array of n positive integers and a positive integer s, find the minimal length of a contiguous subarray of which the sum ≥ s. If there isn’t one, return 0 instead.

            Example: 
            
            Input: s = 7, nums = [2,3,1,2,4,3]
            Output: 2
            Explanation: the subarray [4,3] has the minimal length under the problem constraint.

        Follow up: If you have figured out the O(n) solution, try coding another solution of which the time complexity is O(n log n).

            //Two pointer Solution O(n)
            public int minSubArrayLen(int s, int[] nums) {
                int minLen = Integer.MAX_VALUE;
                int sum = 0;
                int left = 0, right = 0;
                if(nums.length == 0 || s <= 0)
                return 0;
                while(right < nums.length) {
                sum += nums[right];
                while(sum >= s && left < right) {
                    minLen = Math.min(minLen, right - left + 1);
                    sum -= nums[left++];
                }
                right++;
                }
                if(minLen == Integer.MAX_VALUE)
                return 0;
            
                return minLen;
            }

- Prefix
    - [Leetcode][845] Longest Mountain in Array

            Let’s call any (contiguous) subarray B (of A) a mountain if the following properties hold:
            
            B.length >= 3 There exists some 0 < i < B.length - 1 such that B[0] < B[1] < … B[i-1] < B[i] > B[i+1] > … > B[B.length - 1] (Note that B could be any subarray of A, including the entire array A.)
            
            Given an array A of integers, return the length of the longest mountain.
            
            Return 0 if there is no mountain.
            
            Example 1:
            
            Input: [2,1,4,7,3,2,5]
            Output: 5
            Explanation: The largest mountain is [1,4,7,3,2] which has length 5.
            Example 2:
            
            Input: [2,2,2]
            Output: 0
            Explanation: There is no mountain.
            
            Note:
            
            0 <= A.length <= 10000
            0 <= A[i] <= 10000
            Follow up:
            
            Can you solve it using only one pass?
            Can you solve it in O(1) space?

        Solution:

            def longestMountain(self, A):
                """
                :type A: List[int]
                :rtype: int
                """
                n = len(A)
                prefix = [0] * n
                suffix = [0] * n
                for i in range(1, n):
                    if A[i] > A[i-1]:
                        prefix[i] = prefix[i-1] + 1
                    else:
                        prefix[i] = 0
                for i in range(n-2, -1, -1):
                    if A[i] > A[i+1]:
                        suffix[i] = suffix[i+1] + 1
                    else:
                        suffix[i] = 0
                ans = 0
                for i in range(n):
                    if prefix[i] == 0 or suffix[i] == 0:
                        continue
                    ans = max(ans, prefix[i] + suffix[i] + 1)
                return ans if ans >= 3 else 0

    - [Lintcode][1399]Take Coins

            Description There aren coins in a row, each time you want to take a coin from the left or the right side. Take a total of k times to write an algorithm to maximize the value of coins.
            
            1 <= k <= n <= 100000。 The value of the coin is not greater than 10000。
            
            Example
            Given list = [5,4,3,2,1], k = 2, return 9.
            
            Explanation:
            Take two coins from the left.
            Given list = [5,4,3,2,1,6], k = 3, return 15.
            
            Explanation:
            Take two coins from the left and one from the right. 

        Solution

            def takeCoins(self, list, k):
                # Write your code here
                n = len(list)
                dp = [0]
                for i in range(n):
                    dp.append(dp[-1] + list[i])
                    print(dp)
                ans = 0
                for i in range(k+1):
                    left = dp[i]
                    right = dp[n] - dp[n-(k-i)]
                    ans = max(ans, left + right)
                return ans

- DP
    - [Leetcode][91] Decode Ways

            A message containing letters from A-Z is being encoded to numbers using the following mapping:
            
            ‘A’ -> 1 ‘B’ -> 2 … ‘Z’ -> 26 Given a non-empty string containing only digits, determine the total number of ways to decode it.
            
            Example 1:
            
            Input: "12"
            Output: 2
            Explanation: It could be decoded as "AB" (1 2) or "L" (12).
            Example 2:
            
            Input: "226"
            Output: 3
            Explanation: It could be decoded as "BZ" (2 26), "VF" (22 6), or "BBF" (2 2 6).

        Solution

            dp = [0] * (len(s) + 1)
            dp[0] = 1 # record the next one
            for i in range(1,len(s)):
                #print i, dp[i], dp[i - 1], dp[i - 2]
                if s[i] != '0' and int(s[i : i + 1]) > 0 and int(s[i: i + 1]) < 27:
                    dp[i] += dp[i - 1]
                if s[i - 1] != '0' and int(s[i - 1: i + 1]) > 0 and int(s[i - 1: i + 1]) < 27:
                    dp[i] += dp[i - 2] if i > 1 else dp[i - 1]
            # 2,2,6 ; 2,26 ; 22, 6

    - [Leetcode][902]Numbers At Most N Given Digit Set
    - [Leetcode][898] Bitwise ORs of Subarrays

            We have an array A of non-negative integers.
            
            For every (contiguous) subarray B = [A[i], A[i+1], …, A[j]] (with i <= j), we take the bitwise OR of all the elements in B, obtaining a result A[i] | A[i+1] | … | A[j].
            
            Return the number of possible results. (Results that occur more than once are only counted once in the final answer.)
            
            Example 1:
            
            Input: [0]
            Output: 1
            Explanation: 
            There is only one possible result: 0.
            Example 2:
            
            Input: [1,1,2]
            Output: 3
            Explanation: 
            The possible subarrays are [1], [1], [2], [1, 1], [1, 2], [1, 1, 2].
            These yield the results 1, 1, 2, 1, 3, 3.
            There are 3 unique values, so the answer is 3.
            Example 3:
            
            Input: [1,2,4]
            Output: 6
            Explanation: 
            The possible results are 1, 2, 3, 4, 6, and 7.
             
            
            Note:
            
            1 <= A.length <= 50000
            0 <= A[i] <= 10^9

        Solution

            For example, an array is [001, 011, 100, 110, 101] (in binary).
            
            All the subarrays are:
            
            [001]
            [001 011] [011]
            [001 011 100] [011 100] [100]
            [001 011 100 110] [011 100 110] [100 110] [110]
            [001 011 100 110 101] [011 100 110 101] [100 110 101] [110 101] [101]
            In each line, we add a new number to each array of the previous line.
            
            Calculate the OR operations for each subarray:
            
            001
            011 011
            111 111 100
            111 111 110 110
            111 111 111 111 101
            There are O(N^2) numbers in total, which is not acceptable.
            
            After removing duplicate numbers in each line, it becomes:
            
            001
            011
            111 100
            111 110
            111 101
            In each line t, for any two numbers t[i] and t[j] (i < j), t[i] must have more 1s than t[j]. So the length of each line will not exceed 32. So if we remove duplicate numbers, the complexity would not be very large.
            
            The complexity is O(kN), where k is a constant depends on the bitwise length of input numbers. (32 in this problem)

            public int subarrayBitwiseORs(int[] A) {
                Set<Integer> s = new HashSet<Integer>();
                Set<Integer> t = new HashSet<Integer>();
            
                for(int i : A) {
                    Set<Integer> s1 = new HashSet<Integer>();
                    s1.add(i);
                    for(int j : t) {//only set generated last time
                        //System.out.printf("%d %d %d \n",i,j,i|j);
                        s1.add(i|j);
                    }
                    t = s1;
                    for(int j : t)s.add(j);
                }
                //System.out.printf("==%d \n",s.size());
                return s.size();
            }

    - [Lintcode][DP][1586] Minimum Number Of Keystrokes

            Description Given an English word that contains only uppercase and lowercase letters, ask at least a few keystrokes to enter the word (you can press caps lock and shift, and initially enter lowercase letters by default). The length of the word does not exceed 200000200000
            
            Example
            Give s="Hadoop", return 7
            
            Explanation:
            Hold down the Shift key and then h to enter H, then press adoop in turn to enter.
            Give s="HADOOp",return 8
            
            Explanation:
            First press caps lock, press hadoo, then caps lock, and finally press p.

        Solution: - Maintain 2 1-dimension arrays, one is for keep lowerbound all the time; Another is for keep upperbound all the time. Use these two to find out all of possibilities. - The fomula is: - dpL = Math.min(dp[i - 1] + (isLower?1:2), dp1[i - 1] + (isLower?2:2)); - dpU = Math.min(dp[i - 1] + (isLower?2:2), dp1[i - 1] + (isLower?2:1));

            - For example:
            -     0   U  U  U  U  O  L
            - dpL 0->2,2
            - dpU 1/

        In terms of this case, the 1th element is Upperbound letter. For dpL->dpL, it has to shift to upper then to lower. The ans is 2; For dpU->dpL, it has to shift to lower/ The ans is 2. get the min of two.

            public int getAns(String s) {
                int[] dp = new int[s.length() + 1], dp1 = new int[s.length() + 1];
                dp[0] = 0;// Keep lowerbound
                dp1[0] = 1;//Keep upperbound
                for(int i = 1; i <= s.length(); i++) {
                    boolean isLower = ((s.charAt(i-1) - 'a') >= 0);
                    dp[i] = Math.min(dp[i - 1] + (isLower?1:2), dp1[i - 1] + (isLower?2:2));
                    dp1[i] = Math.min(dp[i - 1] + (isLower?2:2), dp1[i - 1] + (isLower?2:1));
                }       
                return Math.min(dp[s.length()], dp[s.length()]);
            }

    - [Leetcode][DP][894] All Possible Full Binary Trees

        A full binary tree is a binary tree where each node has exactly 0 or 2 children.

        Return a list of all possible full binary trees with N nodes. Each element of the answer is the root node of one possible tree.

        Each node of each tree in the answer must have node.val = 0.

        You may return the final list of trees in any order. :::danger Recap ::: Example:

        ![https://i.imgur.com/JTe6797.png](https://i.imgur.com/JTe6797.png)

            List<TreeNode> build(int n) {
                List<TreeNode> ret = new ArrayList<TreeNode>();
                if(n == 0)
                    return null;
                if(n == 1) {
                    ret.add(new TreeNode(0));
                    return ret;
                }
                for(int i = 1; i <= n - 2; i += 2) {
                    List<TreeNode> lList = build(i);
                    List<TreeNode> rList = build(n - 1 - i);
                    for(TreeNode left : lList) {
                        for(TreeNode right : rList) {
                            TreeNode root = new TreeNode(0);
                            root.left = left;
                            root.right = right;
                            ret.add(root);
                        }
                    }
                }
                return ret;
            }

    - [Leetcode][139][DP] Word Break

        Given a non-empty string s and a dictionary wordDict containing a list of non-empty words, determine if s can be segmented into a space-separated sequence of one or more dictionary words. :::info The same word in the dictionary may be reused multiple times in the segmentation. You may assume the dictionary does not contain duplicate words. :::

        Example 1:

        Input: s = “leetcode”, wordDict = [“leet”, “code”] Output: true Explanation: Return true because “leetcode” can be segmented as “leet code”. Example 2:

        Input: s = “applepenapple”, wordDict = [“apple”, “pen”] Output: true Explanation: Return true because “applepenapple” can be segmented as “apple pen apple”. Note that you are allowed to reuse a dictionary word. Example 3:

        Input: s = “catsandog”, wordDict = [“cats”, “dog”, “sand”, “and”, “cat”] Output: false

            public boolean wordBreakDFS(String s, HashMap<String,Integer> hm, int curIdx, boolean[] dp) {
                boolean ret = false;
                if(curIdx == s.length()) {
                    return true;
                }
            
                for(int i = 1; curIdx + i <= s.length(); i++) {
                    String tmpS = s.substring(curIdx, curIdx + i);
                    if(hm.get(tmpS) != null && !dp[curIdx]) {
                    /*Only if start from this step can reach the end, it return. Otherwise, it will return false and not neccessary to run again*/
                        if(wordBreakDFS(s,hm,curIdx+i,dp))
                            return true;
                    }
                dp[curIdx] = true;
                return false;
            }

    - [Leetcode][96][DP] Unique Binary Search Trees

        Given n, how many structurally unique BST’s (binary search trees) that store values 1 … n?

            Example:
            
            Input: 3
            Output: 5
            Explanation:
            Given n = 3, there are a total of 5 unique BST's:
            
               1         3     3      2      1
                \       /     /      / \      \
                 3     2     1      1   3      2
                /     /       \                 \
               2     1         2                 3

        Solution 1. Top-Down DP possible combinations = all of left comb * all right comb

            public int numTreesDP(int[][] dp, int left,int right) {
                int ret = 0;
                if(left >= right)
                    return 1;
                if(dp[left][right] != -1)
                    return dp[left][right];
                for(int i = left; i <= right; i++) {
                    ret += numTreesDP(dp,left,i - 1) * numTreesDP(dp,i + 1,right);
                }
                dp[left][right] = ret;
                return ret;
            }

        1. Bottom-Up DP

            public int numTrees(int n) {
                int[] count=new int[n+1];
                count[0]=1;
                for(int i=1;i<=n;i++){
                    for(int j=1;j<=i;j++){
                        count[i]+=count[j-1]*count[i-j];
                    }
                }
                return count[n];
            }

    - [LintCode][1543][Recurive,DP,Bottom up]Unique Path IV
        - Give two integers to represent the height and width of the grid. The starting point is in the upper left corner and the ending point is in the upper right corner. You can go to the top right, right or bottom right. Find out the number of paths you can reach the end. And the result needs to mod 1000000007.
        - Ex

            input:
            height = 3
            width = 3
            output:
            2

        Follow-up: Bottom up,Memory reducement

            # Top Down
            public long uniquePathDFS(int height, int width, int curH, int curW, long[][] map, ArrayList<MyPair<Integer,Integer>> l) {
                long ret = 0;
                if(curW > width || curH > height || curW < 0 || curH < 0 )
                    return 0;
                if(curW == width && curH != 0) {
                    return 0;
                }
                if(curW == width) {
                    //System.out.printf("ret:%d (%d,%d)\n",ret,curH,curW);
                    return 1;
                }
                if(map[curH][curW] != -1) {
                    //System.out.printf("(%d,%d) \n",curH,curW);
                    return map[curH][curW];
                }
            
                for(MyPair<Integer,Integer> p : l) {
                    ret = (ret + uniquePathDFS(height,width,curH + p.key, curW + p.value, map, l)) %1000000007;
                }
                //System.out.printf("(%d,%d) map:%d \n",curH,curW,ret);
                map[curH][curW] = ret;
                return ret;
            }

    - [LintCode][1458][DP Prefix & Kadene] Minimum Submatrix

        Given a matrix arr of size n*m, each position of the matrix has a positive or negative integer, requiring a non-empty submatrix to be taken from the matrix to minimize the sum of it,output the sum of the minimum submatrix. :::info Submatrix is not empty 1≤n,m≤2∗10 −1∗10≤arr[i][j]≤1∗10 ::: EX

            1. Given a = [[-3,-2,-1],[-2,3,-2],[-1,3,-1]]，return -7.
            
             Explanation:
            The upper-left corner of the submatrix is (0,0), and the lowerright corner is (1,2).
            
            2. Given a = [[1,1,1],[1,1,1],[1,1,1]], return 1
            
            Explanation:
            All numbers are positive, but the submatrix cannot be empty, so we take the smallest one.
            DifficultyMedium
            Total Accepted156
            Total Submitted529
            Accepted Rate29%

        - Use Prefix to calcute min Submatrix

            public long dpCal(long[] sum) {
                long ret = Integer.MAX_VALUE;
                long maxVal = 0;
                long[] prefixSum = new long[sum.length];
                prefixSum[0] = sum[0];
                for(int i = 1; i < sum.length; i++) {
                    prefixSum[i] = prefixSum[i-1] + sum[i]; 
                }
                for(int i = 0; i < sum.length; i++) {
                    ret = Math.min(ret, prefixSum[i] - maxVal);
                    maxVal = Math.max(maxVal, prefixSum[i]);
                }
                return ret;
            }

        - Use Kadene to calculate min submatrix

            public long dpKadeneCal(long[] sum) {
                    long dpSum = 0;
                    long min = Integer.MAX_VALUE;
                    for(int i = 0; i < sum.length; i++) {
                        dpSum = Math.min(dpSum + sum[i], sum[i]);
                        min = Math.min(dpSum, min);
                    }
                    return dpSum;
                }

            for(int r1 = 0 ; r1 < m; r1++) {
                long[] sum = new long[n];
                for(int r2 = r1; r2 < m; r2++) {
                    for(int h = 0; h < n; h++) {
                        sum[h] += arr[r2][h];
                        /*
                         * Accumulated Column.
                         * For exampl,e sum[h] = arr[r2] + arr[r2 -1] + ...
                         * */
                    }
                    min = Math.min(dpCal(sum), min);
                }
            }

- Parentheses
    - [Leetcode][606] Construct String from Binary Tree

            You need to construct a string consists of parenthesis and integers from a binary tree with the preorder traversing way.
            
            The null node needs to be represented by empty parenthesis pair “()”. And you need to omit all the empty parenthesis pairs that don’t affect the one-to-one mapping relationship between the string and the original binary tree.
            
            Example 1:
            Input: Binary tree: [1,2,3,4]
                   1
                 /   \
                2     3
               /    
              4     
            
            Output: "1(2(4))(3)"
            
            Explanation: Originallay it needs to be "1(2(4)())(3()())", 
            but you need to omit all the unnecessary empty parenthesis pairs. 
            And it will be "1(2(4))(3)".
            Example 2:
            Input: Binary tree: [1,2,3,null,4]
                   1
                 /   \
                2     3
                 \  
                  4 
            
            Output: "1(2()(4))(3)"
            
            Explanation: Almost the same as the first example, 
            except we can't omit the first parenthesis pair to break the one-to-one mapping relationship between the input and the output

        Solution:

            def tree2str(self, t):
                """
                :type t: TreeNode
                :rtype: str
                """
                if not t:
                    return ""
                ans = str(t.val)
                left = self.tree2str(t.left)    
                right = self.tree2str(t.right)
                if right:
                    ans += "(" + left + ")" + "(" + right + ")"
                elif left:
                    ans += "(" + left + ")"
                return ans

    - [Lintcode][1289] Number of Atoms

            Description Given a chemical formula (given as a string), return the count of each atom.
            
            An atomic element always starts with an uppercase character, then zero or more lowercase letters, representing the name.
            
            1 or more digits representing the count of that element may follow if the count is greater than 1. If the count is 1, no digits will follow. For example, H2O and H2O2 are possible, but H1O2 is impossible.
            
            Two formulas concatenated together produce another formula. For example, H2O2He3Mg4 is also a formula.
            
            A formula placed in parentheses, and a count (optionally added) is also a formula. For example, (H2O2) and (H2O2)3 are formulas.
            
            Given a formula, output the count of all elements as a string in the following form: the first name (in sorted order), followed by its count (if that count is more than 1), followed by the second name (in sorted order), followed by its count (if that count is more than 1), and so on.
            
            Example 1:
            
            Input: 
            formula = "H2O"
            Output: "H2O"
            Explanation: 
            The count of elements are {'H': 2, 'O': 1}.
            Example 2:
            
            Input: 
            formula = "Mg(OH)2"
            Output: "H2MgO2"
            Explanation: 
            The count of elements are {'H': 2, 'Mg': 1, 'O': 2}.
            Example 3:
            
            Input: 
            formula = "K4(ON(SO3)2)2"
            Output: "K4N2O14S4"
            Explanation: 
            The count of elements are {'K': 4, 'N': 2, 'O': 14, 'S': 4}.
            
            Example
            All atom names consist of lowercase letters, except for the first character which is uppercase.
            The length of formula will be in the range [1, 1000].
            formula will only consist of letters, digits, and round parentheses, and is a valid formula as defined in the problem.

        Solution

            def countOfAtoms(self, formula):
                def dfs(s):
                    dp = collections.defaultdict(int)
                    i = 0
                    n = len(s)
                    while i < n:
                        if s[i].isalpha():
                            tag = s[i]
                            i += 1
                            while i < n and s[i].isalpha() and s[i].islower():
                                tag += s[i]
                                i += 1
                            num = 1
                            if i < n and s[i].isdigit():
                                num = 0
                                while i < n and s[i].isdigit():
                                    num = num * 10 + int(s[i])
                                    i += 1
                            dp[tag] += num
                        elif s[i] == '(':
                            depth = 0
                            j = i
                            while j < n:
                                depth += {'(': 1, ')': -1}.get(s[j], 0)
                                j += 1
                                if depth == 0:
                                    break
                            dp2 = dfs(s[i+1:j-1])
                            num = 1
                            if j < n and s[j].isdigit():
                                num = 0
                                while j < n and s[j].isdigit():
                                    num = num * 10 + int(s[j])
                                    j += 1
                            for x in dp2:
                                dp[x] += dp2[x] * num
                            i = j
                    return dp
                results = dfs(formula)
                ans = ''
                for x in sorted(results.keys()):
                    ans += x if results[x] == 1 else (x + str(results[x]))
                return ans

    - [Leetcode][902]Numbers At Most N Given Digit Set

            We have a sorted set of digits D, a non-empty subset of {‘1’,‘2’,‘3’,‘4’,‘5’,‘6’,‘7’,‘8’,‘9’}. (Note that ‘0’ is not included.)
            
            Now, we write numbers using these digits, using each digit as many times as we want. For example, if D = {‘1’,‘3’,‘5’}, we may write numbers such as ‘13’, ‘551’, ‘1351315’.
            
            Return the number of positive integers that can be written (using the digits of D) that are less than or equal to N.
            
            Example 1:
            
            Input: D = ["1","3","5","7"], N = 100
            Output: 20
            Explanation: 
            The 20 numbers that can be written are:
            1, 3, 5, 7, 11, 13, 15, 17, 31, 33, 35, 37, 51, 53, 55, 57, 71, 73, 75, 77.
            Example 2:
            
            Input: D = ["1","4","9"], N = 1000000000
            Output: 29523
            Explanation: 
            We can write 3 one digit numbers, 9 two digit numbers, 27 three digit numbers,
            81 four digit numbers, 243 five digit numbers, 729 six digit numbers,
            2187 seven digit numbers, 6561 eight digit numbers, and 19683 nine digit numbers.
            In total, this is 29523 integers that can be written using the digits of D.

        Solution: - The idea is based on if the len of N is len, all of permutation which length is less than len-1 are acceptable. - It is the pow of numbers; - Even for accumulated string with the same length, if the first of digit is less than the one of target, it can still directly calculate its possiblities. - The only thing we have to consider is that when the first digit of target is the same as the dedicated digit, it should look up the next digit, then recursive.

            public int helper(String[] D, int K, String smax){
                if (smax.equals("0")) {
                    return 0;
                }
                // String smax = Integer.toString(max);
                if(smax.length()>K){
                    return (int)Math.pow(D.length,K);
                }
                int count=0;
                for(int i=0;i<D.length;i++){
                    int char0 = Integer.parseInt(smax.charAt(0));
                    if(Integer.parseInt(D[i])<char0){
                        count += helper(D,K-1,smax);
                    }
                    if(Integer.parseInt(D[i])==char0){
                        if (smax.length() > 1) {
                            int charRem = Integer.parseInt(smax.substring(1, 2)) == 0 ? 0 : Integer.parseInt(smax.substring(1));
                            count += helper(D, K - 1, Integer.toString(charRem));
                        } else {
                            count++;
                        }
            
                    }
                }
                return count;
            }

- Binary Tree
    - [Leetcode][BST][50] Pow(x, n)

            Implement pow(x, n), which calculates x raised to the power n (x^n).
            
            Example 1:
            
            Input: 2.00000, 10
            Output: 1024.00000
            Example 2:
            
            Input: 2.10000, 3
            Output: 9.26100
            Example 3:
            
            Input: 2.00000, -2
            Output: 0.25000
            Explanation: 2-2 = 1/22 = 1/4 = 0.25
            
            Note:
            
            -100.0 < x < 100.0 n is a 32-bit signed integer, within the range [−2^31, 2^31 − 1]

        Solution: - Use 2’ representation to divide N - if n = 9(b1001) -> 2^3 + 2^1

            public double myPow(double x, int n) {
                double ret = 1;
                if(n == 0)
                    return 1;
                long absN = Math.abs((long)n);
            
                while(absN > 0) {
                    //System.out.printf("%d %f \n",n,x);
                    if((absN & 1)== 1)
                        ret *= x;
                    absN = absN >> 1;
                    x *=x;
                }
                return (n < 0)? 1/ret : ret;
            }

    - [Leetcode][BST][98] Validate Binary Search Tree

            Given a binary tree, determine if it is a valid binary search tree (BST).
            
            Assume a BST is defined as follows:
            
            The left subtree of a node contains only nodes with keys less than the node’s key. The right subtree of a node contains only nodes with keys greater than the node’s key. Both the left and right subtrees must also be binary search trees.
            
            Example 1:
            
            Input:
                2
               / \
              1   3
            Output: true
            Example 2:
            
                5
               / \
              1   4
                 / \
                3   6
            Output: false
            Explanation: The input is: [5,1,4,null,null,3,6]. The root node's value
                         is 5 but its right child's value is 4.

        Solution: - Apart from traverse each node, and compare left and right, you still have to record max node from left path and min node from right path, which can be used to compare the child node.

            bool isValidTraverse(struct TreeNode* root,struct TreeNode* minNode,struct TreeNode* maxNode) {
                bool ret = true;
                if(root == NULL)
                    return true;
            
                if(root->left != NULL){
                    struct TreeNode *node = maxNode;
                    if(maxNode == NULL) 
                        node = root;
                    else
                        node = (root->val > maxNode->val)? root : maxNode;
                    
                    if(root->val > root->left->val){
                        if(minNode != NULL && minNode->val >= root->left->val)
                            return false;
                        
                        ret &= isValidTraverse(root->left,minNode, node);    
                    }
                    else
                        return false;
                }
                if(root->right != NULL){
                    struct TreeNode *node = minNode;
                    if(minNode == NULL) 
                        node = root;
                    else
                        node = (root->val < minNode->val)? root : minNode;
                    
                    if(root->val < root->right->val){
                        if(maxNode != NULL && maxNode->val <= root->right->val)
                            return false;
                        ret &= isValidTraverse(root->right,node, maxNode);
                    }
                    else
                        return false;
                }
                return ret;
            }

    - [Leetcode][297]Serialize and Deserialize Binary Tree

            Serialization is the process of converting a data structure or object into a sequence of bits so that it can be stored in a file or memory buffer, or transmitted across a network connection link to be reconstructed later in the same or another computer environment.
            
            Design an algorithm to serialize and deserialize a binary tree. There is no restriction on how your serialization/deserialization algorithm should work. You just need to ensure that a binary tree can be serialized to a string and this string can be deserialized to the original tree structure.
            
            Example: 
            
            You may serialize the following tree:
            
                1
               / \
              2   3
                 / \
                4   5
            
            as "[1,2,3,null,null,4,5]"
            
            Clarification: The above format is the same as how LeetCode serializes a binary tree. You do not necessarily need to follow this format, so please be creative and come up with different approaches yourself.
            
            Note: Do not use class member/global/static variables to store states. Your serialize and deserialize algorithms should be stateless.

        Solution

            char* my_itoa(int a){
              int length = snprintf( NULL, 0, "%d", a );
              char* str = malloc( length + 1 );
              snprintf( str, length + 1, "%d", a );
              return str;
            }
            void sHelper(struct TreeNode* node, char* retString){
              if(node == NULL){
                  strcat(retString,"null,");
                  return;
              }
              char *str = my_itoa(node->val);
              //printf("%s \n",str);
              retString = strcat(retString,str);
              retString = strcat(retString,",");
              //printf("%s \n",retString);
              sHelper(node->left,retString);    
              sHelper(node->right,retString);
              free(str);
            }
            /** Encodes a tree to a single string. */
            char* serialize(struct TreeNode* root) {
              char* retStr = malloc(256);
              memset(retStr,'\0',256);
              sHelper(root,retStr);
              return retStr;
            }
            
            struct TreeNode* dsHelper(char* data, int *idx){
              char str[128];
              int str_idx = 0;
              struct TreeNode *root;
              if(*idx >= strlen(data)){
                    return NULL;
              }
              memset(str,sizeof(str),'\0');
              while(data[*idx] != ','){
                    str[str_idx++] = data[(*idx)++];
                    if((*idx) >= strlen(data))
                          break;
              }
              (*idx)++;
              if(strcmp(str,"null") == 0)
                    return NULL;
              root = malloc(sizeof(struct TreeNode));
              root->val = atoi(str);
              root->left = dsHelper(data, idx);
              root->right = dsHelper(data, idx);
              return root;
            }

    - [Leetcode][307]Range Sum Query - Mutable

        Given an integer array nums, find the sum of the elements between indices i and j (i ≤ j), inclusive.

        The update(i, val) function modifies nums by updating the element at index i to val.

            Example:
            
            Given nums = [1, 3, 5]
            
            sumRange(0, 2) -> 9
            update(1, 2)
            sumRange(0, 2) -> 8

        Note:

        The array is only modifiable by the update function. You may assume the number of calls to update and sumRange function is distributed evenly.

        Solution: This is a typical BIT(Binary Indexed Tree) - Utilize binary representation to seperate subseq - For example: 7 = 2^2 + 2^1 + 2^0, –>sum[1:4] + [5:6] + [7]. Therefore, we only have to build up an array which filled in the segement sum.

        ![https://i.imgur.com/F38f2Pb.png](https://i.imgur.com/F38f2Pb.png)

        - How to

            prefixSum(13) = prefixSum(0b00001101)
            = BIT[13] + BIT[12] + BIT[8]
            = BIT[0b00001101] + BIT[0b00001100] + BIT[0b00001000]
            
            This process can be implemented by
            x = 13 = 0b00001101
            -x = -13 = 0b11110011
            x & (-x) = 0b00000001
            x - (x & (-x)) = 0b00001100

        Initialization

            public BinaryIndexedTree(int[] list) {
                // O(n) initialization
                this.bitArr = new int[list.length + 1];
                for (int i = 0; i < list.length; i++) {
                    this.bitArr[i + 1] = list[i];
                }
            
                for (int i = 1; i < this.bitArr.length; i++) {
                    int j = i + (i & -i);
                    if (j < this.bitArr.length) {
                        this.bitArr[j] += this.bitArr[i];
                    }
                }
            }

        Update

            /**
             * Add `delta` to elements in `idx` of original array
             * @param idx index of the element in original array that is going to be updated
             * @param delta number that will be added to the original element.
             */
            public void update(int idx, int delta) {
                idx += 1;
                while (idx < this.bitArr.length) {
                    this.bitArr[idx] += delta;
                    idx = idx + (idx & -idx);
                }
            }

        Prefix Sum & Range Sum

            /**
             * Get the sum of elements in the original array up to index `idx`
             * @param idx index of the last element that should be summed. 
             * @return sum of elements from index 0 to `idx`.
             */
            public int prefixSum(int idx) {
                idx += 1;
                int result = 0;
                while (idx > 0) {
                    result += this.bitArr[idx];
                    idx = idx - (idx & -idx);
                }
            
                return result;
            }
            
            /**
             * Get the range sum of elements from original array from index `from_idx` to `to_idx`
             * @param from_idx start index of element in original array
             * @param to_idx end index of element in original array
             * @return range sum of elements from index `from_idx` to `to_idx`
             */
            public int rangeSum(int from_idx, int to_idx) {
                return prefixSum(to_idx) - prefixSum(from_idx - 1);
            }

        The Tree will be like this:

        ![https://i.imgur.com/Lx4huIM.png](https://i.imgur.com/Lx4huIM.png)

    - [Leetcode][LCA][235] Lowest Common Ancestor of a Binary Search Tree Given a binary search tree (BST), find the lowest common ancestor (LCA) of two given nodes in the BST.

        According to the definition of LCA on Wikipedia: “The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself).”

        Given binary search tree: root = [6,2,8,0,4,7,9,null,null,3,5]

            _______6______
                   /              \
                ___2__          ___8__
               /      \        /      \
               0      _4       7       9
                     /  \
                     3   5
            Example 1:
            
            Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
            Output: 6
            Explanation: The LCA of nodes 2 and 8 is 6.
            Example 2:
            
            Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4
            Output: 2
            Explanation: The LCA of nodes 2 and 4 is 2, since a node can be a descendant of itself 
                         according to the LCA definition.

        Note:

        All of the nodes’ values will be unique. p and q are different and both values will exist in the BST.

            public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
                if(root.val > p.val && root.val > q.val){
                    return lowestCommonAncestor(root.left, p, q);
                }else if(root.val < p.val && root.val < q.val){
                    return lowestCommonAncestor(root.right, p, q);
                }else{
                    return root;
                }
            }

    - [Leetcode][Heap][662] Maximum Width of Binary Tree

        Given a binary tree, write a function to get the maximum width of the given tree. The width of a tree is the maximum width among all levels. The binary tree has the same structure as a full binary tree, but some nodes are null.

        The width of one level is defined as the length between the end-nodes (the leftmost and right most non-null nodes in the level, where the null nodes between the end-nodes are also counted into the length calculation.

            Example 1:
            Input: 
            
                       1
                     /   \
                    3     2
                   / \     \  
                  5   3     9 
            
            Output: 4
            Explanation: The maximum width existing in the third level with the length 4 (5,3,null,9).
            Example 2:
            Input: 
            
                      1
                     /  
                    3    
                   / \       
                  5   3     
            
            Output: 2
            Explanation: The maximum width existing in the third level with the length 2 (5,3).
            Example 3:
            Input: 
            
                      1
                     / \
                    3   2 
                   /        
                  5      
            
            Output: 2
            Explanation: The maximum width existing in the second level with the length 2 (3,2).
            Example 4:
            Input: 
            
                      1
                     / \
                    3   2
                   /     \  
                  5       9 
                 /         \
                6           7
            Output: 8
            Explanation:The maximum width existing in the fourth level with the length 8 (6,null,null,null,null,null,null,7).

        Note: Answer will in the range of 32-bit signed integer.

        Recap

            public void widthOfBinaryTreeDFS(TreeNode node, int depth,int cnt, HashMap<Integer,ArrayList<Integer>> hm) {
                if(node == null) {
                    return;
                }
                ArrayList<Integer> l = hm.getOrDefault(depth + 1, new ArrayList<Integer>());
                if(node.left != null) {
                    l.add(cnt * 2);
                    hm.put(depth + 1, l);
                    widthOfBinaryTreeDFS(node.left,depth + 1 , cnt * 2,hm);
                }
                if(node.right != null) {
                    l.add(cnt * 2 + 1);
                    hm.put(depth + 1, l);
                    widthOfBinaryTreeDFS(node.right,depth + 1, cnt * 2 + 1,hm);
                }
            }
            public int widthOfBinaryTree(TreeNode root) {
                int ret = 0, sum = 0;;
                ArrayList<Integer> dList = new ArrayList<Integer>();
                HashMap<Integer,ArrayList<Integer>> hm = new HashMap<Integer, ArrayList<Integer>>();
                if(root == null)
                    return 0;
                if(root.left == null && root.right == null)
                    return 1;
                dList.add(1);
                widthOfBinaryTreeDFS(root,0,1,hm);
                hm.entrySet()
                .stream()
                .sorted(Map.Entry.comparingByKey(Comparator.reverseOrder()))
                .forEachOrdered(x -> hm.put(x.getKey(), x.getValue()));
            
                for(Map.Entry<Integer,ArrayList<Integer>> entry : hm.entrySet()) {
                    int depth = entry.getKey();
                    ArrayList<Integer> l = entry.getValue();
                    if(l.size() >= 1) {
                        //System.out.printf("D:%d ret:%s \n",depth,l.toString());
                        ret = Math.max(ret,l.get(l.size() - 1) - l.get(0) + 1);
                    }
                }
                return ret;
            }

    - [Leetcode][889] Construct Binary Tree from Preorder and Postorder Traversal

        Return any binary tree that matches the given preorder and postorder traversals.

        Values in the traversals pre and post are distinct positive integers.

            Example 1:
            
            Input: pre = [1,2,4,5,3,6,7], post = [4,5,2,6,7,3,1]
            Output: [1,2,3,4,5,6,7]

        Note:

        1 <= pre.length == post.length <= 30 pre[] and post[] are both permutations of 1, 2, …, pre.length. It is guaranteed an answer exists. If there exists multiple answers, you can return any of them.

            public TreeNode prePostOrder(int[] pre, int[] post,
                    int preLeft, int preRight, int postLeft, int postRight) {
                TreeNode ret = null;
                if(preLeft > preRight || postLeft > postRight){
                    return null;
                }
                ret = new TreeNode(pre[preLeft++]);
                if(preLeft > preRight)
                    return ret;
                int postMid = -1;
            
                for(int i = postLeft; i <= postRight; i++) {
                    if(post[i] == pre[preLeft]) {
                        postMid = i;
                        break;
                    }
                }
                if(postMid == -1)
                    return ret;
                int sz = postMid - postLeft;
                //System.out.printf("pre left:< %d > \n",pre[preLeft]);
                //for(int i = preLeft; i <= preLeft + sz; i++)
                //    System.out.printf("left: %d \n",pre[i]);
                //for(int i = preLeft + sz + 1; i <= preRight; i++)
                //    System.out.printf("right: %d \n",pre[i]);
                ret.left = prePostOrder(pre,post,preLeft, preLeft + sz, postLeft,postMid);
                ret.right = prePostOrder(pre,post,preLeft + sz + 1, preRight,  postMid + 1,postRight);
                return ret;
                }

            public TreeNode preInOrder(int[] preorder,int preLeft,int preRight,int[] inorder,int left, int right){
                if (preLeft > preRight || left > right) {
                    return null;
                }
                TreeNode root = new TreeNode(preorder[preLeft]);
                int rootIdx = -1;
                for(int i = left; i <= right; i++) {
                    if(preorder[preLeft] == inorder[i]) {
                        rootIdx = i;
                    }
                }
                if(rootIdx == -1)
                    return root;
            
                int curSz = rootIdx - left;
                //for(int i = preLeft + 1; i <= preLeft + curSz; i++)
                //    System.out.printf("left: %d \n",preorder[i]);
                //for(int i = preLeft + curSz + 1; i <= preRight; i++)
                //    System.out.printf("right: %d \n",preorder[i]);
                root.left = preInOrder(preorder,preLeft + 1,preLeft + curSz,inorder,left, rootIdx);
                /*
                 * Move preIdx to the most left point of right nde set
                 * For example: [5(L),3(L),2(L),4(R),6(R),8(R)]
                 * 
                 * the number of L nodes is rootIdx - left +1. Therefore, the next preIdx for the right node set
                 * is preIdx + rootIdx - left +1;
                 * 
                 * */
            
                root.right = preInOrder(preorder,preLeft + curSz + 1,preRight,inorder,rootIdx+1, right);
                return root;
            }

            public TreeNode inPostOrder(int[] inorder, int[] postorder, int left, int right, int postLeft, int postRight) {
                TreeNode root = null;
                if(left > right || postLeft > postRight)
                    return null;
                root = new TreeNode(postorder[postRight]);
            
                int rootIdx = -1;
                for(int i = left; i <= right; i++){
                    if(inorder[i] == postorder[postRight]){
                        rootIdx = i;
                        break;
                    }
                }
                if(rootIdx == -1)
                    return root;
                int sz = rootIdx - left;
                root.right = inPostOrder(inorder,postorder,rootIdx + 1, right, postLeft + sz, postRight - 1);
                root.left = inPostOrder(inorder,postorder,left, rootIdx, postLeft, postLeft + sz - 1);
                return root;
            }

    - [Leetcode][106][Tree] Construct Binary Tree from Inorder and Postorder Traversal
        - Description Given inorder and postorder traversal of a tree, construct the binary tree :::info Note: You may assume that duplicates do not exist in the tree.

        For example, given

        inorder = [9,3,15,20,7] postorder = [9,15,7,20,3] Return the following binary tree: :::

            3
               / \
              9  20
                /  \
               15   7

        Explanation: Inorder: left,mid,right Postorder: left,right,mid 1. Use the rightest node of postorder to identify root 2. Divide and conquer inorder by identifying left and right idx 3. Identify next postorder idx. On the left side, it is (postleft ,postLeft+ mid - left - 1); For another, it is (mid - left + postleft,postright-1)

            public TreeNode buildTree2Traverse(int[] inorder, int[] postorder, int left, int right, int postLeft, int postRight) {
                TreeNode ret = null;
                if(left > right){
                    return null;
                }
                ret = new TreeNode(postorder[postRight]);
                int mid = 0;
                for(int i = left; i < right; i++) {
                    if(inorder[i] == postorder[postRight]) {    
                        System.out.printf("root: %d \n",inorder[i]);
                        mid = i;
                        break;
                    }
                }
                ret.left = buildTree2Traverse(inorder,postorder,left, mid - 1, postLeft, mid - 1 - left + postLeft);
                ret.right = buildTree2Traverse(inorder,postorder,mid + 1, right, mid - left + postLeft, postRight - 1);
                return ret;
            }

- BFS
    - [Lintcode][Enhanced BFS][1413]Tree

        Description Two list x, y, representing an edge between x[i] and y[i], the entire set of edges is a tree, and the 1 is the root, and now there is a list a, B, which indicates what the node a[i] and b[i] are, if a[i] and b[i] are brothers, that is, the same parent output 1, if it is a father son relationship, output 2, otherwise output 0. :::info the number of nodes is not more than 100000

        all the numbers are positive integers that is not more than 100000 :::

            Example
            Given x = [1,1], y = [2,3], a = [1,2], b = [2,3], return[2,1].
            
            Explanation:
            1 and 2 are father son relations, 2 and 3 are brothers, and their common parent nodes are 1.
            
            
            Given x = [1,1,2], y = [2,3,4], a = [1,2,1], b = [2,3,4], return[2,1,0].
            
            Explanation:
            1 and 2 are father son relations, 2 and 3 are brothers, their common parent nodes are 1, 1 and 4 are not brothers or paternity.

        Solution - The hardest part is to build the graph and how to speed up the BFS - Use adj graph to avoid reduandant search

            MyGraph mg = new MyGraph(100000);
            for(int i = 0; i < x.length; i++) {
                mg.add(x[i], y[i]);
                mg.add(y[i], x[i]);
            }
            Queue<MyPair<Integer,Integer>> q = new LinkedList<MyPair<Integer,Integer>>();
            q.add(new MyPair<Integer,Integer>(1,-1));
            while(!q.isEmpty()){
                MyPair<Integer,Integer> curNode = q.poll();
                hm.put(curNode.getKey(),curNode.getValue());
                for(int num : mg.adj[curNode.getKey()]){
                    if(hm.get(num) == null)
                        q.add(new MyPair<Integer,Integer>(num,curNode.getKey()));
                }
            }

    - [Lintcode][BFS][1446]Matrix Walking Problem

        Description Given an 01 matrix gird of size n*m, 1 is a wall, 0 is a road, now you can turn a 1 in the grid into 0, Is there a way to go from the upper left corner to the lower right corner? If there is a way to go, how many steps to take at least? :::info 1 <= n <= 1* 10^3 1 <= m <= 1* 10^3 :::

            Example
            Given a = [[0,1,0,0,0],[0,0,0,1,0],[1,1,0,1,0],[1,1,1,1,0]]，return 7.
            
            Explanation:
            Change `1` at (0,1) to `0`, the shortest path is as follows:
            (0,0)->(0,1)->(0,2)->(0,3)->(0,4)->(1,4)->(2,4)->(3,4) There are many other options of length `7`, not listed here.

        Solution: - brute force - BFS and run the times of change each of 1 to 0 - Improvement - Run BFS of start and end point and record best steps in two maps - Go through all of 1 point, try to check the sum of start map of left point and the end map of down or right point, which can calculate the possible minimum steps.

            for(MyPair<Integer,Integer> bNode : blockList) {
                    int bRow = bNode.getKey(), bCol = bNode.getValue();
                    /*Left v.s Right and */
                    if(bRow - 1 >= 0) {
                        int num1 = Integer.MAX_VALUE,num2 = Integer.MAX_VALUE;
                        if(bRow + 1 < rowLen && maps[START_IDX][bRow - 1][bCol] != Integer.MAX_VALUE
                                && maps[END_IDX][bRow + 1][bCol] != Integer.MAX_VALUE) {
                            num1 = maps[START_IDX][bRow - 1][bCol] + maps[END_IDX][bRow + 1][bCol] + 2;
                        }
                        if(bCol + 1 < colLen && maps[START_IDX][bRow - 1][bCol] != Integer.MAX_VALUE
                                && maps[END_IDX][bRow][bCol + 1] != Integer.MAX_VALUE) {
                            num2 = maps[START_IDX][bRow - 1][bCol] + maps[END_IDX][bRow][bCol + 1] + 2;
                        }
                        retVal = Math.min(retVal, Math.min(num1,num2));
                    }
                    if(bCol - 1 >= 0) {
                        int num1 = Integer.MAX_VALUE,num2 = Integer.MAX_VALUE;
                        if(bRow + 1 < rowLen && maps[START_IDX][bRow][bCol - 1] != Integer.MAX_VALUE
                                && maps[END_IDX][bRow + 1][bCol] != Integer.MAX_VALUE) {
                            num1 = maps[START_IDX][bRow][bCol - 1] + maps[END_IDX][bRow + 1][bCol] + 2;
                        }
                        if(bCol + 1 < colLen && maps[START_IDX][bRow][bCol - 1] != Integer.MAX_VALUE
                                && maps[END_IDX][bRow][bCol + 1] != Integer.MAX_VALUE) {
                            num2 = maps[START_IDX][bRow][bCol - 1] + maps[END_IDX][bRow][bCol + 1] + 2;
                        }
                        retVal = Math.min(retVal, Math.min(num1,num2));
                    }
                }

    - [Lintcode][BFS][1565]Modern Ludo I

        Description There is a one-dimensional board with a starting point on the far left side of the board and an end point on the far right side of the board. There are several positions on the board that are connected to other positions, ie if A is connected to B, then when chess falls at position A, you can choose whether to move the chess from A to B. And the connection is one way, which means that the chess cannot move from B to A. Now you have a six-sided dice, find the minimum steps to reach the end. info the index starts from 1. length > 1 The starting point is not connected to any other location connections[i][0] < connections[i][1]

            Description There is a one-dimensional board with a starting point on the far left side of the board and an end point on the far right side of the board. There are several positions on the board that are connected to other positions, ie if A is connected to B, then when chess falls at position A, you can choose whether to move the chess from A to B. And the connection is one way, which means that the chess cannot move from B to A. Now you have a six-sided dice, find the minimum steps to reach the end. info the index starts from 1. length > 1 The starting point is not connected to any other location connections[i][0] < connections[i][1]
            
            Example
            input:
            length = 10
            connections = [[2, 10]]
            output:
            1

            public int modernLudo(int length, int[][] connections) {
                HashMap<Integer,LinkedList<Integer>> connMap = new HashMap<Integer,LinkedList<Integer>>();
                HashMap<Integer,Integer> distMap = new HashMap<Integer,Integer>();
                Queue<MyPair<Integer,Integer>> q = new LinkedList<MyPair<Integer,Integer>>();
                int DICENUM = 6;
                int ret = Integer.MAX_VALUE;
            
                for(int[] conn : connections) {
                    LinkedList<Integer> ll = connMap.getOrDefault(conn[0], new LinkedList<Integer>());
                    ll.add(conn[1]);
                    connMap.put(conn[0], ll);
                }
            
                q.add(new MyPair<Integer,Integer>(1,0));
                while(!q.isEmpty()) {
                    MyPair<Integer,Integer> p = q.poll();
                    int curPoint = p.key;
                    int curSteps = p.value;
            
                    /*Jump Conditions*/
                    if(connMap.get(curPoint) != null) {
                        LinkedList<Integer> l = connMap.get(curPoint);
                        for(Integer dest : l) {
                            if(distMap.get(dest) != null &&
                                    curSteps >= distMap.get(dest)) {
                                    continue;
                            }
                            distMap.put(dest,curSteps);
                            q.add(new MyPair<Integer,Integer>(dest,curSteps));
                        }
                    }
                    for(int i = 1; i <= DICENUM; i++) {
                        if((curPoint + i) > length || ((distMap.get(curPoint + i) != null) &&
                                (curSteps + 1) >= distMap.get(curPoint + i) )) {
                                continue;
                        }
                        distMap.put(curPoint + i,curSteps + 1);
                        q.add(new MyPair<Integer,Integer>(curPoint + i,curSteps + 1));
                    }
                }
                return distMap.get(length);
            }

- DFS
    - [Leetcode][865][LCA & DFS]Smallest Subtree with all the Deepest Nodes

        Given a binary tree rooted at root, the depth of each node is the shortest distance to the root.

        A node is deepest if it has the largest depth possible among any node in the entire tree.

        The subtree of a node is that node, plus the set of all descendants of that node.

        Return the node with the largest depth such that it contains all the deepest nodes in its subtree.

        ![https://i.imgur.com/L0KX9Uy.png](https://i.imgur.com/L0KX9Uy.png)

        :::info Note:

        The number of nodes in the tree will be between 1 and 500. The values of each node are unique. ::: Soliution: - Use DFS to record visited node and find out depth - In the list, the last node should be in the longest list. Traverse those lists and find the common node.

            public int dfsMine(TreeNode node,Map<TreeNode,List<TreeNode>> m,List<TreeNode> l,int depth) {
                if(node == null)
                    return depth-1;
            
                    List<TreeNode> newList = new LinkedList<TreeNode>();
                    newList.addAll(l);
                    newList.add(node);
                    m.put(node, newList);
                    /*for(TreeNode t : newList)
                        System.out.printf("val:%d (visited:%d)dep:%d\n",node.val,t.val,depth);*/
            
                return Math.max(dfsMine(node.left,m,newList,depth+1),dfsMine(node.right,m,newList,depth+1));
            
            }

        - Use record to trace LCA

            int lcaDepth = Integer.MAX_VALUE;
            for(int i = 1; i < arrList.size(); i++) {
                List<TreeNode> b = arrList.get(i);
                for(int j = a.size() - 1; j >= 0; j--) {
                    //System.out.printf("A:%d \n B:%d \n",a.get(j).val,b.get(j).val);
                    if(a.get(j).equals(b.get(j))) {
                        //System.out.printf("EQ:%d dep:%d\n",a.get(j).val,j);
                        if(lcaDepth > j){
                            lcaDepth = j;
                            ret = a.get(j);
                        }
                        break;
                    }
                }
            }

        ### Backtracking

            - [How it works and example](http://www.csie.ntnu.edu.tw/~u91029/Backtracking.html)
            - [difference with DFS](http://programming-study-notes.blogspot.com/2014/03/backtracking.html)

- Union Find
    - [LintCode][1396][Union Find]Set Union

        There is a list composed by sets. If two sets have the same elements, merge them. In the end, there are several sets left. :::info The number of sets n <=1000. The number of elements for each set m <= 100. The element must be a non negative integer and not greater than 100000. :::

            1. Given list = [[1,2,3],[3,9,7],[4,5,10]], return 2.
            
            Explanation:
            There are 2 sets of [1,2,3,9,7] and [4,5,10] left.
            
            2. Given list = [[1],[1,2,3],[4],[8,7,4,5]], return 2.
            
            Explanation:
            There are 2 sets of [1,2,3] and [4,5,7,8] left.

        Solution: - Make two dict - one for Set - record which set belong to which - size: num of sets - init: a[i] = ith num of sets - one for Elements -

        ![https://i.imgur.com/xBI0pwR.png](https://i.imgur.com/xBI0pwR.png)

            - record which elements belong to which set
                - size: num of elements
                - init: num itself

        - Make two functions
            - Find
                - Check out if current set belong to itself set
                - if(f[ith] == -1)
                    - return i;
                - else
                    - do the recursive to find which set it belongs to
                    - f = find(f);
                    - loop to correct it
                        - while(f != i)
                            - f = i;
                            - x = f;
                    - return f;
            - Union
                - go through all sets
                - call find function with param “element current set idx” and find function with param “current set idx” then compare both.

                    void Union(int parent[], int x, int y)
                      {
                      int xset = find(parent, x);
                      int yset = find(parent, y);
                      parent[xset] = yset;
                      }

            public int union(int[][] sets) {
                int len = sets.length;
                f = new int[len];
                for (int i = 0; i < len; i++) {
                    f[i] = i;
                }
            
                int[] eleArrs = new int[100001];
                Arrays.fill(eleArrs, -1);
            
                for (int i = 0; i < len; i++) {
                    for (int ele: sets[i]) {
                        if (eleArrs[ele] == -1) {
                            eleArrs[ele] = find(i);
                        } else {
                            int fa = find(eleArrs[ele]);
                            int fb = find(i);
                            if (fa != fb) {
                                f[fa] = fb;
                            }
                        }
                    }
                    for (int j = 0; j < len; j++) {
                        System.out.printf("%d round: idx:%d val:%d \n",i,j,f[j]);
                    }
                }
            
                int ans = 0;
                for (int i = 0; i < len; i++) {
                    if (f[i] == i) {
                        ans ++;
                    }
                }
                return ans;
            }
            
            private int find(int x) {
                if (f[x] == x) {
                    return x;
                }
            
                return f[x] = find(f[x]);
            }

- LinkedList
    - [Leetcode][203] Remove Linked List Elements

            Remove all elements from a linked list of integers that have value val.
            
            Example:
            
            Input: 1->2->6->3->4->5->6, val = 6 Output: 1->2->3->4->5

        Solution: - Prepare prev, cur, and head - There are two different ways to move prev - remove head - move to head - remove child - X move - non-remove - normal move

            struct ListNode* removeElements(struct ListNode* head, int val) {
                struct ListNode *prev,*ret, *p;
                if(head == NULL)
                    return NULL;
                prev = ret = p = head;
                while(p != NULL){
                    if(p->val == val){
                        if(p == ret){//head
                            ret = ret->next;
                            prev = ret;
                        }
                        else{
                            prev->next = p->next;
                        }
                    }
                    else{
                        prev = p;
                    }
                    p = p->next;
                }
                return ret; 
            }

- Others
    - [Leetcode][ATOI][8] String to Integer (atoi)

            Implement atoi which converts a string to an integer.
            
            The function first discards as many whitespace characters as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many numerical digits as possible, and interprets them as a numerical value.
            
            The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function.
            
            If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed.
            
            If no valid conversion could be performed, a zero value is returned. :::info Note:
            
            Only the space character ’ ’ is considered as whitespace character. Assume we are dealing with an environment which could only store integers within the 32-bit signed integer range: [−231, 231 − 1]. If the numerical value is out of the range of representable values, INT_MAX (231 − 1) or INT_MIN (−231) is returned. 
            
            Example 1:
            
            Input: "42"
            Output: 42
            Example 2:
            
            Input: "   -42"
            Output: -42
            Explanation: The first non-whitespace character is '-', which is the minus sign.
                         Then take as many numerical digits as possible, which gets 42.
            Example 3:
            
            Input: "4193 with words"
            Output: 4193
            Explanation: Conversion stops at digit '3' as the next character is not a numerical digit.
            Example 4:
            
            Input: "words and 987"
            Output: 0
            Explanation: The first non-whitespace character is 'w', which is not a numerical 
                         digit or a +/- sign. Therefore no valid conversion could be performed.
            Example 5:
            
            Input: "-91283472332"
            Output: -2147483648
            Explanation: The number "-91283472332" is out of the range of a 32-bit signed integer.
                         Thefore INT_MIN (−231) is returned.

        Solution: 1. Consifer negative (-1234) 2. Consider string + value (ab1234) 3. Consider space (__12 or 1__2) 4. Consider boundary - -2^31 - 2^31 - 1 5. Consider Decimal places 6. opening is 0 or + or +- 7. num+operator+num 8. num+string+num - Create two functions

            int isNum(char c){
                if(c - '0' >= 0 && c - '9' <= 0){
                    return TRUE;
                }
                else
                    return FALSE;
            }
            int isTrimChar(char c){
                if(c == ' ')
                    return TRUE;
                else
                    return FALSE;
            }

        - Trim Space

            while(isTrimChar(input[left])){
                    left++;
            }

        - Check if only one word

            if(right == left && !isNum(input[left])){
                *flag = FALSE;
                return 0;
            }

        - Decide sign bit

            /*Negative judgement*/
            if(input[left] == '-'){
                negative = -1;
                left++;
            }
            else if(input[left] == '+'){
                left++;
            }
            else{
                /*String with Value judgement*/
                if(isNum(input[left]) != TRUE){
                    *flag = FALSE;
                    return 0;
                }
            }

        - Calculate body until the last legal digit

            /*Calculation code body*/
            while(isNum(input[left])){
                retVal = retVal*10 + (input[left] - '0');
                /*Overflow Judagement*/
                if(retVal > MAX_INT){  
                    if(negative == (-1)){
                        *flag = OVER_NEGATIVE;
                        return -(MAX_INT+1);
                    }
                    else{
                        *flag = FALSE;
                        return MAX_INT;
                    }
                }
                left++;
            }
            /*Or if no use long*/
            if retVal > 0x7FFFFFFF/10 or retVal == 0x7FFFFFFF/10 and input[left] > 7:

    - [Leetcode][1542][Time Format]NextTime Norepeat

        Description Give a String, representing the time, such as “12:34”(This is a legal input data), and find its next time does not repeat the number. If it is the largest“23:59”, the reply is the smallest“01:23”. If the input is illegal, return -1.

            Example
            Given: "23:59"
            
            Return:  "01:23"

        1.The given String represents a time of 24 hours 2.The string contains only numeric characters and “:” 3. The length of the string is 5

        Solution: - transfer time into decimal number in 4 digits. Then switch it back

            # Transfer time in string format to Ineteger - hh * 100 + mm
            for(int i = 0; i < 2; i++) {
                if(i == 0) {
                    if(isInteger(timeDiv[i]) == false || Integer.parseInt(timeDiv[i]) > 23) {
                        return s;
                    }
                    else {
                        num +=  Integer.parseInt(timeDiv[i])*100;
                    }
                }
                else {
                    if(isInteger(timeDiv[i]) == false || Integer.parseInt(timeDiv[i]) > 59) {
                        return s;
                    }
                    else {
                        num += Integer.parseInt(timeDiv[i]);
                    }
                }
            }

    - Hash Set
    - [Leetcode][89] Gray Code

            The gray code is a binary numeral system where two successive values differ in only one bit.
            
            Given a non-negative integer n representing the total number of bits in the code, print the sequence of gray code. A gray code sequence must begin with 0.
            
            Example 1:
            
            Input: 2
            Output: [0,1,3,2]
            Explanation:
            00 - 0
            01 - 1
            11 - 3
            10 - 2
            
            For a given n, a gray code sequence may not be uniquely defined.
            For example, [0,2,3,1] is also a valid gray code sequence.
            
            00 - 0
            10 - 2
            11 - 3
            01 - 1
            Example 2:
            
            Input: 0
            Output: [0]
            Explanation: We define the gray code sequence to begin with 0.
                         A gray code sequence of n has size = 2n, which for n = 0 the size is 20 = 1.
                         Therefore, for n = 0 the gray code sequence is [0].

        Solution

            def grayCode(self, n):
                '''
                from up to down, then left to right
            
                0   1   11  110
                        10  111
                            101
                            100
            
                start:      [0]
                i = 0:      [0, 1]
                i = 1:      [0, 1, 3, 2]
                i = 2:      [0, 1, 3, 2, 6, 7, 5, 4]
                '''
                results = [0]
                for i in range(n):
                    ret = list(reversed(results))
                    print ret
                    results += [x + pow(2, i) for x in reversed(results)]
                return results

    - [Leetcode][82]Remove Duplicates from Sorted List II

            Given a sorted linked list, delete all nodes that have duplicate numbers, leaving only distinct numbers from the original list.
            
            Example 1:
            
            Input: 1->2->3->3->4->4->5
            Output: 1->2->5
            Example 2:
            
            Input: 1->1->1->2->3
            Output: 2->3

        Solution: The point is that when it ends up the dup deleteing process, the prev node should wait 1 time for avoiding the case if next dup case starts. E.g, 2,3,3,4,4. we should wait until deleting node 4 then move prev pointer from 2 to others.

            def deleteDuplicates(self, head):
                    """
                    :type head: ListNode
                    :rtype: ListNode
                    """
                    if head == None or head.next == None:
                        return head
                    dummy = ListNode(-1)
                    dummy.next = head
                    prev, node = dummy, head.next
                    target = head.val
                    isDup = False
                    while node != None:
                        if(target == node.val):
                            prev.next = node.next
                            isDup = True
                        else:
                            if isDup is not True:
                                prev = prev.next
                            else:
                                isDup = False
                        target = node.val
                        node = node.next
                    return dummy.next

    - [Leetcode][172]Factorial Trailing Zeroes

            Given an integer n, return the number of trailing zeroes in n!.
            
            Example 1:
            
            Input: 3
            Output: 0
            Explanation: 3! = 6, no trailing zero.
            Example 2:
            
            Input: 5
            Output: 1
            Explanation: 5! = 120, one trailing zero.
            Note: Your solution should be in logarithmic time complexity.

        Solution:

            def trailingZeroes(self, n):
                """
                :type n: int
                :rtype: int
                """
                retNum = 0
                if n < 5:
                    return 0
                while(n != 0):
                    retNum += n/5
                    n /= 5
                return retNum

    - [AppDynamic][Hashmap] Split Array into Consecutive Subsequences (no seqeuence)
        - Divide a list of numbers (no duplicates) into groups of consecutive numbers. Maintain the original order

            Example: 8,2,4,7,1,0,3,6;
            Output: [[2,4,1,0,3], [8,7,6]])
            Follow-up:
             finish it in O(n)

        Solution: - Sort + Hash - Sort ar first, iterate it can get Consecutive number group. Put it into Hash, which key is num and value is group num - TC: O(nlogn + n) - Reiterate the num array again. Compare hash and put into list - Hash + Hash - Scan once, then establish a hashmap, which key is num and value is not big deal. - Use arr[i] - 1 to search in hash then decide if it is the first point. - modify the value of each key in hashmap to record arr[i] and group num. - iterate the num array again, if match key in the new hashmap, put it into the group numth list. - TC: O(n + n) ## [Leetcode][two pointer][713] Subarray Product Less Than K Your are given an array of positive integers nums.

        Count and print the number of (contiguous) subarrays where the product of all the elements in the subarray is less than k.

            Example 1:
            Input: nums = [10, 5, 2, 6], k = 100
            Output: 8
            Explanation: The 8 subarrays that have product less than 100 are: [10], [5], [2], [6], [10, 5], [5, 2], [2, 6], [5, 2, 6].
            Note that [10, 5, 2] is not included as the product of 100 is not strictly less than k.

        Note:

        0 < nums.length <= 50000. 0 < nums[i] < 1000. 0 <= k < 10^6

        Solution: - Brute Force - Run a for loop from 0 - n-1 - Run a for loop from i+1 to len -1 - Calculate production of introduced elements until it surpasss provided bound - Add increased possibliities - TC: O(n^2) - Two pointer - Run a for loop from 0 - n-1 - Calculate production of introduced elements - if over bound, increase a idx from left and divide the production from array[left], until it become lower than bound again. - Add increased possibilities - Ex -

        ![https://i.imgur.com/AkHpDVH.png](https://i.imgur.com/AkHpDVH.png)

        TC: O(2n)

            public int numSubarrayProductLessThanK(int[] nums, int k) {
                int ret = 0, pd= 1, left = 0;
                if(k == 0)
                    return ret;
                for(int i = 0; i < nums.length; i++) {
            
                    pd *= nums[i];
                    while(left < i && pd >= k) {
                        pd /= nums[left++];
                    }
                    if(pd < k)
                        ret += (i - left) + 1;  
                }
                return ret;
            }

    - [Lintcode][Subseq][818]Subset With Target

        Give an array and a target. We need to find the number of subsets which meet the following conditions: The sum of the minimum value and the maximum value in the subset is less than the target. :::info The length of the given array does not exceed 50. target <= 100000.

            Example
            Give array = [1,5,2,4,3], target = 4, return 2.
            
            Explanation:
            Only subset [1],[1,2] satisfy the condition, so the answer is 2.
            Give array = [1,5,2,4,3],target = 5, return 5.
            
            Explanation:
            Only subset [1],[2],[1,3],[1,2],[1,2,3] satisfy the condition, so the answer is 5.

        Solution: - Two concepts - subsequene combination numbers - 2^n - 1 (use bits to represent all of combinations) - two pointers - Sort in the beginning - use two pointers, idx i is the idx of minimal number, j is the idx of possible maximal number - if the sum is smaller than target, use the subseq number fomula to calculate all of possible combination number which include minimal number.

            public long subsetWithTarget(int[] nums, int target) {//818
                // Write you code here
                long ret = 0;
                if(nums.length == 0)
                    return ret;
            
                Arrays.sort(nums);
                for(int i = 0; i < nums.length; i++) {
                    if(nums[i] < target) {
                        int right = nums.length - 1;
                        if(nums[i] + nums[i] < target)
                            ret += 1;
                        while(right > i) {
                            if(nums[i] + nums[right] < target) {
                                //System.out.printf("%d %d %d \n",right,i, (int)Math.pow(2, right - i) - 1);
                                ret += Math.pow(2, right - i) - 1;
                                break;
                            }
                            right--;
                        }
                        //System.out.printf("ret %d \n",ret);
                    }
                }
                //System.out.printf("%d \n",ret);

    - [Leetcode][139][Math] Poor Pigs

        [reference link](http://bookshadow.com/weblog/2016/11/08/leetcode-poor-pigs/) There are 1000 buckets, one and only one of them contains poison, the rest are filled with water. They all look the same. If a pig drinks that poison it will die within 15 minutes. What is the minimum amount of pigs you need to figure out which bucket contains the poison within one hour.

        Answer this question, and write an algorithm for the follow-up general case.

        Follow-up:

        If there are n buckets and a pig drinking poison will die within m minutes, how many pigs (x) you need to figure out the “poison” bucket within p minutes? There is exact one bucket with poison.

            buckets = pow(r + 1, n)
            n = log(buckets, r + 1)
            
            public int poorPigs(int buckets, int minutesToDie, int minutesToTest) {
                int pigs = 0;
                while(Math.pow(minutesToTest/minutesToDie + 1, pigs) < buckets)
                    pigs ++;
                return pigs;
            
            }

    - [Leetcode][720][Hash Set] Longest Word in Dictionary

        Given a list of strings words representing an English Dictionary, find the longest word in words that can be built one character at a time by other words in words. If there is more than one possible answer, return the longest word with the smallest lexicographical order.

        If there is no answer, return the empty string.

            Example 1:
            Input: 
            words = ["w","wo","wor","worl", "world"]
            Output: "world"
            Explanation: 
            The word "world" can be built one character at a time by "w", "wo", "wor", and "worl".
            Example 2:
            Input: 
            words = ["a", "banana", "app", "appl", "ap", "apply", "apple"]
            Output: "apple"
            Explanation: 
            Both "apply" and "apple" can be built from other words in the dictionary. However, "apple" is lexicographically smaller than "apply".

        Note:

        All the strings in the input will only contain lowercase letters. The length of words will be in the range [1, 1000]. The length of words[i] will be in the range [1, 30].

        - Find out the word can be build one char at time
        - Use Set to call contain funtion to filter non-dict word, then use compareTo to achieve smallest lexicographical order

            class Solution {
                public String longestWord(String[] words) {
                    Set<String> hs = new HashSet<String>(Arrays.asList(words));
                    String maxWord = "";
                    for (String w : words) {
                        int i;
                        for (i = 1; i <= w.length(); i++) {
                            if (!hs.contains(w.substring(0, i)))    break;
                        }
                        /*i > w.length means that it could be char by char until the whole word*/
                        if (i > w.length()) {
                            if (w.length() > maxWord.length() || (w.length() == maxWord.length() && w.compareTo(maxWord) < 0)) {
                                maxWord = w;
                            }
                        }
                    }
                    return maxWord;
                }
            }

# Reference

[Cspiration 留学两年多刷题过三千，教你刷题不再困难；全美唯一Java版本Leetcode视频讲解](https://cspiration.com/leetcodeClassification?fbclid=IwAR3nc60Ev7isTTpgfvS-Q7yf2pOlYNiaXK9UFj0OHN0quG0_qmBMf67J7Dg#10101)