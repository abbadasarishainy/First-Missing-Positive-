# First-Missing-Positive
First Missing Positive 
class Solution:
    def firstMissingPositive(self, n):
        l = len(n)
        for i in range(l):
            while True:
                v = n[i]
                if v < 1:
                    break
                if v > l:
                    break
                if n[v - 1] == v:
                    break
                n[i], n[v - 1] = n[v - 1], n[i]
        for i in range(l):
            if n[i] != i + 1:
                return i + 1
        return l + 1