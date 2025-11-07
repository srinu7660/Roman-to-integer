# Roman-to-integer
class Solution:     def romanToInt(self,s):         r={'I':1,'V':5,'X':10,'L':50,'C':100,'D':500,'M':1000}         t=0         for i in range(len(s)):             t+=-r[s[i]] if i+1&lt;len(s) and r[s[i]]&lt;r[s[i+1]] else r[s[i]]         return t
