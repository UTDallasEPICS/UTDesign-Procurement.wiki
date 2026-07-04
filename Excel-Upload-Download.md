### Why upload and download Excel files?

If you look at our [mission statement](Home#mission-statement) you will see that the main purpose of this project is to replace the current system of excel files for management. In order to achieve this, we must allow for the site to be compatible with existing and future excel workflows. This means, migrating previous data from excel as well as uploading future excel files. It must also be necessary to translate current data into excel files.

### Excel Upload Requirements

There are two types of excel files that will be uploaded, project excel files and student excel files.

#### Project Excel File Upload Requirements

- Project uploads will have the following required information
    - Project Id
    - Company Sponsor
    - Project Title
    - Department
    - Semester
    - Year
    - Faculty Director Name
    - Faculty Director Email
- Project uploads will have the following optional fields
    - Budget
    - Start Date
    - End Date
    - Advisor Name
    - Advisor Email
- Project uploads can have multiple rows of projects with the above fields
- Must display an error if excel sheet does not follow the expected schema
- Must display an error for rows missing required information
- Must prompt user if a row matches an existing project in the database, asking them if they wish to override project info
- If there are invalid rows in an upload, must still process all valid rows

#### Project Excel File Schema

This is what the excel file should look like structurally

| Proj \# | Company Name | Project Title | Dep | Budget | Sem | Year | Start Date | End Date | Fac. Dir. | FD Email | Advisor Name | Advisor Email |
| ---     | ---          | ---           | --- | ---    | --- | ---  | ---        | ---      | ---       | ---      | ---          | ---           |
| 1       | Example Company | Example Title | Example Department | 9999 | Spring | 2027 | 01/20/27 | 08/12/26 | Director | director@email.com | Advisor | advisor@email.com |             

#### Student Excel File Upload Requirements

- Student uploads will have the following required information
    - Project Id
    - First Name
    - Last Name
    - Email
    - Course
- Student uploads can have multiple rows of students with the above fields
- Must display an error if excel sheet does not follow the expected schema
- Must display an error if a project id does not exist
- Must display an error if a project id belongs to an archived project
- Must display an error for rows missing required information
- Must prompt user if a row matches an existing email in the database, asking them if they wish to override student info
- If there are invalid rows in an upload, must still process all valid rows

#### Student Excel File Schema

This is what the excel file should look like structurally

| Proj \# | First Name | Last Name | Email             | Course    |
| ---     | ---        | ---       | ---               | ---       |
| 1       | John       | Doe       | example@email.com | EPCS 2200 |

### Excel Download Requirements
