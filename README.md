# python
refining data science
import csv
import random
def generate_student_data(num_entries=50):
  """Generates random student data for a csv file,"""
  data=[]
  #Add header row
  data.append(["Name","Age","Semester","Mark1","Mark2","Mark3"])
  for i in range(num_entries):
    name=f"student{i+1}"
    age=random.randint(18,25)
    semester=random.randint(1,8)
    mark1=random.randint(40,100)
    mark2=random.randint(40,100)
    mark3=random.randint(40,100)
    data.append([name,age,semester,mark1,mark2,mark3])
  return data
def create_student_csv(filename="student.csv",num_entries=50):
  """Create a csv file width random student data"""
  student_data=generate_student_data(num_entries)
  with open(filename,"w",newline="")as file:
    writer=csv.writer(file)
    writer.writerows(student_data)
  print(f"'{filename}'created successfully with {num_entries}entries")
  #Generate and save csv file
create_student_csv()
  #optional:read and print generated csv to verify
with open("student.csv","r") as file:
    reader=csv.reader(file)
    for row in reader:
      print(row)
