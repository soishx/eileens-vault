---
publish: true
created: 2025-02-03T16:07:26.2626+08:00
modified: 2025-08-29T10:16:47.4747+08:00
---
- the size of an array **cannot** be changed once it's created

## Declaration and Initialization
```java
   int[] arr = new int[5]; // creates an array of length 5
   int[] arr2 = {1, 2, 3, 4, 5}; // direct initialization
```

## For-each loop
- used for array and [[03-ArrayList|arraylist]]
- aka enhanced for-loop
- **Read-only**: you modify a copy of the element, so the original array is unaffected (**this only holds for primitive types**, not reference types)
```java
   for (typeName variableName : arrayName){
	//statements
   }
```

## Common Algorithms
### Maximum / Minimum
Using maximum as the example:
```java
int largest = values[0]; //initialize

//traverse the string to find max
for(int i = 1; i < values.length; i++){  
	if(values[i] > largest){
		largest = values[i];
	}
}
```
- There are two ways to write line 1
	1. One is shown above: set the initial value to one of the numbers in the array
	2. The other is shown below: start from the minimum value of the Integer class (when finding a minimum, start from MAX_VALUE)
```java
	   int largest = Integer.MIN_VALUE;
```

### Sum and Average
```java
double sum = 0;
for(int element : values){
	sum += element;
}
double average = 0;
//the array should have a length greater than zero
if(values.length > 0){
	average = sum / values.length;
}
```

### !! Check All Elements
```java
for(int element : values){
	if(element < 60){
		return false;
	}
}
return true;
```

### Count Numbers
```java
int count = 0;
for(int element : values){
	if(element > 90){
		count++;
	}
}
return count;
```

### !! Reverse Arrays
```java
int[] values = {1, 2, 3, 4, 5, 6, 7, 8};

int temp;
for(int i = 0; i < values.length / 2; i++){
//swap
	temp = values[values.length - 1 - i];
	values[values.length - 1 - i] = values[i];  //the indices of the two swapped elements add up to length - 1
	values[i] = temp;
}

for(int e: values){
	System.out.print(e + " ");
}
```

Common question type:
intended to return true if \[condition\], return false otherwise
- initialize: whichever of the two conditions is harder to satisfy
	- e.g. check if an int\[\] is decreasing --> initialize to true
- Loop through to check; when you find a counterexample, set it to the opposite boolean value