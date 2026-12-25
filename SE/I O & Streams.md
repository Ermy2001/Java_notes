## I/O

```java
// Console Input (Scanner) — common in IDEs
Scanner sc = new Scanner(System.in);
String s = sc.nextLine();

// Alt Console Input (System.console) — may return null in IDE
System.console().readLine("Prompt");

// File Input
Scanner sc = new Scanner(new File("fileName"));
```

