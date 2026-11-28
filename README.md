# 🌱 CampusBoot

CampusBoot shows that `@Component`, `@Value`, and `@GetMapping` aren't magic — they're just annotations that a framework reads at runtime using `java.lang.reflect`. This project implements four custom annotations and a small engine (an IoC container, a value injector, a validator, and a router) that together mimic what Spring Boot does under the hood.

**Author:** Mehejabin Jannat Mourin  **Student ID:** IT-24062  **Language:** Java 11+ (no external libraries)

🔗 [Click here to view the repository](#)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Annotations](#-annotations)
- [Project Structure](#-project-structure)
- [Full Source Code](#-full-source-code)
- [Running the Project](#-running-the-project)
- [Sample Output](#-sample-output)
- [Screenshot](#-screenshot)
- [Reflection Q&A](#-reflection-qa)
- [Author](#-author)

---

## 📌 Overview

Every real-world Spring project repeats the same boilerplate: creating objects by hand, reading config values, validating data, and wiring URLs to methods. Spring Boot hides all of this behind annotations like `@Component`, `@Value`, `@Min` / `@Max`, and `@GetMapping`.

CampusBoot re-implements that idea at a miniature scale, with four custom annotations and an engine that discovers and acts on them purely through **Java Reflection** (`Class`, `Field`, `Method`) — no external framework, no magic.

---

## ⚙️ How It Works

1. **Define** custom annotations with `@Target`, `@Retention(RetentionPolicy.RUNTIME)`, and element defaults.
2. **Scan** a list of classes at startup; any class marked `@Component` gets instantiated and registered in a container (a tiny IoC container).
3. **Inject** configuration values into `@Value`-annotated fields, read from a `Map<String, String>` config source.
4. **Validate** `@Range`-annotated `int` fields against `min` / `max` bounds.
5. **Route** incoming "requests" (plain strings) to the right `@Route`-annotated method via reflection, and invoke it.

```mermaid
flowchart LR
    A[Annotations] --> B[Container.scan]
    B --> C[Instantiate & register @Component]
    C --> D[Inject @Value fields]
    D --> E[Validator: check @Range]
    E --> F[Router: dispatch @Route]
```

---

## 🏷️ Annotations

| Annotation | Applies to | Elements | Purpose |
|---|---|---|---|
| `@Component` | Class | `String value() default ""` | Marks a class to be created and managed by the container |
| `@Value` | Field | `String value()` | Injects a configuration value into the field |
| `@Range` | Field | `int min()`, `int max()`, `String message() default "Value out of range"` | Validates that an `int` field falls within `[min, max]` |
| `@Route` | Method | `String path()` | Maps a URL path to a method |

All four annotations use `@Retention(RetentionPolicy.RUNTIME)` — without it, none of CampusBoot's reflection-based logic would be able to see them at runtime (see the [Reflection Q&A](#-reflection-qa) below).

---

## 📁 Project Structure

```
IT24062_CampusBoot/
├── Component.java        # @Component annotation
├── Value.java            # @Value annotation
├── Range.java            # @Range annotation
├── Route.java            # @Route annotation
├── Container.java        # IoC container: scan() + injectValues() + getBean()
├── Validator.java        # Reads @Range fields and reports violations
├── Router.java           # Dispatches a path to the matching @Route method
├── GradeController.java  # Sample @Component with @Value fields and @Route methods
├── ReportPrinter.java    # Sample class with NO annotation (to prove @Component is required)
├── Student.java          # Sample class with @Range-annotated fields
├── Main.java             # Entry point — wires everything together
├── answers.txt           # Written answers to the reflection questions
└── README.md             # You are here
```

---

## 💻 Full Source Code

<details>
<summary><b>Component.java</b> — click to expand</summary>

```java
import java.lang.annotation.*;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Component {
    String value() default "";
}
```
</details>

<details>
<summary><b>Value.java</b> — click to expand</summary>

```java
import java.lang.annotation.*;

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Value {
    String value();
}
```
</details>

<details>
<summary><b>Range.java</b> — click to expand</summary>

```java
import java.lang.annotation.*;

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Range {
    int min();
    int max();
    String message() default "Value out of range";
}
```
</details>

<details>
<summary><b>Route.java</b> — click to expand</summary>

```java
import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Route {
    String path();
}
```
</details>

<details>
<summary><b>Container.java</b> — click to expand</summary>

```java
import java.lang.reflect.Field;
import java.util.LinkedHashMap;
import java.util.Map;

/** A tiny IoC container: scans classes, creates @Component beans, injects @Value fields. */
public class Container {
    private final Map<String, Object> beans = new LinkedHashMap<>();

    public void scan(Class<?>... classes) throws Exception {
        for (Class<?> cls : classes) {
            if (!cls.isAnnotationPresent(Component.class)) {
                System.out.println("[Container] Skipped: " + cls.getSimpleName() + " (no @Component)");
                continue;
            }
            Component c = cls.getAnnotation(Component.class);
            String name = c.value().isEmpty() ? decapitalize(cls.getSimpleName()) : c.value();
            Object instance = cls.getDeclaredConstructor().newInstance();
            beans.put(name, instance);
            System.out.println("[Container] Registered: " + name + " (" + cls.getSimpleName() + ")");
        }
    }

    public void injectValues(Map<String, String> config) throws Exception {
        for (Object bean : beans.values()) {
            for (Field field : bean.getClass().getDeclaredFields()) {
                if (!field.isAnnotationPresent(Value.class)) continue;

                String key = field.getAnnotation(Value.class).value();
                String raw = config.get(key);
                if (raw == null) {
                    System.out.println("[Container] Missing config key: " + key);
                    continue;
                }

                field.setAccessible(true);
                Class<?> type = field.getType();
                if (type == int.class || type == Integer.class) {
                    field.set(bean, Integer.parseInt(raw));
                } else if (type == boolean.class || type == Boolean.class) {
                    field.set(bean, Boolean.parseBoolean(raw));
                } else {
                    field.set(bean, raw);
                }
                System.out.println("[Container] Injected: " + key + " -> "
                        + bean.getClass().getSimpleName() + "." + field.getName());
            }
        }
    }

    public Map<String, Object> getBeans() {
        return beans;
    }

    public Object getBean(String name) {
        return beans.get(name);
    }

    private String decapitalize(String s) {
        return Character.toLowerCase(s.charAt(0)) + s.substring(1);
    }
}
```
</details>

<details>
<summary><b>Validator.java</b> — click to expand</summary>

```java
import java.lang.reflect.Field;

/** Reads @Range annotations on int fields and reports violations. */
public class Validator {
    public static int validate(Object obj) throws Exception {
        int violations = 0;
        for (Field field : obj.getClass().getDeclaredFields()) {
            if (!field.isAnnotationPresent(Range.class)) continue;

            Range range = field.getAnnotation(Range.class);
            field.setAccessible(true);
            int actual = field.getInt(obj);

            if (actual < range.min() || actual > range.max()) {
                System.out.println("VIOLATION: " + field.getName() + " - "
                        + range.message() + " (actual: " + actual + ")");
                violations++;
            } else {
                System.out.println("OK");
            }
        }
        return violations;
    }
}
```
</details>

<details>
<summary><b>Router.java</b> — click to expand</summary>

```java
import java.lang.reflect.Method;

/** Dispatches a path string to the matching @Route method on a registered bean. */
public class Router {
    private final Container container;

    public Router(Container container) {
        this.container = container;
    }

    public void dispatch(String path) throws Exception {
        for (Object bean : container.getBeans().values()) {
            for (Method method : bean.getClass().getDeclaredMethods()) {
                if (!method.isAnnotationPresent(Route.class)) continue;
                if (method.getAnnotation(Route.class).path().equals(path)) {
                    method.setAccessible(true);
                    Object result = method.invoke(bean);
                    System.out.println("[Router] " + path + " -> " + result);
                    return;
                }
            }
        }
        System.out.println("[Router] " + path + " -> 404 Not Found: " + path);
    }
}
```
</details>

<details>
<summary><b>GradeController.java</b> (starter code, unmodified) — click to expand</summary>

```java
@Component
public class GradeController {

    @Value("app.name")
    private String appName;

    @Value("pass.mark")
    private int passMark;

    @Route(path = "/hello")
    public String hello() {
        return "Welcome to " + appName;
    }

    @Route(path = "/status")
    public String status() {
        return "Pass mark is " + passMark;
    }
}
```
</details>

<details>
<summary><b>ReportPrinter.java</b> (starter code, unmodified) — click to expand</summary>

```java
// Intentionally has NO @Component, to prove the container skips it.
public class ReportPrinter {
    public void print() {
        System.out.println("Printing report...");
    }
}
```
</details>

<details>
<summary><b>Student.java</b> (starter code, unmodified) — click to expand</summary>

```java
public class Student {

    @Range(min = 0, max = 100, message = "Score must be between 0 and 100")
    private int score = 120;      // invalid

    @Range(min = 18, max = 60)
    private int age = 21;         // valid

    @Range(min = 1, max = 8)
    private int semester = 15;    // invalid (default message)
}
```
</details>

<details>
<summary><b>Main.java</b> (starter code, unmodified) — click to expand</summary>

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) throws Exception {
        Map<String, String> config = new HashMap<>();
        config.put("app.name", "CampusBoot");
        config.put("pass.mark", "40");

        Container container = new Container();
        container.scan(GradeController.class, ReportPrinter.class);
        container.injectValues(config);

        System.out.println("--- Validation ---");
        Validator.validate(new Student());

        System.out.println("--- Routing ---");
        Router router = new Router(container);
        router.dispatch("/hello");
        router.dispatch("/status");
        router.dispatch("/unknown");
    }
}
```
</details>

---

## ▶️ Running the Project

```bash
# 1. Compile every file
javac *.java

# 2. Run it
java Main
```

📦 [Click here to download the full project (.zip)](#)

---

## 🧪 Sample Output

```
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: pass.mark -> GradeController.passMark
--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)
--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
```

---

## 🖼️ Screenshot

![CampusBoot output](screenshot.png)

---

## 🤔 Reflection Q&A

**1. What would happen to your framework if you forgot `@Retention(RetentionPolicy.RUNTIME)`? Why?**

If the annotations were left at the default `RetentionPolicy.CLASS` (or set to `SOURCE`), they'd be stripped before or during class loading and simply wouldn't exist in memory when the program runs. Every reflective call — `isAnnotationPresent()`, `getAnnotation()`, etc. — would return `false` / `null` for all four annotations, even though the source looks correct. `scan()` would skip every class, `injectValues()` would never find a `@Value` field, `Validator.validate()` would report no violations even for invalid `Student`s, and `Router.dispatch()` would 404 every path. `RUNTIME` retention is required precisely because CampusBoot reads annotations *after* compilation, while the JVM is executing.

**2. Map each CampusBoot annotation to its Spring Boot equivalent, and name one thing real Spring does that this mini-framework does not.**

| CampusBoot | Spring Boot equivalent |
|---|---|
| `@Component` | `@Component` (and `@Service`, `@Repository`, `@Controller`) |
| `@Value` | `@Value` |
| `@Range` | Bean Validation's `@Min` / `@Max` (used via `@Valid`) |
| `@Route` | `@GetMapping` / `@RequestMapping` |

One thing real Spring does that CampusBoot does not: **dependency injection between beans.** Spring can automatically wire one `@Component` into another via `@Autowired`, resolving the whole object graph, bean scopes, and lifecycle callbacks (`@PostConstruct`, `@PreDestroy`). CampusBoot only creates isolated beans and never injects one bean into another.

**3. Is `setAccessible(true)` both powerful and risky? Why?**

It's powerful because it lets reflective code bypass Java's access checks and read/write fields (or invoke methods) that would otherwise be completely inaccessible — exactly what lets a generic framework inject into and validate private fields without the target class exposing getters/setters. It's risky for the same reason: it breaks encapsulation, letting code mutate internal state the class author never intended to expose, which can cause hard-to-trace bugs or violate invariants. It can also be restricted by the Java Platform Module System's strong encapsulation, so code depending on it is less portable across stricter runtime environments.

*(Full written answers are also available in `answers.txt`.)*

---

## 👤 Author

**Mehejabin Jannat Mourin**
Student ID: `IT-24062`

🔗 [Click here to view more of my projects](#)
