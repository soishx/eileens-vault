---
publish: true
created: 2025-02-15T16:35:01.011+08:00
modified: 2025-09-04T14:35:01.011+08:00
---
## Declaration and Initialization
```java
int[][] values = new int[3][4]; //the order is [row][column]
int[][] values = {{5,8,7,2},{0,1,-1,-3}{1,3,0,2}};
```

## Access
- access an individual element: `int number = values[i][j];`
- access the ith row: `int[]number = values[i];`
- get the number of rows: `int r = values.length;`
- get the number of columns: `int c = values[0].length;`

## Traversal
### row-major order
```java
for(int r = 0; r < values.length; r++){
	for(int c = 0; c < values[0].length; c++){
		//value[r][c]
	}
}
```

### column-major order
```java
for(int c = 0; c < values[0].length; c++){
	for(int r = 0; r < values.length; r++){
		//value[r][c]
	}
}
```

### for-each loops
```java
for(int[] row: values){
	for(int element: row){
		System.out.print(element + " ");
	}
	System.out.println();
}
```
