# Tutorial 06 — Answers

### Question 1a

```java
public static int method1 (int a, int b, int c){
    int ans = 0;
    if(a>b && a>c){
        ans = a;
    }
    else if(b>c && b>a){
        ans = b;
    }
    else{
        ans = c;
    }
    return ans;
}
```

### Question 1b

```java
public static boolean isSquare(int a){
    double rootOfNum = (double)a;
    rootOfNum = Math.sqrt(rootOfNum);
    rootOfNum = rootOfNum*10;
    double ans = rootOfNum%10;
    boolean answer = false;
    if(ans>0){
        answer = false;
    }
    else{
        answer = true;
    }
    return answer;
}
```

### Question 1c

```java
public static int combination(int n, int k){
    int ans = 0, facN = 1, facK = 1, facAll = 1;
    for(int i = 1; i <= n; i++){
        facN = facN * i;
    }
    for(int i = 1; i <= k; i++){
        facK = facK * i;
    }
    for(int i = 1; i <= (n-k); i++){
        facAll = facAll * i;
    }
    ans = facN / (facK * facAll);
    return ans;
}
```

### Question 1d

```java
public static boolean penta(int user){
    double num = (double)user;
    double num2 = 1, calc = 0;
    boolean indicator = true, ans = false;
    while(indicator){
        calc = num2*(num2*3-1)/2;
        if (calc == num){
            indicator = false;
            ans = true;
        }
        else if(calc > num){
            indicator = false;
        }
    }
    return ans;
}
```

### Question 1e

```java
public static void numbers(String user){
    int letter = 0, number = 0;
    for(int i=0; i<user.length(); i++){
        if(user.charAt(i)>='A' && <='Z'){
            letter++;
        }
        else if(user.charAt(i)>='a' && user.charAt(i)<='z'){
            letter++;
        }
        else if(user.charAt(i)>='0' && user.charAt(i)<='9'){
            number++;
        }
        System.out.println("Number of letters: "+letter);
        System.out.println("Number of numbers: "+number);
    }
}
```

### Question 1f

```java
public static void tenRandom(int user){
    Random dice = new Random();
    for(int i = 0; i<10; i++){
        int num = dice.nextInt(user+100);
        System.out.println(num);
    }
}
```

### Question 1g

```java
public static void circle(int rad){
    double radius = (double) rad,  area = 0, circum = 0;
    area = Math.PI * Math.pow(radius,2);
    circum = Math.PI * 2 * radius;
    System.out.printf("The area is %.2f%n",area);
    System.out.printf("The circumference is %.2f%n",circum);
}
```

### Question 1h

```java
public static int twice(){
    Random dice = new Random();
    int Ans = 0;
    int [] array = new int[11];
    boolean indicator = true;
    for(int i = 0;i<array.length; i++){
        array[i] = 0;
        //make sure no element in array is void
    }
    while (indicator){
        Ans = dice.nextInt(11);
        array[Ans] = array[Ans+1];
        if (array[Ans] > 1){
            indicator = false;
        }
    }
    return Ans;
}
```

### Question 2

```java
public static void arrange(int a, int b, int c){
    int [] array = {a,b,c};
    for(int pass = 1; pass<array.length; pass++){
        for(int i = 0; i<array.length; i++){
            if(array[i]>array[i+1]){
                int hold = array[i];
                array[i] = array[i+1];
                array[i+1] = hold;
            }
        }
    }
    for(int i = 2; i >= 0; i++){
        System.out.print(array[i]+" ");
    }
}
```