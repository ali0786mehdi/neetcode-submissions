# Coding practice

I use NeetCode’s GitHub sync to keep my Java and SQL submissions. The linked files are platform exercises. Some rely on the judge’s imports and types such as `Pair`.

## Java

| Exercise | Detail to review |
| --- | --- |
| [Dijkstra](Data%20Structures%20%26%20Algorithms/dijkstra/submission-0.java) | Why can the heap contain an outdated distance? |
| [Dynamic array](Data%20Structures%20%26%20Algorithms/dynamicArray/submission-1.java) | Trace a resize and count the copied elements. |
| [Insertion sort](Data%20Structures%20%26%20Algorithms/insertionSort/submission-0.java) | Check that equal keys retain their original order. |
| [Singly linked list](Data%20Structures%20%26%20Algorithms/singlyLinkedList/submission-2.java) | Trace the head pointer when removing the first node. |

## SQL

[Browse the SQL submissions](SQL/). The [highest grade query](SQL/sql-highest-grade-for-each-student/submission-0.sql) breaks ties using the smaller exam ID. The [customers without orders query](SQL/sql-customers-without-orders/submission-0.sql) uses a left join to keep customers with no match.

### What happens if an order has no seller?

Compare the [original submission](SQL/sql-sellers-with-no-sales/submission-2.sql) with a [follow-up query](SQL/sql-sellers-with-no-sales/null-safe.sql). Give seller A one sale on 31 December 2020 at noon, seller B no sales and a third order a null seller ID in June. Only B should appear.

A null in the subquery can make `NOT IN` evaluate to unknown. The follow-up uses `NOT EXISTS` to check each seller separately. The exclusive 1 January 2021 bound includes timestamps throughout the final day of 2020.
