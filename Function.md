# Fuctions 

- Objective of writing a function is so that it returns a value. So for a given arguments it will return a value.

#### Print

- `print` prints the value in the console.
- If there is no `print` in the code, then no value gets printed.
- If print is in the function, but function is not executed then nothing is printed in the console.
```python
myList = [1,2,3]

def sum(list):
	total = 0
	for item in list:
		total = total + item
		print total
```

**There are two ways to call function sum(myList) and print sum(myList)**