# T06. Databases and Supabase

Tools: get the job done

## The idea

A database keeps your app's data in tables that many people can use at once. Each row is one thing, each column one fact, and each row has an ID so tables can link. Supabase is a ready database with logins built in, so you don't build all of it yourself. Rules decide who can see which row.

## Picture it

A cupboard with labelled drawers and a guard who checks each person.

## Good to know

- Primary key: a row's own ID.
- Foreign key: a link to a row in another table.
- Row level security: a rule for each row, so people see only their own.
- Supabase gives you login, storage and these rules. Keep backups.

## A real example

A bills table has amount, date and a person ID that links to the people table. A rule says each person sees only their own bills.

## What people get wrong

People test with one user and never notice that everyone can see everything.

## Check questions

1. Ask: What does row level security do?
   Answer: It decides who can see or change each row.
2. Ask: What is a primary key?
   Answer: The ID that belongs to one row.

## Next

T07. Automation: n8n, Zapier and Make
