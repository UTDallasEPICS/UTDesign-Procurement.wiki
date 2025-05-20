# User Roles
- Student
  - Represents a student working on a UTDesign-managed project (ex: student is a member of a Senior Design or EPICS team)
  - Has the ability to create request forms and reimbursement forms for projects they are assigned to, and view the statuses of forms they have created.
- Mentor
  - Represents a mentor assigned to a project
  - Has the ability to approve or deny request forms submitted by students in projects that the mentor is assigned to.
- Administrator
  - Represents a user authorised to manage purchases and/or otherwise administer the Procurement Manager system (ex: UTDesign staff members who purchase requested items)
  - Has the ability to mark requests as ordered and manage order status.
  - Has full permissions to manipulate any fields in the database as needed (ex: updating budgets, vendor info, etc.)


# Workflows

## Purchasing
- Student requests parts for purchase
  - Student accesses the 'Reimbursement Form' page
  - Student fills out a form with information about the part(s) they need
- Mentor approves parts for purchase
  - Mentor accesses the 'Orders' page
  - Mentor reviews the request form submitted by the student
  - Mentor can either approve or deny the request
  - If approved, the request moves to administrators for processing
  - If denied, the request is returned to the student, who can optionally edit and resubmit
- Administrator processes approved requests
  - Administrator accesses the 'Orders' page
  - Administrator reviews approved requests
  - Administrator places orders with vendors
  - Administrator updates the status of requests to 'Ordered'
  - Administrator can add tracking information and delivery updates

## Reimbursement
- Student submits reimbursement
  - Student accesses the 'Reimbursement Form' page
  - Student fills out form with receipt information
  - Student uploads receipts and supporting documentation
  - Student submits form for review
- Administrator processes reimbursement
  - Administrator reviews submitted reimbursement
  - Administrator verifies receipts and documentation
  - Administrator approves or denies reimbursement
  - If approved, reimbursement is processed for payment
  - If denied, reimbursement is returned to student with comments



