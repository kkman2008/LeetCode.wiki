Given a string containing just the characters '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

Example 1:
Input: "(()"
Output: 2
Explanation: The longest valid parentheses substring is "()"

Example 2:
Input: ")()())"
Output: 4
Explanation: The longest valid parentheses substring is "()()"

Brute Force
Iterate each string slice, check validity and update the longest value.
each validation cost O(n), O(n^2) to check all slices -> O(n^3)
space O(n), for the stack
class Solution(object):
    def longestValidParentheses(self, s):
        """
        :type s: str
        :rtype: int
        """
        res = 0
        for i in range(len(s)):
            for j in range(i+2, len(s)+1, 2):
                if self.isValid(s[i:j]):
                    res = max(res, j-i)
        return res
    
    def isValid(self, s):
        stack = []
        for i in range(len(s)):
            if s[i] == '(':
                stack.append('(')
            elif stack and stack[-1] == '(':
                stack.pop()
            else:
                return False
        return len(stack) == 0
DP
see solution
multiple corner cases, hard to figure out.
Time O(n)
Space O(n)
class Solution(object):
    def longestValidParentheses(self, s):
        """
        :type s: str
        :rtype: int
        """
        res = 0
        dp = [0] * len(s)
        for i in range(1,len(s)):
            if s[i] == ')':
                if s[i-1] == '(':
                    dp[i] = 2 + (dp[i-2] if i>=2 else 0)
                # i-dp[i-1] > 0 means odd is impossible
                elif i-dp[i-1] > 0 and s[i-dp[i-1]-1]=='(':
                        dp[i] = dp[i-1] + (dp[i-dp[i-1]-2] if (i-dp[i-1]>=2) else 0) +2
                res = max(dp[i], res)
        return res
stack with index
push each ( 's index to the stack
pop index for each ), if stack becomes empty, push the current index, which to be used as the reference for next update.
if not empty after pop, update the valid length.
Reason for do both side is to avoid the situation that the starting length won't be updated for only 1 side. That's to say the smaller starting valid length will block the update for the longer length in the back.
time O(n), traverse the whole length
space O(n) size of stack goes up to n
class Solution(object):
    def longestValidParentheses(self, s):
        """
        :type s: str
        :rtype: int
        """
        res = 0
        # -1 used to add to the 1st pair -(-1) = +1
        stack = [-1]
        for i in range(len(s)):
            if s[i] == '(':
                stack.append(i)
            else:
                stack.pop()
                # pop until stack empty
                if not stack:
                    stack.append(i)
                # while not empty keep updating valid length
                else:
                    res = max(res, i-stack[-1])
        return res
Counting from both ends
keep track of # of ( and ), update when 2 counts are equal.
if # ) > # (, then reset both to 0
time O(n)
space O(1), only 2 counters
class Solution(object):
    def longestValidParentheses(self, s):
        """
        :type s: str
        :rtype: int
        """
        l = r = res = 0
        for i in range(len(s)):
            if s[i] == '(':
                l += 1
            else:
                r += 1
            
            if l == r:
                res = max(res, 2*r)
            elif r > l:
                l = r = 0
        l = r = 0
        for i in range(len(s))[::-1]:
            if s[i] == '(':
                l += 1
            else:
                r += 1
            
            if l == r:
                res = max(res, 2 * l)
            elif l >= r:
                l = r =0
        return res