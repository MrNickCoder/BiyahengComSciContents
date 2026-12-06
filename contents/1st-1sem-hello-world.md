---
title: Hello, World! Learning to Code in Java with CC101
slug: 1st-1sem-hello-world
milestone: 1st-year
date: 2023-10-15
summary: Taking first steps into computer programming, problem-solving logic, and writing Java code.
subjects:
  - CC101
tags:
  - Computer Programming
  - Java
coverImage: /images/java.jpg
---

![Java Programming Language](/images/java.jpg)

Every developer remembers their very first programming class. For me, **CC101 (Computer Programming)** was where abstract ideas about computers started turning into actual instructions I could write, compile, and run. Guided by our professor, this course introduced me to the fundamentals of computer programming and the **Java** language.

### Learning How to Think Like a Programmer
Before worrying about complex syntax, CC101 focused on how to break down a problem step by step:

* **Program Structure:** Understanding classes, methods, and the `main` entry point where execution begins.
* **Data & Variables:** Working with primitive types (`int`, `double`, `boolean`, `char`) and `String` values to store and manipulate information.
* **Control Flow:** Using conditionals (`if-else`, `switch`) and loops (`for`, `while`, `do-while`) to make decisions and repeat tasks cleanly.
* **Input & Output:** Reading user input and printing clear feedback to the console.

```java
import java.util.Scanner;

public class FindMinMax {
	public static void main(String[] args) {
		Scanner scan = new Scanner(System.in);
		System.out.println("Enter the number of elements: ");
		int count = scan.nextInt();
		
		int[] list = new int[count];
		
		System.out.println("Enter the elements: ");
		for (int i = 0; i < count; i++) {
			list[i] = scan.nextInt();
		}
		
		int[] MinMax = GetMinMax(list);
		System.out.println("Min: " + MinMax[0]);
		System.out.println("Max: " + MinMax[1]);
	}
	
	public static int[] GetMinMax(int[] list) {
		int min = list[0];
		int max = list[0];
		
		for (int num : list) {
			if (num < min) { min = num; }
			if (num > max) { max = num; }
		}
		
		return new int[] { min, max };
	}
}
```

### First Encounters with Java and Debugging
Java's strict structure and compiler error messages felt intimidating at first—a missing semicolon or mismatched brace could stop everything. Over time, though, those compiler errors became helpful guardrails that trained me to read code carefully, trace variable states, and fix bugs methodically rather than guessing.

### Why CC101 Still Matters
Looking back from later years of computer science, CC101 laid the groundwork for everything that followed. Learning how to write clean logic, debug patiently, and translate requirements into working code gave me the confidence to tackle bigger projects and pick up new languages and frameworks down the road.