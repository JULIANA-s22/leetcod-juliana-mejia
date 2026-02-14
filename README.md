# Reto 1 de leet code twoSum

class Solution(object):

    def twoSum(self, nums, target):
        """
        n**2
        """
        longitudVect = len(nums)
        
        for i in range(longitudVect):
            for j in range(i + 1, longitudVect):
                if nums[i] + nums[j] == target:
                    return [i, j]
        
