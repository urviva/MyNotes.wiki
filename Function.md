# Fuctions 

- Objective of writing a function is so that it returns a value. So for a given arguments it will return a value.

#### Print

- `print` prints the value in the console.
- If there is no `print` in the code, then no value gets printed.
- If print is in the function, but function is not executed then nothing is printed in the console.

####=> sum(myList)
```python
# Example where function is not executed
# This will not print anything because function is not executed
myList = [1,2,3]

def sum(list):
	total = 0
	for item in list:
		total = total + item
		print total

O/p: ----
```

**There are two ways to execute function sum(myList) and print sum(myList)**

```python
# Example where function is executed using print inside the for loop
myList = [1,2,3]

def sum(list):
	total = 0
	for item in list:
		total = total + item
		print total
sum(myList)

O/P:
1
3
6
```

```python
# Example where function is executed using print outside the for loop
myList = [1,2,3]

def sum(list):
	total = 0
	for item in list:
		total = total + item
        print total
sum(myList)

O/P:
6
```

####=> print sum(myList)
```python
# Example where function is  executed using print **inside** the for loop
myList = [1,2,3]

def sum(list):
	total = 0
	for item in list:
		total = total + item
		print total
print sum(myList)

O/P:
1
3
6
None
```

```python
# Example where function is executed using print **outside** the for loop
myList = [1,2,3]

def sum(list):
	total = 0
	for item in list:
		total = total + item
        print total
Print sum(myList)

O/P:
6
None
```

**None is seen in output when print sum(myList) is executed because there is no value to return**

#### return
- `return` is only written inside the function
- `return` does not print value in the console
- `return` cannot be written outside of the function
- Again `return` is only written within a function. When you write `return` **inside** the `for` loop, first time when you encounter the `return` in first loop, it will `return` a value to the function and the function ends. If `return` is written **outside** of the `for` loop, then once the entire `for` loop is executed, it will encounter `return` and the value to the function is then returned