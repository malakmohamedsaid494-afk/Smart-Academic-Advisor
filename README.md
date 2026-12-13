# Smart Academic Advisor

## CF321 – Fundamentals of AI, Knowledge Representation and Reasoning

### Project Overview
Smart Academic Advisor is an OWL ontology-based system built using Protégé. It uses a Reasoner to determine which courses a student is eligible to take based on previously completed courses and course prerequisites.

### 1. Problem Definition
The system helps students and academic advisors answer:
- Which students are eligible for Programming II, Database, Data Structures, and Algorithms?
- Which students have completed a specific course?
- What new courses become available after a student completes a course?

### 2. Technologies Used
- **OWL:** Knowledge representation language.
- **Protégé:** Ontology development tool.
- **HermiT:** OWL Reasoner used for inference and consistency checking.
- **DL Query:** Used to query the ontology.

### 3. Ontology Structure

**Main Classes:**
- Student
- Course

**Course Subclasses:**
- Programming1
- Programming2
- DataStructures
- Database
- Algorithms

**Object Property:**
- `hasCompleted`: Connects a student to a completed course.

**Data Properties:**
- `studentID` (String)
- `courseCode` (String)
- `creditHours` (Integer)

Student and Course are disjoint classes.

### 4. Eligibility Rules

| Eligible Class | Prerequisite |
|---|---|
| EligibleForProgramming2 | Programming I |
| EligibleForDatabase | Programming I |
| EligibleForDataStructures | Programming II |
| EligibleForAlgorithms | Data Structures |

These rules are defined using OWL EquivalentClasses.

### 5. Sample Students and Facts

| Student | Completed Courses |
|---|---|
| Hana | Programming I |
| Malak | Database |
| Sama | Programming I, Programming II |

### 6. Reasoning and Inference

The HermiT Reasoner automatically infers student eligibility based on the ontology definitions.

For example:
- Sama completed Programming II.
- Programming II is a prerequisite for Data Structures.
- Therefore, the reasoner infers that Sama is eligible for Data Structures.

### 7. How to Run the Project

1. Open Protégé.
2. Select File → Open.
3. Open `Project_smart.owl`.
4. Select Reasoner → HermiT → Start reasoner.
5. Open Window → Tabs → DL Query.
6. Enable Individuals.
7. Enter a query and click Execute.
8. View the inferred types highlighted in yellow.

### 8. DL Queries

| Query | Purpose |
|---|---|
| `EligibleForProgramming2` | Find students eligible for Programming II |
| `EligibleForDatabase` | Find students eligible for Database |
| `EligibleForDataStructures` | Find students eligible for Data Structures |
| `EligibleForAlgorithms` | Find students eligible for Algorithms |
| `hasCompleted some Database` | Find students who completed Database |

### 9. Testing

The ontology was tested using different test cases:
- Checking student eligibility.
- Checking completed courses.
- Viewing inferred types.
- Adding new completed courses and observing updated results.
- Testing ontology consistency using disjoint classes.

All actual test results matched the expected results.

### 10. Known Limitations

- **Open World Assumption:** Missing information does not mean a student is not eligible.
- A student may still be classified as eligible for a course they have already completed.
- Each course has only one prerequisite.
- All sample student and course data are fictional.

### 11. Project Files

- `project smart.owl` – The OWL ontology containing the classes, properties, logical definitions, and sample data.
- `README ai .pdf` – Detailed project documentation.

### Conclusion

Smart Academic Advisor demonstrates how Knowledge Representation and Reasoning can automate academic course eligibility decisions using OWL, Protégé, and the HermiT Reasoner.
