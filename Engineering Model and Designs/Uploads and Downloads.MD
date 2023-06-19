# State Machine for time-sheet process

This part aims to implement the upload and download of invoices and payslips and have them implement the changes in the task state.

Now that contractors can record weekly tasks and see hourly calculations, the system should let them generate invoices and store signed copies. When the contractor generates invoices, the initial state of the daily view changes from ‘In progress’. The process of the state changes should look like the diagram below. 

<img width="80%" src="https://raw.githubusercontent.com/PubXpo/timepeace/main/diagrams/state_machine_time-sheet_process.png">

The purpose of states is to limit amendments. It intends for the daily view to be as read-only once Submitted. The user must then choose to edit after submission to re-enable amendments. They can do this even after the invoice is Approved to support instances where time-sheet errors get caught even after signing off. They won’t be able to edit the page after it is marked PAID. 

*Note: the project intends to have payslips have optional participation. If the user chooses not to upload the payment receipt, they can mark it as PAID.

# Task Upload table

Before starting development, I considered how files would get stored in the database. The file must be organised and retrievable in the correct format. After reviewing MySQL documentation, I deduced that files should get stored as binary, large objects (BLOB). The BLOB data type will allow the application to store and retrieve files. I organised them as relevant to the contractor.

To implement uploading,  I’d need a table that relates the upload and weekly totals. This table would contain the file name, the BLOB binary string and the file size so I can limit the uploads. This relationship should resemble the diagram below.

<img width="70%" src="https://raw.githubusercontent.com/PubXpo/timepeace/main/diagrams/task_upload_table.png">

