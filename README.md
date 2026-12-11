# Smart Mess System

A Smart Mess Billing and Queue Management System for the college mess. It runs as a single web page on one phone at the mess entrance. Every student has a QR code on their ID card.

Live site: https://viswajithsrinivas.github.io/Smart-Mess-System-/

## Problem statement

Students face overcrowding, confusion and conflicts at the college mess because of poor queue discipline. Hostel students are entitled to meals, while day scholars must pay. With no digital billing and verification, there are delays, manual errors and disputes.

## Problems we found in our mess

- Students enter more than once because nobody checks who has already eaten
- More students than seats, so people crowd around
- Rush at the food containers because everyone enters together
- Food runs short and students wait in line only to find it is gone
- No easy way to tell hostelers and day scholars apart at the counter

## What the system does

- Scans the QR code on the student ID card with the phone camera
- Shows at once whether the student is a hosteler (free entry) or a day scholar (pays)
- Day scholars pay through the UPI QR on the wall; staff tap Paid and the payment is saved with name, roll number and time
- Shows "Already served" if a student scans a second time
- Counts the seats live; each seat frees up after a set time
- When the mess is full, gives a token with an estimated wait; the next token is called when a seat frees up
- Tracks the portions cooked and extra portions, warns when food is low and stops entry when it is finished
- Gives an end-of-meal report: total students, hostelers, day scholars, money collected, payment records, portions cooked and portions left over

## How to use

1. Open the live site on the staff phone in Chrome and allow the camera.
2. Go to the Setup tab. Add students, one per line: roll number, name, H or D (H = hosteler, D = day scholar). Set the day scholar price and save.
3. Use "Show / print QR codes" to make a QR code for each student. Each QR holds the roll number.
4. On the Scan tab, enter the initial portions cooked and tap Set. Add extra portions later if more food is made.
5. Scan student QR codes at the entrance.
6. Open the Report tab at the end of the meal.
7. Use "Start a new meal" in Setup before the next meal.

## Tech stack

- HTML, CSS and JavaScript in a single file (index.html)
- Phone camera with the browser QR detector, and the jsQR library as a backup
- qrcode-generator library to create the student QR codes
- Browser storage on the phone to save students, entries and payment records
- Hosted on GitHub 

## Note

This is a working prototype for one entrance. Data is saved on the phone that is used for scanning.
