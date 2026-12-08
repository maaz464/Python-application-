
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Student details and marks
data = {
    "Student": ["Arun", "Bala", "Charan", "David", "Ezhil"],
    "Maths": [85, 78, 92, 65, 88],
    "Science": [90, 82, 95, 70, 85],
    "English": [80, 75, 88, 60, 90]
}

# Create DataFrame
df = pd.DataFrame(data)

# Calculate total and percentage
subjects = ["Maths", "Science", "English"]

df["Total"] = df[subjects].sum(axis=1)
df["Percentage"] = df["Total"] / len(subjects)

# Assign grades
def calculate_grade(percentage):
    if percentage >= 90:
        return "A"
    elif percentage >= 80:
        return "B"
    elif percentage >= 70:
        return "C"
    elif percentage >= 60:
        return "D"
    else:
        return "F"

df["Grade"] = df["Percentage"].apply(calculate_grade)

# Display student results
print("STUDENT ACADEMIC PERFORMANCE")
print(df)

# NumPy calculations
marks = df[subjects].to_numpy()

print("\nAverage Mark:", np.mean(marks))
print("Highest Mark:", np.max(marks))
print("Lowest Mark:", np.min(marks))
print("Standard Deviation:", np.std(marks))

# Find topper
topper = df.loc[df["Percentage"].idxmax()]
print("\nTopper:", topper["Student"])
print("Topper Percentage:", topper["Percentage"])

# Graph 1: Student percentage comparison
plt.figure(figsize=(8, 5))
plt.bar(df["Student"], df["Percentage"])
plt.title("Student Academic Performance")
plt.xlabel("Students")
plt.ylabel("Percentage")
plt.ylim(0, 100)
plt.show()

# Graph 2: Subject-wise average marks
subject_avg = df[subjects].mean()

plt.figure(figsize=(7, 5))
plt.bar(subject_avg.index, subject_avg.values)
plt.title("Subject-wise Average Marks")
plt.xlabel("Subjects")
plt.ylabel("Average Marks")
plt.show()

# Graph 3: Grade distribution
grade_count = df["Grade"].value_counts()

plt.figure(figsize=(6, 6))
plt.pie(
    grade_count.values,
    labels=grade_count.index,
    autopct="%1.1f%%"
)
plt.title("Grade Distribution")
plt.show()
