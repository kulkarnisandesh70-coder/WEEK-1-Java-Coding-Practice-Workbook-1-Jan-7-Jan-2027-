# WEEK 1 — Java Coding Practice Workbook (1 Jan – 7 Jan 2027)

> **Linked Study Plan:** [WEEK_1_SPARK_6.0_STUDY_PLAN.md](WEEK_1_SPARK_6.0_STUDY_PLAN.md)
> **Daily Coding Time:** **रोज 1 तास (60 मिनिटे)** — आधी lecture मधले demos (~20 min), नंतर खालील स्पष्ट questions (~40 min).
> **Format:** प्रत्येक प्रश्नासाठी स्पष्ट **Task + Input + Expected Output + Test/Edge Case** दिले आहे, म्हणजे गोंधळ न होता लगेच code करता येईल!

---

## ⚙️ Basic Setup Rules (दररोज लक्षात ठेवा)
- प्रत्येक प्रश्नासाठी **1 वेगळी `.java` file** बनवा.
- **File Name** आणि **Class Name** exact same आणि **PascalCase** ठेवा (उदा. `HelloSpark.java` → `public class HelloSpark`).
- कधीही `class main`, `class string`, किंवा `class String` नाव देऊ नका.
- Compile आणि Run करायचे command:
  ```powershell
  javac week1\day1\HelloSpark.java
  java -cp week1\day1 HelloSpark
  ```

---

## 📅 Day 1 — Friday, 1 Jan 2027
**Section:** `Getting Started with Java` (`[001]` + `[002]`) | **Folder:** `week1/day1/`

*(आधी `[002]` मधले सर्व demos type व run करा. नंतर खालील 6 प्रश्न solve करा.)*

### Q1. `HelloSpark.java`
- **Task:** Screen वर 3 वेगळ्या ओळींमध्ये तुझे नाव, college year/branch, आणि learning goal print करा.
- **Expected Output (उदाहरण):**
  ```text
  Name: Rahul
  Course: 3rd Year Engineering
  Goal: Spark 6.0 Java Full Stack + AI
  ```

### Q2. `PrintVsPrintln.java`
- **Task:** `System.out.print()`, `System.out.println()`, `\n` (new line), आणि `\t` (tab space) वापरून एक clean 3-column, 4-row mini table print करा.
- **Expected Output:**
  ```text
  Day     Topic               Time
  Day 1   Getting Started     3 hrs
  Day 2   Intro to Java       3 hrs
  Day 3   Sunday Test         3 hrs
  ```

### Q3. `CommentsDemo.java`
- **Task:** एका program मध्ये तिन्ही प्रकारचे Java comments वापरा आणि नंतर एक message print करा:
  1. Single-line comment (`// ...`)
  2. Multi-line comment (`/* ... */`)
  3. Javadoc comment (`/** ... */`)
- **Expected Output:**
  ```text
  Comments are ignored by the compiler!
  ```
- **Check:** Comments मुळे program च्या output मध्ये काहीच print होऊ नये.

### Q4. `CommandLineArgsDemo.java`
- **Task:** Program run करताना command line मधून **2 words** घ्या (`String[] args` मधून: `args[0]` आणि `args[1]`) आणि ते वाक्य बनवून print करा.
- **Test Case 1 (Normal):**
  - Run: `java -cp week1\day1 CommandLineArgsDemo Java Rocks`
  - Output: `First: Java, Second: Rocks`
- **Test Case 2 (Edge Case — args दिलेच नाहीत किंवा फक्त 1 दिला):**
  - Run: `java -cp week1\day1 CommandLineArgsDemo`
  - Output: `Please pass 2 words. Usage: java CommandLineArgsDemo <word1> <word2>`
- **Rule:** Program crash होता कामा नये (`ArrayIndexOutOfBoundsException` येऊ नये!).

### Q5. `JavaVersionInfo.java`
- **Task:** `System.getProperty(...)` वापरून तुझ्या computer वरचा Java version, OS name, आणि user home folder print करा.
- **Hint:** `"java.version"`, `"os.name"`, `"user.home"` हे keys वापरा.
- **Expected Output (उदाहरण):**
  ```text
  Java Version: 21.0.x
  OS Name: Windows 11
  User Home: C:\Users\lenovo
  ```

### Q6. `SimpleMenuPrint.java`
- **Task:** एका simple calculator app चा फक्त menu screen वर print करा (user input घ्यायची गरज नाही).
- **Expected Output:**
  ```text
  ===== SIMPLE CALCULATOR =====
  1. Addition
  2. Subtraction
  3. Multiplication
  4. Division
  0. Exit
  =============================
  ```

---

## 📅 Day 2 — Saturday, 2 Jan 2027
**Section:** `Introduction to Java` (`[003]` Part 1: `0:00–1:30`) | **Folder:** `week1/day2/`

*(आधी `[003]` Part 1 मधले सर्व demos run करा. नंतर खालील 8 प्रश्न solve करा.)*

### Q1. `CompileToOutDir.java`
- **Task:** एक साधा program लिहा जो `"Compiled into out folder!"` print करतो.
- **Special Command Test:**
  1. `javac -d week1\day2\out week1\day2\CompileToOutDir.java`
  2. `java -cp week1\day2\out CompileToOutDir`
- **Check:** `week1\day2\out\` मध्ये `CompileToOutDir.class` file तयार झाली आहे का ते डोळ्याने बघा.

### Q2. `MultipleClassesOneFile.java`
- **Task:** एकाच file `MultipleClassesOneFile.java` मध्ये 2 classes लिहा:
  - `public class MultipleClassesOneFile` (ज्यामध्ये `main` असेल)
  - `class Helper` (non-public, ज्यामध्ये `static void sayHi()` असेल)
  - `main` मधून `Helper.sayHi()` call करा.
- **Expected Output:** `Hi from Helper class!`
- **Question (comment मध्ये उत्तर लिहा):** Compile केल्यावर folder मध्ये किती `.class` files तयार झाल्या? त्यांची नावे काय?

### Q3. `MainSignatureTest.java`
- **Task:** `main` ची method पुढील दोन्ही पद्धतीने लिहून compile व run होते का test करा:
  1. `static public void main(String args[])`
  2. `public static void main(String... args)`
- **Expected Output:** `Valid main signature works!`

### Q4. `BreakAndFixSemicolon.java`
- **Task:**
  1. आधी `System.out.println("Hello")` च्या शेवटी मुद्दाम `;` देऊ नका आणि compile करा.
  2. Terminal मध्ये आलेला exact error message code मध्ये comment म्हणून लिहा.
  3. नंतर `;` लावून program fix करा आणि run करा.
- **Expected Output:** `Hello`

### Q5. `RightName.java`
- **Task:**
  1. आधी `RightName.java` file मध्ये `public class WrongName` लिहा आणि compile करा.
  2. आलेला exact error message comment मध्ये लिहा.
  3. नंतर class चे नाव `public class RightName` करून fix करा व run करा.
- **Expected Output:** `File name and public class name match!`

### Q6. `BreakAndFixStaticMain.java`
- **Task:**
  1. `public void main(String[] args)` असे `static` काढून लिहा.
  2. आधी compile होते का बघा → मग run करून बघा → आलेला exact runtime error comment मध्ये लिहा.
  3. नंतर `static` परत टाकून fix करा.
- **Expected Output:** `Static main is required for JVM entry!`

### Q7. `EscapeSequencesLab.java`
- **Task:** फक्त **एकाच `System.out.println(...)`** ने खालील exact output print करा:
- **Expected Output:**
  ```text
  She said, "Java is easy!"
  Path: C:\Java\Week1\Day2
  Item	Price
  Book	250
  ```
- **Hint:** `\"`, `\\`, `\n`, `\t` वापरा.

### Q8. `AsciiBanner.java`
- **Task:** फक्त `System.out.println(...)` वापरून `*` symbol ने `JAVA` हा शब्द मोठ्या आकारात print करा.
- **Expected Output (उदाहरण):**
  ```text
      *    *    *   *    *
      *   * *   *   *   * *
  *   *  *****   * *   *****
   ***  *     *   *   *     *
  ```

---

## 📅 Day 3 — Sunday, 3 Jan 2027 (ACTUAL SUNDAY — 60-Min Closed-Book Test!)
**Folder:** `week1/sunday-test/` | **Strict Timer:** **60 मिनिटे** *(No notes, no video!)*

### Part A — Concept Recall (15 min) — `ConceptAnswers.md` मध्ये लिहा
- **T1:** `JDK`, `JRE`, आणि `JVM` म्हणजे काय? प्रत्येकाचे 1 काम लिहा.
- **T2:** `Hello.java` file पासून screen वर output दिसेपर्यंतचे exact steps क्रमाने लिहा.
- **T3:** `public static void main(String[] args)` मधल्या प्रत्येक शब्दाचा (`public`, `static`, `void`, `main`, `String[] args`) सोप्या भाषेत अर्थ लिहा.
- **T4:** Java मध्ये class ला `String` किंवा `main` हे नाव का देऊ नये?

### Part B — Coding Test (35 min) — न बघता लिहा, compile व run करा
- **T5 (`TestGreeting.java`):** Command line (`args[]`) मधून `name` आणि `city` घ्या.
  - Input: `java -cp week1\sunday-test TestGreeting Priya Pune` → Output: `Hello Priya, welcome to Pune!`
  - Input: *(args दिलेच नाहीत)* → Output: `Usage: java TestGreeting <name> <city>` (crash होऊ नये!).
- **T6 (`TestStudentCard.java`):** Hardcoded variables (`name`, `rollNo`, `branch`, `cgpa`) वापरून formatted card print करा (`cgpa` ला `2` decimal places: उदा. `8.45`).
- **T7 (`TestAverageFix.java`):** दोन integers `a = 5` आणि `b = 2` घ्या आणि त्यांची **बरोबर decimal average `3.5`** print करा (`3` किंवा `3.0` आल्यास चुकीचे!).
- **T8 (`TestTwoMethodApp.java`):** `main` सोडून आणखी 2 static methods बनवा: `printHeader()` आणि `printFooter()`. `main` मधून आधी header, मग `"Main Body Running..."`, मग footer print करा.
- **T9 (`TestFromLecture.java`):** `[002]` किंवा `[003]` Part 1 मधील कोणताही **1 आवडता demo** video/notes न बघता शून्यातून लिहून run करा.

### Part C — Bug-Fix Test (10 min) — आधी चूक शोधा, मग fix करा!
प्रत्येक snippet ला एका वेगळ्या file मध्ये fix करून run करा:
- **DBG1 (`DebugOne.java`):**
  ```java
  class string {
      public static void main() {
          System.out.println("Hi")
      }
  }
  ```
  *(Hint: 4 चुका आहेत — class name, filename match, `String[] args`, semicolon!)*
- **DBG2 (`DebugTwo.java`):**
  ```java
  public class DebugTwo {
      public static void main(String[] args) {
          int sum = 5, n = 2;
          double avg = double sum / n;
          System.out.println(avg);
      }
  }
  ```
  *(Expected Output: `2.5`)*
- **DBG3 (`DebugThree.java`):**
  ```java
  public class DebugThree {
      public void main(String[] args) {
          System.out.println("Run!");
      }
  }
  ```
  *(आधी सांगा: हा compile error आहे की runtime error? मग fix करा!)*

> **Sunday Score:** Part A: `___/4` • Part B: `___/5` • Part C: `___/3` • Time: `___/60 min`

---

## 📅 Day 4 — Monday, 4 Jan 2027
**Section:** `Introduction to Java` (`[003]` Part 2: `1:30–3:00`) | **Folder:** `week1/day4/`

*(आधी `[003]` Part 2 मधले सर्व demos run करा. नंतर खालील 10 प्रश्न solve करा.)*

### Q1. `ScannerIntro.java`
- **Task:** `Scanner` वापरून user कडून **full name** (spaces सहित), **age** (`int`), आणि **percentage** (`double`) घ्या आणि clean summary print करा.
- **Input:** `Rohan Patil`, `20`, `82.5`
- **Output:** `Name: Rohan Patil | Age: 20 | Percentage: 82.50%`

### Q2. `NextIntNextLineTrap.java`
- **Task:**
  1. आधी `int roll = sc.nextInt();` नंतर लगेच `String name = sc.nextLine();` घ्या आणि `name` का empty येते ते बघा!
  2. नंतर `sc.nextInt();` नंतर एक extra `sc.nextLine();` टाकून problem fix करा.
- **Input:** Roll: `101`, Name: `Sneha Kulkarni`
- **Output:** `Roll: 101, Name: Sneha Kulkarni`

### Q3. `PrintfFormatting.java`
- **Task:** `System.out.printf()` वापरून खालील exact alignment असलेला product table print करा (`%-10s`, `%5d`, `%8.2f` वापरा):
- **Expected Output:**
  ```text
  Item         Qty     Price
  Pen            5     10.50
  Notebook       2     65.00
  Bag            1    799.99
  ```

### Q4. `ArgsSum.java`
- **Task:** Command line मधून 2 integers घ्या (`Integer.parseInt(args[0])`, `args[1]`) आणि त्यांची sum print करा.
- **Test 1:** `java ArgsSum 12 8` → `Sum = 20`
- **Test 2 (Negative):** `java ArgsSum -5 3` → `Sum = -2`
- **Test 3 (Error Case — कमी args):** `java ArgsSum 5` → `Usage: java ArgsSum <num1> <num2>`
- **Test 4 (Error Case — text दिला):** `java ArgsSum abc 5` → `Please enter valid integers only!` *(Hint: `try-catch (NumberFormatException e)` वापरा किंवा note करून ठेवा.)*

### Q5. `SwapWithTemp.java`
- **Task:** 2 integers input घ्या (`a`, `b`), `temp` variable वापरून त्यांची value swap करा.
- **Input:** `a = 10, b = 25`
- **Output:**
  ```text
  Before: a = 10, b = 25
  After:  a = 25, b = 10
  ```

### Q6. `SwapWithoutTemp.java`
- **Task:** `temp` न वापरता 2 integers swap करा — 2 वेगळ्या methods लिहा:
  1. Arithmetic (`a = a + b; b = a - b; a = a - b;`)
  2. Bitwise XOR (`a = a ^ b; b = a ^ b; a = a ^ b;`)
- **Edge Case Test:** `a = 2000000000, b = 1000000000` देऊन दोन्ही methods check करा — कोणती method safe आहे ते comment मध्ये लिहा!

### Q7. `SimpleInterest.java`
- **Task:** User कडून Principal `P`, Rate `R`, आणि Time `T` (`double`) घ्या. Formula: `SI = (P * R * T) / 100`.
- **Input:** `P = 10000, R = 7.5, T = 2` → **Output:** `Simple Interest = 1500.00`
- **Edge Case:** जर `P < 0` किंवा `R < 0` किंवा `T < 0` असेल तर print करा: `Invalid input: values cannot be negative!`

### Q8. `RectangleMetrics.java`
- **Task:** Length `L` आणि Breadth `B` (`double`) घ्या. Area (`L * B`) आणि Perimeter (`2 * (L + B)`) print करा.
- **Input:** `L = 5, B = 3` → **Output:** `Area = 15.00, Perimeter = 16.00`
- **Edge Case:** जर `L <= 0` किंवा `B <= 0` असेल तर print करा: `Invalid dimensions!`

### Q9. `CircleMetrics.java`
- **Task:** Radius `r` (`double`) घ्या आणि `Math.PI` वापरून Area (`πr²`) व Circumference (`2πr`) 3 decimal places मध्ये (`%.3f`) print करा.
- **Input:** `r = 7` → **Output:** `Area = 153.938, Circumference = 43.982`
- **Edge Case:** `r < 0` असल्यास `"Radius cannot be negative!"` print करा.

### Q10. `CloseScannerDemo.java`
- **Task:** User कडून 2 numbers घ्या, त्यांची sum, difference आणि product print करा, आणि शेवटी `sc.close();` call करा.
- **Input:** `8`, `3`
- **Output:** `Sum = 11, Difference = 5, Product = 24`

---

## 📅 Day 5 — Tuesday, 5 Jan 2027
**Sections:** `[003]` Finish + `language fundamentals` (`[004]` Part 1: `0:00–0:59:02`) | **Folder:** `week1/day5/`

*(आधी `[003]` Part 3 व `[004]` Part 1 मधले demos run करा. नंतर खालील 12 प्रश्न solve करा.)*

### Q1. `AllPrimitivesBounds.java`
- **Task:** Java मधील सर्व numeric primitives (`byte`, `short`, `int`, `long`, `float`, `double`, `char`) चे min आणि max values wrapper constants वापरून print करा.
- **Expected Output (उदाहरण):**
  ```text
  byte:  -128 to 127
  short: -32768 to 32767
  int:   -2147483648 to 2147483647
  ...
  ```

### Q2. `LiteralsDemo.java`
- **Task:** खालील सर्व literals वेगवेगळ्या variables मध्ये store करून print करा:
  - Decimal: `42`
  - Binary: `0b101010`
  - Octal: `052`
  - Hexadecimal: `0x2A`
  - Long with underscores: `100_000_000_000L`
  - Float: `3.14f`
  - Double: `3.14`
- **Check:** पहिले चारही outputs **`42`** येतात का?

### Q3. `WideningCasting.java`
- **Task:** एक `byte b = 10;` घ्या आणि त्याची value हळूहळू `short → int → long → float → double` मध्ये assign करा (कोणताही manual cast न लावता!) आणि सर्व print करा.
- **Expected Output:** `10, 10, 10, 10.0, 10.0`

### Q4. `NarrowingCasting.java`
- **Task:**
  1. `double d = 9.78;` ला `(int)` मध्ये cast करून print करा (`9` का येते?).
  2. `int x = 130;` ला `(byte)` मध्ये cast करून print करा (`-126` का येते?).
- **Comment Task:** दोन्ही answers एका ओळीत समजावून लिहा.

### Q5. `BytePromotionTrap.java`
- **Task:**
  1. आधी `byte a = 100, b = 50; byte c = a + b;` लिहा → compiler error वाचा!
  2. नंतर `byte c = (byte) (a + b);` करून run करा आणि output `-106` का आला ते comment मध्ये लिहा.

### Q6. `IntOverflowFix.java`
- **Task:** `int max = Integer.MAX_VALUE;` घ्या.
  1. `int wrong = max + 1;` print करा (negative number का आला बघा!).
  2. `long right = (long) max + 1;` करून बरोबर उत्तर `2147483648` print करा.

### Q7. `ExactAverage.java`
- **Task:** User कडून 5 integers घ्या (`int` array किंवा 5 variables). त्यांची `long sum` आणि exact `double avg` काढा.
- **Test Case:** Input: `1 2 2 0 0` → **Expected Output:** `Sum = 5, Average = 1.00`
- **Test Case 2:** Input: `1 2 2 1 1` → **Expected Output:** `Sum = 7, Average = 1.40` *(अर्थात `1.00` आलं तर bug आहे!)*

### Q8. `CharAsciiCodes.java`
- **Task:** `'A'`, `'Z'`, `'a'`, `'z'`, `'0'`, `'9'`, आणि `' '` (space) चे integer ASCII codes print करा.
- **Expected Output (उदाहरण):** `'A' -> 65`, `'Z' -> 90`, `'a' -> 97`, `'z' -> 122`, `'0' -> 48`, `'9' -> 57`, `' ' -> 32`.

### Q9. `CharDigitToInt.java`
- **Task:** User कडून एक single character घ्या. जर तो digit (`'0'` ते `'9'`) असेल तर `ch - '0'` वापरून त्याला `int` मध्ये convert करा (आणि त्याच्याशी `+ 10` करून दाखवा!).
- **Test 1:** Input `'7'` → Output: `Digit value = 7, After +10 = 17`
- **Test 2 (Edge Case):** Input `'a'` → Output: `Not a digit!`

### Q10. `LowerToUpperManual.java`
- **Task:** Built-in `Character.toUpperCase()` **न वापरता** एक lowercase character (`'a'` ते `'z'`) ला uppercase मध्ये convert करा (`(char)(ch - 32)` किंवा `(char)(ch - 'a' + 'A')`).
- **Test 1:** `'a'` → `'A'` *(boundary check!)*
- **Test 2:** `'z'` → `'Z'` *(boundary check!)*
- **Test 3:** `'G'` किंवा `'5'` → `"Already not a lowercase letter!"`

### Q11. `TempConverter.java`
- **Task:** Celsius `c` (`double`) घ्या. Fahrenheit (`c * 9 / 5 + 32`) आणि Kelvin (`c + 273.15`) 2 decimal मध्ये print करा.
- **Test 1:** `0` → `Fahrenheit = 32.00, Kelvin = 273.15`
- **Test 2 (Edge Case):** `-300` → `Invalid: Temperature cannot be below -273.15 C!`

### Q12. `FloatPrecisionDemo.java`
- **Task:** `double x = 0.1 + 0.2;` आणि `double y = 0.3;` घ्या.
  1. `x == y` print करा (surprise: `false` येईल!) आणि `x` ची exact value print करा.
  2. नंतर `Math.abs(x - y) < 1e-9` ने बरोबर comparison करून `true` दाखवा.

---

## 📅 Day 6 — Wednesday, 6 Jan 2027
**Section:** `language fundamentals` (`[004]` Part 2: `0:59–2:29`) | **Folder:** `week1/day6/`

*(आधी `[004]` Part 2 मधले demos run करा. नंतर खालील 12 प्रश्न solve करा.)*

### Q1. `ShortCircuitProof.java`
- **Task:** एक static method `static boolean check(String label, boolean result)` बनवा जी `label` print करून `result` return करते.
  - `if (check("Left", false) && check("Right", true))` run करा — `"Right"` print होते का?
  - मग `if (check("Left", false) & check("Right", true))` run करा — `"Right"` print होते का?
- **Comment Task:** `&&` आणि `&` मधला फरक 2 ओळीत लिहा.

### Q2. `PrePostIncrement.java`
- **Task:** `int x = 5;` मानून खालील 3 expressions चे output **आधी कागदावर predict करा**, नंतर run करून check करा (प्रत्येक expression आधी `x = 5` reset करा!):
  1. `int r1 = ++x + x++;`
  2. `int r2 = x++ + ++x;`
  3. `int r3 = --x + x--;`
- **Output:** `Predicted` आणि `Actual` दोन्ही print करा.

### Q3. `EvenOddAndSign.java`
- **Task:** एक integer `n` input घ्या आणि त्याचा Sign (`Positive` / `Negative` / `Zero`) **आणि** Parity (`Even` / `Odd`) print करा.
- **Test 1:** `4` → `Positive Even`
- **Test 2:** `-4` → `Negative Even`
- **Test 3:** `-7` → `Negative Odd`
- **Test 4:** `0` → `Zero Even`

### Q4. `MaxOfThree.java`
- **Task:** 3 integers `a, b, c` घ्या आणि सर्वात मोठा number print करा.
- **Test 1:** `5, 5, 2` → `Max = 5`
- **Test 2 (All Negative):** `-9, -2, -5` → `Max = -2`

### Q5. `LeapYearChecker.java`
- **Task:** Year `y` घ्या आणि Leap Year आहे की नाही (`true`/`false`) ते print करा.
- **Rule:** `(y % 400 == 0) || (y % 4 == 0 && y % 100 != 0)`
- **Must Pass All 4:** `1900` → `Not Leap` | `2000` → `Leap` | `2024` → `Leap` | `2027` → `Not Leap`

### Q6. `GradeClassifier.java`
- **Task:** Marks (`int`, `0..100`) घ्या आणि Grade print करा:
  - `90–100`: `A+` | `80–89`: `A` | `70–79`: `B` | `60–69`: `C` | `35–59`: `D` | `0–34`: `F`
- **Edge Case:** `-5` किंवा `105` → `Invalid marks!`

### Q7. `CharClassifier.java`
- **Task:** एक single character `ch` घ्या आणि तो काय आहे ते print करा: `Uppercase Letter`, `Lowercase Letter`, `Digit`, `Whitespace`, किंवा `Special Character`.
- **Must Test Boundaries:** `'A'`, `'Z'`, `'a'`, `'z'`, `'0'`, `'9'`, `' '`, `'@'`! *(Inclusive `>=` व `<=` वापरा!)*

### Q8. `VowelConsonant.java`
- **Task:** एक single character घ्या.
  - Letter नसेल (उदा. `'5'`, `'#'`) → `Not a letter`
  - Vowel असेल (`a, e, i, o, u` किंवा `A, E, I, O, U`) → `Vowel`
  - इतर letter असेल → `Consonant`

### Q9. `TriangleClassifier.java`
- **Task:** Triangle च्या 3 sides `a, b, c` (`int`) घ्या.
  - आधी validity check करा: सर्व sides `> 0` AND `a + b > c && b + c > a && a + c > b`.
  - Valid असेल तर: `Equilateral` (सर्व समान), `Isosceles` (कोणत्याही 2 समान), किंवा `Scalene` (सर्व वेगळ्या).
- **Test Cases:**
  - `0, 0, 0` → `Invalid Triangle`
  - `1, 2, 3` → `Invalid Triangle`
  - `-1, 2, 2` → `Invalid Triangle`
  - `3, 3, 3` → `Equilateral`
  - `3, 4, 5` → `Scalene`

### Q10. `ElectricityBill.java`
- **Task:** Consumed units (`int`) घ्या आणि खालील slabs ने bill calculate करा:
  - पहिले `100` units: `₹2 / unit`
  - पुढचे `100` units (`101–200`): `₹4 / unit`
  - `200` च्या वरचे units: `₹6 / unit`
- **Test Case:** `250` units → `(100×2) + (100×4) + (50×6)` = **`₹900`**
- **Edge Case:** `units < 0` → `Invalid units!`

### Q11. `SwitchCalculator.java`
- **Task:** दोन numbers (`double a, b`) आणि operator (`char op`: `+`, `-`, `*`, `/`, `%`) घ्या आणि `switch` वापरून उत्तर print करा.
- **Test 1:** `10`, `4`, `/` → `Result = 2.50`
- **Test 2 (Edge Case):** `10`, `0`, `/` किंवा `%` → `Error: Cannot divide or modulo by zero!`
- **Test 3 (Edge Case):** `10`, `4`, `?` → `Invalid operator!`

### Q12. `TernaryOperatorLab.java`
- **Task:** `if-else` **न वापरता**, फक्त ternary operator (`condition ? a : b`) वापरून खालील 3 गोष्टी print करा:
  1. `abs` (absolute value) of `n = -15` → `15`
  2. `min` of `a = 8, b = 12` → `8`
  3. `marks = 42` साठी `"Pass"` (if `>= 35`) किंवा `"Fail"` → `"Pass"`

---

## 📅 Day 7 — Thursday, 7 Jan 2027
**Sections:** `[004]` Finish + `[005]` Part 1 (`0:00:00–0:37:10`) | **Folder:** `week1/day7/`

*(आधी `[004]` Part 3 व `[005]` Part 1 demos run करा. नंतर Block A + Block B solve करा — किमान 5 प्रश्न **closed-book**!)*

### Block A — Loops & Number Practice

#### Q1. `SumNaturalNumbers.java`
- **Task:** `N` (`int`) घ्या आणि `1 + 2 + ... + N` ची sum 2 प्रकारे काढा: (a) `for` loop वापरून (`long`), (b) formula `n * (n + 1L) / 2` वापरून.
- **Test Cases:** `N = 0` → `0` | `N = 1` → `1` | `N = 100000` → `5000050000` (दोन्ही outputs exact match झाले पाहिजेत!).

#### Q2. `FactorialLong.java`
- **Task:** `N` घ्या आणि `N!` (`long`) काढा.
- **Test Cases:** `0!` → `1` | `5!` → `120` | `20!` → `2432902008176640000`
- **Edge Case:** `N < 0` → `Invalid input` | `N > 20` → `Warning: overflows signed long!`

#### Q3. `CountDigits.java`
- **Task:** Integer `n` मध्ये किती digits आहेत ते count करा (`String.valueOf()` न वापरता loop ने!).
- **Must Pass All:** `0` → `1` | `7` → `1` | `12345` → `5` | `-456` → `3` | `-2147483648` (`Integer.MIN_VALUE`) → `10` *(Hint: `long num = Math.abs((long) n);` वापरा!)*.

#### Q4. `ReverseNumber.java`
- **Task:** Integer `n` ला mathematically उलटे करा (`rev = rev * 10 + rem`).
- **Test Cases:** `123` → `321` | `1200` → `21` | `-456` → `-654` | `0` → `0`

#### Q5. `PalindromeNumber.java`
- **Task:** Number palindrome आहे का (`true` / `false`) ते चेक करा.
- **Test Cases:** `121` → `true` | `123` → `false` | `0` → `true` | `-121` → `false`

#### Q6. `PrimeChecker.java`
- **Task:** Number prime आहे का ते **`O(sqrt(n))`** loop ने चेक करा (`i * i <= n`).
- **Must Pass All:** `-5` → `false` | `0` → `false` | `1` → `false` | `2` → `true` | `3` → `true` | `4` → `false` | `97` → `true` | `100` → `false`.

#### Q7. `FibonacciLong.java`
- **Task:** पहिले `N` Fibonacci terms print करा (`0, 1, 1, 2, 3, 5, ...`), `long` वापरून.
- **Test Cases:** `N = 0` → *(nothing / message)* | `N = 1` → `0` | `N = 2` → `0 1` | `N = 5` → `0 1 1 2 3` | `N = 50` → *(check no negative overflow!)*.

#### Q8. `StarPatternsBasic.java`
- **Task:** `N = 4` साठी दोन्ही patterns print करा:
  - Right Triangle:
    ```text
    *
    **
    ***
    ****
    ```
  - Inverted Triangle:
    ```text
    ****
    ***
    **
    *
    ```

### Block B — Targeted Bug-Fix Drills *(तुझ्या जुन्या `my-solutions/` मधील exact चुकांवर!)*

#### Q9. `FixScopeBug.java`
- **Broken Idea:**
  ```java
  for (int i = 0; i < 5; i++) {
      int sum = 0;
      sum += i;
  }
  System.out.println(sum); // Error!
  ```
- **Task:** हा error का येतो ते पहा, मग `sum` योग्य scope मध्ये declare करून बरोबर उत्तर `10` print करा.

#### Q10. `FixStraySemicolon.java`
- **Broken Code:**
  ```java
  int x = 2;
  if (x > 10);
  System.out.println("Big number!");
  ```
- **Task:** `x = 2` असतानाही `"Big number!"` का print होते ते comment मध्ये लिहा, आणि `{}` लावून fix करा (आता काहीच print होऊ नये, `x = 15` साठी print व्हावे!).

#### Q11. `FixOffByOne.java`
- **Broken Code:** एका 5-element array `int[] nums = {10, 20, 30, 40, 50};` साठी `for (int i = 0; i <= nums.length; i++)` run करा.
- **Task:** येणारा `ArrayIndexOutOfBoundsException` बघा आणि `i < nums.length` ने fix करा.

#### Q12. `FixInclusiveChar.java`
- **Broken Condition:** `if (ch > 'a' && ch < 'z')`
- **Task:** `'a'` आणि `'z'` साठी हा code का fail होतो ते दाखवा, आणि `ch >= 'a' && ch <= 'z'` ने fix करा.

#### Q13. `FixAverageCast.java`
- **Broken Code:** `int sum = 7, count = 2; double avg = sum / count;` → output `3.0` (wrong!).
- **Task:** `(double) sum / count` ने fix करून exact `3.5` print करा.

#### Q14. `Week1NamingAudit.java`
- **Task:** `week1/` मधील तुझ्या सर्व `.java` files स्वतः check करा आणि confirm करा:
  - [ ] सर्व class names PascalCase आहेत (एकही `class main`, `class string`, `class String` नाही).
  - [ ] प्रत्येक file `javac` ने zero errors ने compile होते.
  - [ ] एकाही file मध्ये 20 प्रश्न comment-out करून ठेवलेले नाहीत.

---

## 📊 Week 1 Coding Practice Scoreboard

| Day | Date | Questions Done | Lecture Demos Done? | All Compiled? |
|---|---|---|:---:|:---:|
| **Day 1** | Fri, 1 Jan 2027 | `___ / 6` | `[ ]` | `[ ]` |
| **Day 2** | Sat, 2 Jan 2027 | `___ / 8` | `[ ]` | `[ ]` |
| **Day 3 (Sun Test)** | Sun, 3 Jan 2027 | `___ / 12` *(T1–T9 + DBG1–3)* | *(Revision Day)* | `[ ]` |
| **Day 4** | Mon, 4 Jan 2027 | `___ / 10` | `[ ]` | `[ ]` |
| **Day 5** | Tue, 5 Jan 2027 | `___ / 12` | `[ ]` | `[ ]` |
| **Day 6** | Wed, 6 Jan 2027 | `___ / 12` | `[ ]` | `[ ]` |
| **Day 7** | Thu, 7 Jan 2027 | `___ / 14` | `[ ]` | `[ ]` |
| **TOTAL** | **1 Jan – 7 Jan** | **`___ / 74`** *(62 daily drills + 12 Sun test tasks)* | — | — |
