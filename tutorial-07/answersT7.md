# Tutorial 07 — Answers

### Question 1a

```java
Random dice = new Random ();
try{
    PrintWriter outputStream = new PrintWriter (new FileOutputStream("data.txt"));
    for(int i = 0; i<10; i++){
        int n = dice.nextInt(1001);
        outputStream.print(n+" ");
    }
    outputStream.close();
}
catch(IOException e){
    System.out.println("Problem with file output");
}
```

### Question 1b

```java
try{
    Scanner inputStream = new Scanner(new FileInputStream("data.txt"));
    int [] array = new int [10];
    int big = -1;
    for(int i = 0; i<10; i++){
        array[i] = inputStream.nextInt();
        if (array[i]>big){
            big = array[i];
        }
        System.out.println(array[i]);
    }
    System.out.println("Largest number: "+ big);
    inputStream.close();
}
catch(FileNotFoundException e){
    System.out.println("File not found");
}
```

### Question 1c

```java
Random generator =new Random();
try{
    ObjectOutputStream outputStream = new ObjectOutputStream (new FileOutputStream("number.dat"));
    for(int i = 0; i<10; i++){
        outputStream.writeInt(generator.nextint(1001));
    }
    outputStream.close();
}
catch(IOException e){
    System.out.println("Problem with file output");
}
```

### Question 1d

```java
double sum = 0;
double average = 0;
try{
    ObjectInputStream inputStream = new ObjectInputStream(new FileInputStream("number.dat"));
    try{
        while(true){
            int number = inputStream.readInt();
            sum = (double)number + sum;
            System.out.println(number);
        }
    }
    catch(EOFException e){

    }
    inputStream.close();
}
catch(FileNotFoundException e){
    System.out.println("File not found");
}
catch(IOException e){
    System.out.println("Problem with file input");
}
average = sum/10;
System.out.println("Average is: " + average);
```

### Question 2a

Change the \ to /

### Question 2b

Change FileNotFoundException to IOException

### Question 2c

Change .dat to .txt because it cannot read binary, can only read text

### Question 2d

Change o.print('a'); to o.writeChar('a');

### Question 3

```java
import java.io.PrintWriter;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.Scanner;
import java.io.FileInputStream;
import java.io.FileNotFoundException;

Scanner input = new Scanner("System.in");
System.out.print("Enter sentence: ");
String user = input.nextLine();
try{
    PrintWriter output = new PrintWriter (new FileOutputStream("data.txt"));
    for(int i = 0; i<user.length(); i++){
        int n = user.charAt(i);
        outputStream.println(n+" ");
        //supposedly print (int int int) <---- like this
    }
    outputStream.close();
}
catch(IOException e){
    System.out.println("Problem with file output");
}

try{
    Scanner inputStream = new Scanner(new FileInputStream("data.txt"));
    while(inputStream.hasNextLine()){
        char ans = inputStream.nextInt();
        System.out.print(ans);
    }
    inputStream.close();
}
catch(FileNotFoundException e){
    System.out.println("File not found");
}
```