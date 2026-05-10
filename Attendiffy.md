---
aliases:
---
*a one and comprehensive platform for teachers to ease pain of taking attendence and further automating sms to absentee list*

#core-features
- create a classroom
- add students
- every day allow teacher to take attendence once
- once taken can automate sms in a single click
- crud operation on student data
- calender and absentee list on that date
- most probable absentee list for easy attendence marking 
- student profile with analytics



#tech 
 - react-native
 - firebase-firestore
 - gemini-api (clients api)

#flow
- teacher downloads app and sets up google account
- teacher sees existing classrooms and can go into one or create a new one
- she can add students from a list of prestored students' data or take up from a pdf/spreadsheet / ocr 
- the extracted data is proceeded as table and the teacher can select which table is which (data cleaning)
- this would also be automated using gemini api if teacher wants to skip this
- now the teacher reaches dashboard a clean ui to present most rated absentee todays' absentee and % of attendence of the day and the week trends. 
- she click on take attendence she select those absentees and click proceed to mark as absente and send sms 
- now the main feature the phone numberof those sutednets fetched from db is now used to automate a custom message which is editable by the user 
- teacher can see list of student in a class and then take each one's profile see exactly when he was absent in a easy ui 
- teacher can procedto mark onto register which provide a easy way to mar all the attendence upto last marked into the register most easy way 


#why
- ease pain of taking manual attendence in register each day and change that once a time in week 
- see students portfolio and class attendence without going through register 
- automate sms
- deep analytics for teachers' assesment 
