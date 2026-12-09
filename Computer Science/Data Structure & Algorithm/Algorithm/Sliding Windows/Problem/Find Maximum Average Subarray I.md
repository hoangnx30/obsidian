

Solution 1: Brute Force
```javascript
/**
* @param {number[]} nums
* @param {number} k
* @return {number}
*/

var findMaxAverage = function (nums, k) {
	let max = Number.MIN_SAFE_INTEGER;
	
	for (let i = 0; i < nums.length - k + 1; i++) {
		let sum = 0
		for(let j = i ; j < i + k; j++) {
			sum += nums[j]
		}
		max = Math.max(max, sum)
	}
	return max / k;
};
```

Solution 2: [[Sliding Windows]]
```javascript
/**
* @param {number[]} nums
* @param {number} k
* @return {number}
*/

var findMaxAverage = function (nums, k) {
	let max = Number.MIN_SAFE_INTEGER;
	let windowSum = 0;
	let start = 0;
	
	for (let i = 0; i < nums.length; i++) {
		windowSum += nums[i];
		if (i - start + 1 === k) {
			max = Math.max(max, windowSum);
			windowSum = windowSum - nums[start];
			start++;
		}
	}
	return max / k;
};
```

#algorithm  #sliding-windows 