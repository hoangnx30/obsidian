Link: [https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/)


Solution 1: [[Sliding Windows]]
```javascript
function longestSubstringWithKdistinct(str, k) {
  let start = 0;
  let maxLength = 0;
  const charFrequency = {};

  for (let end = 0; end < str.length; end++) {
    const currentChar = str[end];
    if (!charFrequency[currentChar]) {
      charFrequency[currentChar] = 0;
    }
    charFrequency[currentChar]++;

    while (Object.keys(charFrequency).length > k) {
      const startChar = str[start];
      charFrequency[startChar]--;
      if (charFrequency[startChar] === 0) delete charFrequency[startChar];

      start++;
    }

    maxLength = Math.max(end - start + 1, maxLength);
  }
  console.log(maxLength);
  return maxLength;
}

longestSubstringWithKdistinct("araaci", 2); //4, The longest substring with no more than '2' distinct characters is "araa".
longestSubstringWithKdistinct("araaci", 1); //2, The longest substring with no more than '1' distinct characters is "aa".
longestSubstringWithKdistinct("cbbebi", 3); //5, The longest substrings with no more than '3' distinct characters are "cbbeb" & "bbebi".

```
#algorithm  #sliding-windows 