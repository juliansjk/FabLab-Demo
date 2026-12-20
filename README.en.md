# FabLab

<img src="./public/icons/logo.svg" alt="FabLab logo" width="120">

FabLab is a demo application for managing print jobs in an educational fabrication lab. Lab staff can see which files belong to each student, assign jobs to printers, and track their progress.

**[Explore the demo](https://fablabapp.netlify.app/)**

## User experience

- **Job dashboard.** Each job has a card showing its description, status, and assigned printer. Staff can search for jobs by title.
- **Printer assignment and tracking.** Staff can choose one of three printers and mark a job as complete or incomplete directly from its card.
- **Student overview.** A table groups files by student so staff can update several jobs without opening each card individually.
- **Archive.** Staff can archive jobs, review them in a separate view, and restore them to the dashboard.

## Implementation

FabLab is built with **React 18, JavaScript, and CSS**. **React Router** handles navigation between the dashboard, individual job pages, the student overview, and the archive.

**Redux Toolkit** manages shared application state using [sample data](./src/database/data.json). When a job’s status changes in the student table, its card reflects the same change. The login screen lets visitors explore the demo as an administrator or a manager.

## Credits

FabLab is a demo of the FabLab platform.
