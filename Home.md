# Homeschool Tracker
A java application written to demonstrate several Object Oriented Programming design patterns.

## Project Summary
Homeschooling multiple children with a provided curriculum can be straightforward, but there are a lot of tasks to keep
track of. If a household has multiple children in different grades that move at different paces, keeping track of which
lessons are planned for the day and which materials are need can quickly become overwhelming.

This application will manage a set of subjects and their lessons. Lessons will have their own materials and a flag for
whether or not they have been completed.

Additionally, the application will manage students and which subjects each student has.

### Initialized Application

By running [App.java](https://github.com/amajor/HomeschoolTracker/blob/master/src/main/java/homeschooltracker/App.java), the application will initialize with a parent and students, loaded with subjects, lessons, and materials.

![InitializedApplication](images/InitializedApplication.png)

### Using the Application

If the parent prepares materials needed for a lesson, they can click on the appropriate task. This then adds the task to the student's task list as it is now ready to be completed.

If a student completes a task, the task moves to the parent's grading section for that student.

Once the parent clicks on a task in the grading section, the task no longer appears on the application frame, as it has been handled in all stages necessary.

![StateChangedTasks](images/StateChangedTasks.png)

## Documents

* [Use Cases](./Use-Cases)
* [User Personas](https://github.com/amajor/HomeschoolTracker/projects/1)
* [User Stories](./User-Stories)
* [Design Patterns](./Patterns)

## Planning & Development
The java code will reside in this repository.

* [Kanban Board](https://github.com/amajor/HomeschoolTracker/projects/2)
* [Early Structure Ideas](./Structure)
* [Week 2 - Project Proposal](docs/Week2_ProjectProposal_HomeschoolTracker.pdf) (pdf)
* [Week 4 - Final Project Proposal](docs/Week4_ProjectProposal_HomeschoolTracker.pdf) (pdf)
* [Week 5 - Project Update](docs/Week5_ProjectUpdate_HomeschoolTracker.pdf) (pdf)
* [Week 6 - Project Update](docs/Week6_ProjectUpdate_HomeschoolTracker.pdf) (pdf)
* [Week 7 - Project Update](docs/Week7_ProjectUpdate_HomeschoolTracker.pdf) (pdf)
* [Week 8 - Final Project Reflection](docs/Week8_ProjectReflection_HomeschoolTracker.pdf) (pdf)
