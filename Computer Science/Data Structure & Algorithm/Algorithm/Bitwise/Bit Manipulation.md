
The reason why we are covering bit manipulation last is because this is not really an algorithm or a data structure, rather it is a concept in computer science and allows us to use certain tricks to solve and improve the complexity of certain algorithms. Furthermore, this topic is not as common in coding interviews but knowledge of it is still beneficial in many areas of programming.

Recall from the very first chapter about bits. We mentioned that a bit is the most fundamental unit that a computer uses to represent data.

Let's take a look at how we can use bits to solve algorithmic problems.

## Truth Tables and Bit Operations

With bits, we can perform the following operations:

1. **AND** - When applied to two bits, both of the bits must be 11 to get a 11. Otherwise, we will get a 00. Represented using the `&` symbol.
    
2. **OR** - When applied to two bits, only one of the bits has to be a 11 to get a 11. This means if both bits are 11, we will get a 11 and 00 if both bits are 00. Represented using the `|` symbol.
    
3. **XOR** - When applied to two bits, we will get a 11 if only one of the bits is a 11. Otherwise, we will get a 00. Represented using the `^` symbol.
    
4. **Negation** - Negation just flips the current bit. Negation of 00 is 11, and negation of 11 is 00. Represented using the `~` symbol.
    
5. **Shifting Bits** - Shifting bits refers to shifting our bits, either to the left or to the right. It takes all of the bits and shifts them by one position either to the left or to the right. `>>` is a right shift and `<<` is a left shift.

> Technically speaking, shifting to the left means multiplying the given integer by 2 and shifting to the right means dividing the given integer by 2. Doubling and halving, respectively.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/d6912f8f-cdf1-4dce-998e-35b44ff9d600/sharpen=1)

To demonstrate the above concepts, let's take 001001 for example, which represents 11 in decimal.

Performing left shift three times will result in the following, where in the last operation, we truncate the `1` and replace it with a `0`.

`001 << 1` = `010`  
`010 << 1` = `100`  
`100 << 1` = `000`

The following demonstrates how we concluded `001` represents `1` in decimal. We can use this to convert any binary into decimal and any decimal into binary.![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/2b62ec4f-070a-49e4-39a5-7d2be7ad7300/sharpen=1)
Below is the code representing what we discussed so far.
```python
# AND
n = 1 & 1

# OR
n = 1 | 0

# XOR
n = 0 ^ 1

# NOT (negation)
n = ~n

# Bit shifting
n = 1
n = n << 1
n = n >> 1
```
