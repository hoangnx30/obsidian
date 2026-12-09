[[Sliding Windows]]
Given a string `s`, find the length of the **longest** substring without repeating characters.

Example: 
1. s = "abba" => 2
2. s = "123145" => 5
3. s = "" => 0
4. s = " " => 1

Solution 1: Brute Force


Solution 2: Sliding Windows [[Sliding Windows]]

```javascript
/**
* @param {string} s
* @return {number}
*/

var lengthOfLongestSubstring = function (s) {
	const map = new Map();
	let start = 0;
	let maxLength = 0;
	
	for (let i = 0; i < s.length; i++) {
		if (map.has(s[i])) {	
			start = Math.max(start, map.get(s[i]) + 1);
		}
		
		map.set(s[i], i);
		const currentLength = i - start + 1;
		maxLength = Math.max(currentLength, maxLength);
	}
	return maxLength;
};

  

console.log(lengthOfLongestSubstring("abba"));
```



#algorithm #sliding-windows