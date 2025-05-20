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
- Student
  - Able to request reimbursement of funds with the reimbursement form (TODO) and the ordering of parts with the request form. Also able to
  view requests made in the Orders page.
  - The Student opens the Request Form page and fills it out, then press submit.
  - Reimbursement Form. (TODO)
- Mentor
  - Role: Views requests made by the student on the Orders page and can either approve or deny the request to go to the admin.
- Admin
  - Role: Views requests approved by the mentor and can review request orders, edit order request information, add shipment details, and view the history of previous projects and orders. They can also edit information in the DB
  - In the orders page, the admin can edit the request by pressing the edit button, enabling the admin to add/remove shipping details and
  order details.
  - In the Projects and Order history page, the admin can view the history of previous projects and orders and edit them by pressing the edit
  button.
  - In the Database Updates page, the admin can add/delete users and projects (TODO). They are also able to upload files by clicking the
  Upload Files button.