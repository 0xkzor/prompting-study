# Databases

Save people’s data, step by step. 36 words.

## Step by step

### Schema

Instead of: how should I store it?
Meaning: The plan of your data: which tables, and what goes in them.
Use it when: Before you make the first table.
What you get: You don’t have to rebuild everything later.
Say: Design the schema for a family expense app: people, expenses, bills. Explain each table in one line.
Steps:
1. List the things in your app, like people and bills.
2. Each thing becomes one table.
3. Write what you must know about each one.
4. Check the plan with Claude before you build.

### Table

Instead of: a place to keep the list
Meaning: A grid of data. Each row is one thing.
Use it when: You have a new kind of thing to save.
What you get: Your data has a clear home.
Say: Create a table for expenses with amount, date, category and who paid.
Steps:
1. Make a free project on supabase.com.
2. Choose the area nearest to you, like Mumbai.
3. Open Table Editor, then New table.
4. Add the columns and save.

### Primary key

Instead of: two people have the same name
Meaning: A number or code that is different for every row.
Use it when: Before you save people, bills or orders.
What you get: The app never mixes up two things.
Say: Make tables for my expense app. Give every table a primary key called id. Never use a name or a phone number.
Steps:
1. Leave the `id` column that Supabase makes for you.
2. Never change an id later.
3. Use the id in links, not the name.

### Foreign key

Instead of: connect the bill to the person
Meaning: A column that points to a row in another table.
Use it when: Two lists belong together.
What you get: Things stay linked, and nothing points to something deleted.
Say: I have a people table and an expenses table. Add a foreign key from expenses to people. Tell me what happens when a person is removed.
Steps:
1. Add a column `person_id` to expenses.
2. Link it to `people.id`
3. Choose what happens on delete. Restrict is the safe choice.

### Migration

Instead of: add a new column
Meaning: A saved file that changes the shape of your database.
Use it when: The app is live and you need to change a table.
What you get: You can repeat the change safely, and see when it happened.
Say: Write a migration that adds a note to expenses. Don’t delete any data.
Steps:
1. Run `npx supabase init`, then `npx supabase link`
2. Run `npx supabase migration new add_note`
3. Put the change in the new file.
4. Run `npx supabase db push`

### Publishable key

Instead of: connect my app to the database
Meaning: The key that is allowed to be seen inside your app.
Use it when: Your app has to read and save real data.
What you get: Your app can talk to the database without a secret in it.
Say: My Supabase tables are ready. Connect the app using the publishable key only. Check that row level security is on.
Steps:
1. In your Supabase project press Connect.
2. Copy the project address and the key that starts with `sb_publishable_`
3. Never copy the one that starts with `sb_secret_` into an app.

### CRUD

Instead of: add, see, change, delete
Meaning: Create, read, update, delete. The four basic things you do with data.
Use it when: You want the full set, not only adding.
What you get: You can check that nothing is missing.
Say: I have an expenses table. Build full CRUD for expenses, with undo after a delete.
Steps:
1. Add one row from your app.
2. See it in the Table Editor.
3. Change it, then delete it.
4. Refresh the app. Everything must match.

### Realtime

Instead of: show it on the other phone too
Meaning: Changes appear on every screen without a refresh.
Use it when: Two people use it at the same time.
What you get: Your family sees the new expense in a second.
Say: My family uses this app on two phones. Turn on realtime for expenses, so both phones update by themselves.
Steps:
1. Turn on Realtime for that table in Supabase.
2. Ask Claude to listen for changes in the app.
3. Open the app on two phones.
4. Add something on one and watch the other.

### Database index

Instead of: searching is slow
Meaning: A sorted shortcut that helps the database find rows fast.
Use it when: There are many rows and it got slow.
What you get: Searches stay quick, even with thousands of rows.
Say: This search is slow. Which database index would help, and why?
Steps:
1. Find the search that is slow.
2. Look at which column it searches by.
3. Add an index on that column only. Too many indexes make saving slower.

### Backup

Instead of: what if I lose everything?
Meaning: A second copy of your data, kept somewhere else.
Use it when: Real people’s data is inside.
What you get: One mistake doesn’t end your project.
Say: Plan a weekly backup and show me how to put the data back.
Steps:
1. Check what your Supabase plan backs up.
2. Also export each table as CSV from the Table Editor.
3. Keep the copy in another place.
4. Try putting it back once. Then you know it works.

## Asking for data

### SQL

Instead of: get me the list from the database
Meaning: The language databases understand.
Use it when: You want an answer from your data.
What you get: Exact answers from your own data.
Say: Write the SQL for my top 5 categories this month, and explain each line.

### Query

Instead of: show only this month’s
Meaning: A question to the database.
Use it when: You need a part of the data.
What you get: You get only the rows you need.
Say: I have an expenses table in Supabase. Write a query for unpaid bills due in the next 7 days.

### Join

Instead of: show the name with the bill
Meaning: Puts two tables together.
Use it when: The facts are in two tables.
What you get: Names instead of numbers.
Say: I have an expenses table in Supabase. Join expenses with people, so each row shows who paid.

### Aggregate

Instead of: total for each person
Meaning: Sum, count or average of many rows.
Use it when: You need totals.
What you get: Totals in one step.
Say: I have an expenses table in Supabase. Use an aggregate to get the total for each person, for each month.

### View

Instead of: save this search
Meaning: A saved query that acts like a table.
Use it when: You ask the same question daily.
What you get: Hard questions become easy to repeat.
Say: I have an expenses table in Supabase. Make a view called month_totals.

### Transaction

Instead of: do both or nothing
Meaning: Steps that all work or all cancel.
Use it when: Two changes must happen together.
What you get: Money never disappears halfway.
Say: Move ₹500 from cash to bank. Put both updates in one transaction.

### Constraint

Instead of: don’t allow a minus number
Meaning: A rule the database enforces.
Use it when: Wrong values sneak in.
What you get: Bad data can’t get in.
Say: I have an expenses table in Supabase. Add a constraint: the amount must be above zero.

### Nullable

Instead of: it can be empty
Meaning: A box that is allowed to be empty.
Use it when: You make a new table.
What you get: You decide what must be filled.
Say: I have an expenses table in Supabase. Which columns should be nullable? Explain each choice.

### Data type

Instead of: is it text or number?
Meaning: What kind of value a column holds.
Use it when: Sums or dates look wrong.
What you get: Sums and sorting work.
Say: I have an expenses table in Supabase. Check each data type. Money goes in whole paise, not decimals.

### Enum

Instead of: only these choices
Meaning: A fixed list of allowed values.
Use it when: A column has only a few possible values.
What you get: No "Paid", "paid" and "PAID".
Say: I have an expenses table in Supabase. Make status an enum: due, paid, late.

### UUID

Instead of: a number nobody can guess
Meaning: A long random ID.
Use it when: IDs appear in links.
What you get: People can’t guess other links.
Say: I have an expenses table in Supabase. Use a UUID for each bill, not 1, 2, 3.

### Many-to-many

Instead of: one bill, many people
Meaning: Many of these belong to many of those.
Use it when: Things are shared both ways.
What you get: Shared things are saved correctly.
Say: I have an expenses table in Supabase. A bill can be shared by many people. Model it as many-to-many.

### Seed data

Instead of: put some test rows
Meaning: Sample rows for testing.
Use it when: A new test database is empty.
What you get: You can try it at once.
Say: I have an expenses table in Supabase. Write seed data: 3 people and 20 bills, clearly fake.

## Safe and tidy

### Normalization

Instead of: the same name is saved ten times
Meaning: Each fact is saved only once.
Use it when: Changing a name means changing 50 rows.
What you get: Change it in one place.
Say: My app saves people’s bills in a database. Check my tables for normalization. Where is the same fact saved twice?

### Cascade delete

Instead of: remove his bills too
Meaning: Deleting one thing deletes what belongs to it.
Use it when: You delete a person or a project.
What you get: No orphan rows.
Say: My app saves people’s bills in a database. Should this use cascade delete? Tell me what would be lost.

### Soft delete

Instead of: let me bring it back
Meaning: Hides a row instead of removing it.
Use it when: People delete by mistake.
What you get: Mistakes can be undone.
Say: My app saves people’s bills in a database. Use soft delete with a deleted_at column, and clean up after 30 days.

### Audit trail

Instead of: who changed this?
Meaning: A record of who did what, and when.
Use it when: Money or many people are involved.
What you get: You can find out what happened.
Say: My app saves people’s bills in a database. Add an audit trail for changes to the amount.

### Database trigger

Instead of: update the total by itself
Meaning: Code the database runs on a change.
Use it when: Something must happen on every change.
What you get: It’s never forgotten.
Say: My app saves people’s bills in a database. Use a database trigger to fill updated_at.

### Database function

Instead of: do it inside the database
Meaning: A saved piece of logic in the database.
Use it when: A job needs several steps at once.
What you get: Safe and in one step.
Say: My app saves people’s bills in a database. Write a database function that pays a bill and saves the payment together.

### Connection pooling

Instead of: too many connections
Meaning: Sharing a few connections between many users.
Use it when: You see "too many connections".
What you get: It doesn’t fall over when busy.
Say: Set up connection pooling, and tell me which address to use.

### Timestamps

Instead of: when was it added?
Meaning: The date and time saved on each row.
Use it when: You need to know when.
What you get: You can sort and check.
Say: My app saves people’s bills in a database. Add timestamps, saved in UTC and shown in India time.

### Unique constraint

Instead of: the same email twice
Meaning: No two rows may have the same value.
Use it when: You see doubles.
What you get: No double accounts.
Say: My app saves people’s bills in a database. Add a unique constraint on email, ignoring capital letters.

### Full-text search

Instead of: search inside the notes
Meaning: Fast search in long text.
Use it when: You must search words, not exact names.
What you get: People find old things.
Say: My app saves people’s bills in a database. Add full-text search on the note and the shop name.

### Data export

Instead of: let me download my data
Meaning: Getting all your data in a file.
Use it when: People ask for a copy.
What you get: You are never locked in.
Say: My app saves people’s bills in a database. Add a data export to CSV for each user, only their own rows.

### Storage bucket

Instead of: a place for the photos
Meaning: A folder for files, with rules.
Use it when: You save photos.
What you get: Files as safe as rows.
Say: My app saves people’s bills in a database. Make a private storage bucket for bill photos, with rules for each user.

### Data retention

Instead of: how long do we keep it?
Meaning: How long data stays before it’s removed.
Use it when: You hold people’s data.
What you get: Less to lose, less to pay.
Say: My app saves people’s bills in a database. Suggest a data retention rule for each table.
