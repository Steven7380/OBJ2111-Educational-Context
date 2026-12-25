# OBJ2111: Course Plan

## Teaching progression

The course is organized around six connected learning units. The sequence describes conceptual progression; calendar dates and scheduled teaching weeks are maintained separately.

| Unit | Topic | Learning focus and activities |
|---|---|---|
| 1 | Exception handling and resources | Trace program failure paths; distinguish validation errors from exceptional conditions; manage resources. |
| 2 | Text and binary I/O | Read and validate records; preserve valid information; explain formats and I/O failures. |
| 3 | Collections and streams | Select List, Set or Map; detect duplicates; filter, group and summarize records. |
| 4 | Robust processing and JUnit | Define normal, boundary and invalid test cases; write assertions; interpret failures. |
| 5 | Concurrency | Examine competing updates, shared state, synchronization and task lifecycle. |
| 6 | Networking | Work with TCP requests, multiple clients, communication failures and reliable responses. |

## Connecting application: inventory records

A small inventory application provides a recurring example. It reads semicolon-delimited records containing item identifiers, labels and quantities. Students examine how to reject malformed data and duplicate identifiers, retain valid records, summarize quantities and write reports.

The application is revisited as students learn additional techniques. Later exercises involve concurrent access and communication with clients. Other application domains are used to assess whether students can transfer the underlying ideas.

## Coursework activities

### Activity A: Reliable record processing

**Format:** Individual coursework activity.

Students develop a Java utility to read and process inventory records. The design involves invalid-input handling, preservation of accepted data, suitable collections and JUnit tests covering expected, boundary and invalid behavior. Students should be able to explain how their implementation behaves when input or file operations fail.

The detailed task specification, submission deadline, grading criteria and permitted AI assistance must be confirmed in the authorized activity instructions.

### Activity B: Concurrent inventory service

**Format:** Group coursework activity.

Students extend the inventory scenario to a simple service that handles requests from multiple clients. The learning focus includes shared mutable state, synchronization, error handling and network reliability. Students should analyze how concurrency affects correctness and discuss relevant design tradeoffs.

The detailed assignment specification, group contribution rules, deliverables, deadline, grading criteria and permitted AI assistance must be confirmed in the authorized activity instructions.

## Detailed teaching example: robust parsing and tests

Consider a record with an item identifier, a label and a quantity. Students should compare four different problems:

1. A field is missing.
2. The quantity cannot be parsed as a number.
3. The quantity is negative.
4. The item identifier duplicates an existing record.

For each case, students explain the relevant validation or processing rule, expected importer behavior, effects on accepted data and a JUnit test that could verify the behavior. The instructor may compare loop-based processing with stream-based summaries. No particular reference implementation is mandated here.

## Assessment information

The course design includes two coursework activities and a written final examination. This plan describes their educational intent; it does not set binding assessment weightings, mandatory participation conditions, rubrics, permitted examination materials or institutional authorization. Those conditions must be taken from separately approved instructions when available.
