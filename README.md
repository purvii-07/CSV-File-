# CSV-File-
import csv

student = {
    "Name": "Sanskruti Jadhav",
    "Class": "FY BSc Data Science",
    "Address": "Pune",
    "Institute Name" : "Fergusson College"
}

with open("student.csv", "w", newline='') as f:
    writer = csv.DictWriter(f, fieldnames=student.keys())
    writer.writeheader()
    writer.writerow(student)

with open("student.csv","r") as f:
    reader = csv.DictReader(f)

    for row in reader:
        print("Key value pairs from CSV file:")
        for key, value in row.items():
            print(key, ":", value)
