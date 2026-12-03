print("Hello user")


import matplotlib.pyplot as plt

print("System Activated")
print("Student Managment System")
print("1. Add Student")
print("2. Delete Student")
print("3. Search Student")
print("4. Update Student")
print("5. View Student")
print("6. Add Student marks")
print("7. Marks Table View")
print("8. View Performance Graph")
print("9. Exit")
print("================================")



def ADD_STUDENT():
    try:
        print("-------Add Student-------")
        roll = int(input("Enter roll number: "))

        found = False

        try:
            with open("Indent.txt", "r") as file:
                
                    if any(line.startswith(f"Roll_no:{roll},") for line in file):
                        print("Roll Number Already Exists")
                        choice = input("Do you want to know the last roll_no?")
                        if choice =="y":
                            
                            with open("Indent.txt","r") as file:
                                file1 = file.readlines()
                                data = list(filter(lambda hand: hand.strip().split(","),file1))
                            print(data[-1])
                        else:
                            return
                        return

        except FileNotFoundError:
            pass

        if found:
            print("Roll Number Already Exists")
            return

        name = input("Enter Name: ")
        age = int(input("Enter Age: "))
        course = input("Enter Course: ")

        with open("Indent.txt", "a") as file:
            file.write(f"Roll_no:{roll},Name:{name},Age:{age},Course:{course}\n")

        print("Student Added Successfully")

    except ValueError:
        print("Invalid Input")


        
def DELETE_STUDENT_REC():
    try:
        entry = int(input("Enter the Student Roll_Number"))
        with open("Indent.txt","r+") as file:
            x = file.readlines()
        
        found=  list(filter(lambda line: line.startswith(f"Roll_no:{entry}"),x))
        if found:
            print("Found")
            data = (found)
            print("Data of the required Student",data)
            v =0
            while v <3:
                v+=1
                
                print(v)
                print("------Deleting------")
                
            data = list(filter(lambda line: not line.startswith(f"Roll_no:{entry}"),x))
            with open("Indent.txt", "w") as file:
                file.writelines(data)
                

            print("Student Deleted Successfully")
        else:
            print("Invalid Value")
    except ValueError:
        print("Entered Invalid Value")

def View_studdent():
    with open("Indent.txt","r") as file:
        data1 = file.readlines()
        if len(data1) == 0:
            print("No Records Entered")
        else:
            std = list(map(lambda x: x.strip().split(","),data1))
            for a in std:
                print(str((a[0], a[1], a[2], a[3])))
        

def SEARCH_STUDENT_REC():
    
    try:
        entry = int(input("Enter the Student Roll_Number"))
        with open("Indent.txt","r") as file:
            x = file.readlines()
        
        found=  list(filter(lambda line: line.startswith(f"Roll_no:{entry}"),x))
        if found:
            
            print("Found")
            data = (found)
            print("Data of the required Student",data)
        else:
            print("Student Record not found")
    except ValueError:
        print("Value Error")

def UPDATE_REC():
    try:
        entry = int(input("Enter Roll Number: "))

        with open("Indent.txt", "r+") as file:
            x = file.readlines()
            found = False
            
            for i in range(len(x)):
                if x[i].startswith(f"Roll_no:{entry},"):
                    found = True
                    print("\nStudent Found")
                    print("Old Record:", x[i])
                    name = input("Enter New Name: ")
                    
                    age = int(input("Enter New Age: "))
                    course = input("Enter New Course: ")
                    x[i] = (f"Roll_no:{entry},Name:{name},Age:{age},Course:{course}\n")
                    break
            if found:
                file.seek(0)
                file.writelines(x)
                file.truncate()
                print("Student Record Updated Successfully")
                
            else:
                print("Student Not Found")
    except ValueError:
        print("Value Error")
def ADD_MARKS():

    roll = input("Enter Student Roll Number: ")
    with open("Indent.txt", "r") as file:
        students = file.readlines()

        found = any(line.startswith(f"Roll_no:{roll},")for line in students)
        if not found:
            print("Student Not Found!")
            return
        with open("Marks.txt", "a") as file1:
            
            records = file.readlines()
            for line in records:
                if line.startswith(f"Roll_no:{roll},"):
                    print("Marks Already Entered!")
                    return


    print("\nEnter Student Marks")
    SUBJECTS =["Physics","Chemistry","Maths"]

    marks = []
    for subject in SUBJECTS:

        while True:
            value = float(input(f"Enter {subject} Marks: "))

            if 0 <= value <= 100:
                marks.append(value)
                break
            else:
                print("Enter marks between 0 and 100")

    with open("Marks.txt", "a") as file1:
        file1.write(f"Roll_no:{roll},Physics:{marks[0]},"
                   f"Chemistry:{marks[1]},Mathematics:{marks[2]}\n")

    print("Marks Added Successfully!")
    

def Table_View():
    with open("Indent.txt", "r") as file:
        students = file.readlines()

    with open("Marks.txt", "r") as file:
        marks_records = file.readlines()

    marks_dict = {}

    for record in marks_records:
        record = record.strip()
        if not record:
            continue

        fields = record.split(",")
        roll = fields[0].split(":")[1]
        marks_dict[roll] = record

    if not students:
        print("No Student Records Found!")
        return

    print("\n========== STUDENT MARKS ==========")

    for student in students:
        student = student.strip()

        if not student:
            continue

        roll = student.split(",")[0].split(":")[1]

        print("\nStudent Details:", student)

        if roll in marks_dict:
            print("Student Marks:", marks_dict[roll])
        else:
            print("Marks: Not Added Yet")

    print("\n===================================")

        
choice = input("Do you want to make a choice(Y/N)?")


def VIEW_GRAPH():

    with open("Marks.txt", "r") as file:
        records = file.readlines()

    if not records:
        print("No Student Marks Found!")
        return

    search_roll = input("Enter Student Roll Number: ")

    found = False

    for line in records:

        data = line.strip().split(",")

        roll = data[0].split(":")[1]

        if roll == search_roll:

            found = True

            physics = float(data[1].split(":")[1])
            chemistry = float(data[2].split(":")[1])
            maths = float(data[3].split(":")[1])

            subjects = ["Physics", "Chemistry", "Maths"]
            marks = [physics, chemistry, maths]

            plt.figure(figsize=(7, 5))

            plt.bar(subjects, marks,
                    color=["blue", "orange", "green"])

            plt.title(f"Marks of Student Roll No: {roll}")
            plt.xlabel("Subjects")
            plt.ylabel("Marks (Out of 100)")

            plt.ylim(0, 100)

            for i, value in enumerate(marks):
                plt.text(i, value + 1, str(value),
                         ha="center")

            plt.show()
            break

    if not found:
        print("Student Marks Not Found!")


if choice =="y":
    choice1 ="y"
    while choice1 =="y":
        ch  = int(input("Enter Your choice"))
        
        if  ch==1:
            ADD_STUDENT()
            
        elif ch ==2:
            DELETE_STUDENT_REC()
            
        elif ch ==3:
            SEARCH_STUDENT_REC()
            
        elif ch ==4:
            UPDATE_REC()
            
        elif ch ==5:
            View_studdent()
            
        elif ch ==6:
            ADD_MARKS()
            
        elif ch ==7:
            Table_View()

        elif ch ==8:
            VIEW_GRAPH()
            
        choice1 = input("Do you want to Continue?")
        
else:
    print("Exit Python Code")
    
print("Program Ended")
