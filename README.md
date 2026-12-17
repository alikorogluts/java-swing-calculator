# Java Swing Calculator

A desktop calculator for addition, subtraction, multiplication and division. [Main.java](Main.java) contains the Swing layout, button handlers and arithmetic logic.

## Run

Install a JDK with Swing support and use a graphical desktop. From the repository root, compile into a separate directory and launch the main class.

```sh
mkdir -p out
javac -encoding UTF-8 -d out Main.java
java -cp out Main
```

## Quick check

Enter `8`, select `*`, enter `3` and press `=`. The displayed result should be 24. Clear the display and try `7 / 2` to check decimal output.
