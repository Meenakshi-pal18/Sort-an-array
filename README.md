# Sort-an-array by selection sort
class Solution {
public:
    vector<int> sortArray(vector<int>& nums) {
        int n=nums.size();
        for(int i=0;i<n-1;i++){
            int p=i;
            for(int j=i+1;j<n;j++){
                if(nums[j]<nums[p]){
                    p=j;
                }
            }
            swap(nums[i],nums[p]);
        }
        return nums;
    }
};
#sort-an-array by bubble sort
class Solution {
public:
    vector<int> sortArray(vector<int>& nums) {
        int n=nums.size();
        for(int i=0;i<n-1;i++){
            for(int j=0;j<n-i-1;j++){
                if(nums[j]>nums[j+1]){
                    swap(nums[j],nums[j+1]);
                }
            }
        }
        return nums;
    }
};
