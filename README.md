<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-arrays-as-sets">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# java-arrays-as-sets

[![CI](https://github.com/hexlet-components/java-arrays-as-sets/actions/workflows/main.yml/badge.svg)](https://github.com/hexlet-components/java-arrays-as-sets/actions/workflows/main.yml)
[![Check](https://github.com/hexlet-components/java-arrays-as-sets/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/java-arrays-as-sets/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-arrays-as-sets), образовательного проекта.

## Usage

### Intersection

```java
import static io.hexlet.utils.ArraysAsSets;

String[] firstNames = {"Vasya", "Kolya", "Petya"};
String[] secondNames = {"Igor", "Petya", "Sergey", "Vasya", "Sasha"};

intersection(firstNames, secondNames);
// ["Vasya", "Petya"]
```

### Union

```java
import static io.hexlet.utils.ArraysAsSets;

String[] firstNames = {"Vasya", "Kolya", "Petya"};
String[] secondNames = {"Igor", "Petya", "Sergey", "Vasya", "Sasha"};

union(firstNames, secondNames);
// ["Petya", "Sasha", "Igor", "Kolya", "Vasya", "Sergey"]
```

### Difference

```java
import static io.hexlet.utils.ArraysAsSets;

String[] firstNames = {"Vasya", "Kolya", "Petya"};
String[] secondNames = {"Igor", "Petya", "Sergey", "Vasya", "Sasha"};
difference(firstNames, secondNames);
// ["Kolya"]
```
