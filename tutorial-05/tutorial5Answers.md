# Tutorial 05 — Answers

### Question 1a

float [] arrayName = new float [12];

### Question 1b

char [] arrayName = {'A','B','C','D','E'};

### Question 1c

String [] students = new String [100];

### Question 1d

int [][] arrayName = new int [6][2];

### Question 1e

int [][] arrayName = {{6,9},{2,5},{4,6}};

### Question 1f

arrayName [2][2] = 4;
arrayName [3][1] = 3;
arrayName [3][2] = 7;

### Question 1g

for (int i = 0; i<arrayName.length: i++){
    System.out.println(arrayName[i]);
}

### Question 2a

Change ' ' to " "

### Question 2b

num.length()  --->  num.length
sum += num; ---> sum += num[k];

### Question 2c

add in line which defines row of jagged array/ add value for array
int [][] t = new int [3][]; ---> int [][] t = new int [3][2];

int [][] t = new int [3][];
t[1] = new int [2];

### Question 2d

score ++i = 5, since score.length = 5, it can only accept value until 4
thus ++i ---> i++

### Question 3

{961,31,1,31,31}

### Question 4

```java
int count = 0;
for (int  i = 0; i < sentence.length; i++){
    if (sentence[i] == "the"){
        count++;
    }
}
System.out.println(count);
```

### Question 5

for (int i=(array.length-1); i>=0; i--){
    System.out.println(array[i]);
}

### Question 6

```java
Random dice = new Random();
int num = dice.nextInt(256);
System.out.println(num);
int [] bin = new int [8];
for (int i = 0; i<bin.length; i++){
    int count1 = (int)Math.pow(2,(i+1));
    int count2 = 256/count1;
    if(num/count2>=1){
        bin[i] = 1;
        num = num%count2;
    }
    else{
        bin[i]=0;
    }
}
for (int i = 0; i<bin.length; i++){
    System.out.print(bin[i]);
}
System.out.println("");
```