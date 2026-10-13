# my-dsa
##FIND DUPLICATES IN ARRAY:

class Solution {
    public int findDuplicate(int[] nums) {
        int slow = nums[0];
        int fast = nums[0];

  do {
            slow = nums[slow];
            fast = nums[nums[fast]];
        } while (slow != fast);

   // Phase 2: Find the duplicate
        fast = nums[0];

   while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
      }

   return slow;
    }
}


import java.util.HashMap;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        int[] arr = {4, 7, 4, 9, 7, 2, 4};
        HashMap<Integer, Integer> freq = new HashMap<>();

// Step 1: Count each number
        for (int num : arr) {
            if (freq.containsKey(num)) {
                freq.put(num, freq.get(num) + 1);
            } else {
                freq.put(num, 1);
            }
        }

 // Step 2: Find duplicates
        ArrayList<Integer> duplicates = new ArrayList<>();

  for (int num : freq.keySet()) {
            if (freq.get(num) > 1) {
                duplicates.add(num);
            }
        }

  System.out.println(duplicates);
    }
}

