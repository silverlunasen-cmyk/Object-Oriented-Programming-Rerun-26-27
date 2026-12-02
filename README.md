
# Object Oriented Programming 2026–27

Unfortunately, due to some fees shenanigans, I have been left in the unfun situation of having to redo Object Oriented Programming for the year.

This is where I will keep all my notes, exercises and references for the module throughout the academic year.

## Things to Take Note Of

- **OOP Semester 1 timetable:**
  - Tuesday: 10:00–11:00 and 15:00–17:00
  - Thursday: 09:00–10:00
- **Continuous Assessments:** Two CAs per semester.
  - Two projects
  - Two tests

---

## Non-Test CAs

| Project | Type |
|---|---|
| [Project 1](https://github.com/silverlunasen-cmyk/L8-Y2-OOP-ICA2-MICHAEL_FLANAGAN/tree/main) | Solo Project |
| Project 2 | Group Project |

---

## Arrays Notes

- An **array** is a storage unit for multiple values. In a gaming context, this could be used to store character stats such as health, level, name, etc.
- Arrays have a **fixed size**, whereas ArrayLists can change size. They grow as elements are added and shrink as elements are removed.
- **Accessing elements:**
  - Arrays: `System.out.println(array[0]);`
  - ArrayLists: `System.out.println(arrayList.get(0));`
- **Finding the size:**
  - Arrays: `array.length`
  - ArrayLists: `arrayList.size()`
- **Adding elements:**
  - Arrays: `array[0] = value;`
  - ArrayLists: `arrayList.add(value);`

**Exercises:** [Array Exercises](https://github.com/silverlunasen-cmyk/Object-Oriented-Programming-Rerun-26-27/tree/main/src/main/java/Arrays)

---

## Ordering Notes

- **Comparable** is used to define the natural ordering of objects.
  - Strings typically sort alphabetically (A–Z).
  - Integers and other numerical types typically sort from smallest to largest.
- **Comparator** allows you to define alternative sorting orders, rather than relying on an object's natural ordering. For example, sorting numbers in descending order.
- Comparators also allow you to implement **tie-breakers**.

### Example: Multiple Sorting Criteria

In the [Product class](https://github.com/silverlunasen-cmyk/Object-Oriented-Programming-Rerun-26-27/blob/main/src/main/java/Ordering/Product.java), we have an example from the ordering exercises.

Using the [NameAscComparator](https://github.com/silverlunasen-cmyk/Object-Oriented-Programming-Rerun-26-27/blob/main/src/main/java/Ordering/NameAscComparator.java), products are sorted using the following criteria:

1. Name (alphabetically)
2. Price (if names are tied)
3. Rating (if both name and price are tied)

- Comparators are generally implemented in separate classes.

**Exercises:** [Ordering Exercises](https://github.com/silverlunasen-cmyk/Object-Oriented-Programming-Rerun-26-27/tree/main/src/main/java/Ordering)

---

## References

| Topic | Resource |
|---|---|
| Arrays | [Array vs ArrayList in Java – GeeksforGeeks](https://www.geeksforgeeks.org/java/array-vs-arraylist-in-java/) |
| Ordering | [Comparable vs Comparator in Java – GeeksforGeeks](https://www.geeksforgeeks.org/java/comparable-vs-comparator-in-java/) |
