![Class Booking: A day of classes with instructor, room and open spots, and a Book or Join waitlist button on each class.](.github/class-booking.png)

# Class Booking

An open source class booking app for a yoga and Pilates studio, with a weekly schedule, class credits and unlimited plans, waitlists and a front desk view. Use the class booking app as it is, or ask an AI agent such as Claude Code for each change your studio needs.

**[Run the class booking app on your machine](https://elements.dev/apps/class-booking)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Weekly schedule.** Members pick a day and see each class with its instructor, room and open spots. They can filter the list to yoga or Pilates.
- **Booking with credits.** A member books a class with a class credit or an unlimited plan. A cancellation 12 or more hours before class returns the credit.
- **Waitlists.** A full class offers a waitlist. When a spot opens, the next member on the list is booked and gets an email.
- **Buy classes.** Members buy a class pack or an unlimited monthly plan by card with Stripe checkout.
- **Class reminders.** Each booked member gets an email two hours before class.
- **Front desk.** Staff see each day's classes with bookings and waitlists, open a roster to check members in or remove them, and add, edit or cancel classes. Staff also edit the class types and instructors.

## Elements

You continue building the class booking app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This class booking app is built with these parts of Elements:

- **Live tables.** Bookings, spots left and waitlists change on the schedule and on the staff view when a member books or cancels.
- **Sign-in and sessions.** Member and staff accounts, with staff pages that members cannot open.
- **Jobs and cron.** A cron job runs every five minutes and schedules the class reminder emails.
- **Email.** The class reminder email and the email that tells a member a waitlist spot opened.
- **RPC functions.** The browser calls server functions directly to book, cancel, check in and edit classes.
- **Migrations.** SQL files define the tables and the sample studio, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
