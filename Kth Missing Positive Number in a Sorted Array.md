Given a sorted array of distinct positive integers arr[], You need to find the kth positive number that is missing from the arr[].

Examples:
```
Input: arr[] = [2, 3, 4, 7, 11], k = 5
Output: 9
Explanation: Missing are 1, 5, 6, 8, 9, 10… and 5th missing number is 9.
```
```
Input: arr[] = [1, 2, 3], k = 2
Output: 5
Explanation: Missing are 4, 5, 6… and 2nd missing number is 5.
```
```
Input: arr[] = [3, 5, 9, 10, 11, 12], k = 2
Output: 2
Explanation: Missing are 1, 2, 4, 6… and 2nd missing number is 2.
```
Constraints:
1 ≤ arr.size() ≤ 105
1 ≤ k ≤ 105
1 ≤ arr[i] ≤ 106


```cpp
class Solution {
  public:
   int kthMissing(vector<int> &arr, int k) {
        // code here
        int n = arr.size();
        int start = 0;
        int end = arr.size()-1;
        int index = n-1;
        
        while(start<=end){
            int mid = start+((end-start)/2);
            
            int miss = arr[mid]-(mid+1); // missing element from that index.
            
            if(miss<k)start=mid+1;
            else {
                index=mid;
                end= mid-1;
                
            }
        }
        
        int miss = arr[index] - (index+1);
        
        if(miss>=k){
           int a = miss-k;
           return arr[index]-(a+1);
        }
        else{
            k-=miss;
            return arr[index]+k;
        }
        
    }
};
```
