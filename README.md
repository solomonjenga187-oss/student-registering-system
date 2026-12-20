# student-registering-system
a short registering code to record student data and retrieve it
[student system.py](https://github.com/user-attachments/files/36613449/student.system.py)
students = []
def register_students():
    name = input("Enter student name: ")
    age = input("Enter student age: ")
    course = input("Enter student course: ")
    student = {
        "name": name,
        "age": age,
        "course": course
    }
    students.append(student)

    print(f"Student {name} registered successfully!")   

def view_students():
    if not students:
        print("No students registered Yet.")
    else:
        for student in students:
            print(f"Name: {student['name']}, Age: {student['age']}, Course: {student['course']}")

while True:
    print("\nStudent Registration System")
    print("1. Register Student")
    print("2. View Students")
    print("3. Exit")

    choice = input("choose an option  :")
    if choice == '1':
        register_students()
    elif choice == '2':
        view_students()
    elif choice == '3':
        print("Exiting...")
        break
    else:
        print("Invalid choice. Please try again.")
    
