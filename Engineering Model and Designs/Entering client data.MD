# Sequence diagram for entering data into forms

This project aims to create input points where users can enter their personal and project information. These would be used for calculations and generating invoices to bill the client. This data would link to different tables in the database. The user must be able to view and amend this from their portal. 

Regardless of the form page, the portal must validate all data before processing it to the server. It continues to build on the value of security by adding features to protect against SQL injections. The process of submitting data to the database should look similar to the sequence diagram below.

<img width="90%" src="https://raw.githubusercontent.com/PubXpo/timepeace/main/diagrams/seq_diagram_enter_form_data.png">

#  Entity designs for personal data entry to the database

For users to be able to add or change their project and personal data, there must be tables that form associated links between them. This relationship should look similar to the image below. It implies that each instance of the contractor has one profile and can have many projects.

<img width="70%" src="https://raw.githubusercontent.com/PubXpo/timepeace/main/diagrams/entity_designs_personal_data.png">