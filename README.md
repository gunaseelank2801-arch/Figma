# Ex09 Event Registration Web Application
## Date:12-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
'''

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Future Ready 2026</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --bg: #090c17;
    --card: #151b30;
    --card2: #1c2440;
    --text: #f5f6ff;
    --muted: #a6aec3;
    --lime: #c7fa52;
    --border: #29314b;
}

body {
    background: #e9eaf0;
    color: var(--text);
    font-family: Arial, sans-serif;
    padding: 30px;
}

.app-container {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    gap: 30px;
    flex-wrap: wrap;
}

.phone {
    width: 350px;
    min-height: 750px;
    background: var(--bg);
    display: flex;
    flex-direction: column;
    position: relative;
    overflow: hidden;
    border: 1px solid #30364c;
}

.status-bar {
    display: flex;
    justify-content: space-between;
    padding: 12px 20px;
    font-size: 12px;
    font-weight: bold;
}

.header {
    height: 55px;
    display: flex;
    align-items: center;
    gap: 18px;
    padding: 0 20px;
}

.header h3 {
    font-size: 16px;
    flex: 1;
}

.header span {
    font-size: 23px;
}

.header .share {
    background: var(--card2);
    border-radius: 50%;
    width: 35px;
    height: 35px;
    display: grid;
    place-items: center;
}

.content {
    padding: 15px;
    flex: 1;
}

/* EVENT POSTER */

.poster {
    height: 180px;
    padding: 18px;
    border-radius: 20px;
    position: relative;
    overflow: hidden;
    background: linear-gradient(
        130deg,
        #2877ae,
        #252b70 65%,
        #10162f
    );
    border: 1px solid #53658d;
}

.poster::before {
    content: "";
    position: absolute;
    inset: 0;
    background-image:
        linear-gradient(#ffffff15 1px, transparent 1px),
        linear-gradient(90deg, #ffffff15 1px, transparent 1px);
    background-size: 18px 18px;
}

.poster p,
.poster h1,
.poster-bottom,
.poster-art {
    position: relative;
}

.poster p {
    font-size: 8px;
    letter-spacing: 1.5px;
    font-weight: bold;
}

.poster h1 {
    font-size: 43px;
    line-height: .95;
    margin-top: 10px;
    letter-spacing: -2px;
}

.poster-art {
    position: absolute;
    right: 25px;
    top: 45px;
    color: var(--lime);
    font-size: 90px;
}

.poster-bottom {
    position: absolute;
    bottom: 15px;
    left: 18px;
    right: 18px;
    display: flex;
    justify-content: space-between;
    font-size: 8px;
    font-weight: bold;
    letter-spacing: 1px;
}

.poster-bottom span:last-child {
    color: var(--lime);
}

/* EVENT INFORMATION */

.event-info {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 18px;
    margin-top: 15px;
    padding: 12px;
}

.info-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 7px 0;
}

.info-item + .info-item {
    border-top: 1px solid var(--border);
    margin-top: 5px;
    padding-top: 12px;
}

.icon {
    width: 35px;
    height: 35px;
    background: #222c49;
    color: var(--lime);
    border-radius: 10px;
    display: grid;
    place-items: center;
    flex-shrink: 0;
}

.info-item strong {
    display: block;
    font-size: 11px;
}

.info-item small {
    display: block;
    color: var(--muted);
    font-size: 9px;
    margin-top: 5px;
}

.heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-top: 20px;
}

.heading h3 {
    font-size: 16px;
}

.heading span {
    background: #29351e;
    color: var(--lime);
    padding: 6px 9px;
    border-radius: 20px;
    font-size: 8px;
    font-weight: bold;
}

.description {
    color: var(--muted);
    font-size: 11px;
    line-height: 1.6;
    margin: 10px 0;
}

.schedule {
    display: grid;
    gap: 7px;
}

.schedule div {
    background: var(--card);
    padding: 10px;
    border-radius: 9px;
    font-size: 10px;
}

.schedule b {
    color: var(--lime);
    margin-right: 12px;
    font-size: 9px;
}

.note {
    font-size: 10px;
    color: var(--muted);
    margin-top: 12px;
}

/* BUTTONS */

.bottom {
    background: #12182a;
    padding: 15px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
}

.admission small {
    display: block;
    font-size: 8px;
    color: var(--muted);
    letter-spacing: 1px;
}

.admission h2 {
    font-size: 20px;
    margin-top: 3px;
}

.button {
    display: inline-block;
    text-decoration: none;
    border: none;
    background: var(--lime);
    color: #101609;
    padding: 14px 18px;
    border-radius: 30px;
    text-align: center;
    font-size: 11px;
    font-weight: bold;
    cursor: pointer;
}

.button:hover {
    background: #d8ff80;
}

.full-button {
    width: 100%;
    margin-top: 10px;
}

/* REGISTRATION */

.progress {
    display: flex;
    justify-content: space-between;
    font-size: 9px;
    letter-spacing: 1px;
    margin: 8px 0;
    color: var(--muted);
}

.progress b {
    color: var(--lime);
}

.progress-line {
    height: 4px;
    background: #303650;
    border-radius: 10px;
    margin-bottom: 20px;
}

.progress-line div {
    width: 50%;
    height: 100%;
    background: var(--lime);
    border-radius: 10px;
}

.form-title {
    font-size: 26px;
    margin-bottom: 5px;
}

.mini-event {
    display: flex;
    align-items: center;
    gap: 10px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 15px;
    padding: 12px;
    margin: 18px 0;
}

.mini-event .icon {
    font-size: 16px;
}

.mini-event div:nth-child(2) {
    flex: 1;
}

.mini-event strong {
    display: block;
    font-size: 11px;
}

.mini-event small {
    display: block;
    color: var(--muted);
    font-size: 9px;
    margin-top: 5px;
}

.mini-event > span {
    background: #29351e;
    color: var(--lime);
    padding: 6px 9px;
    border-radius: 20px;
    font-size: 8px;
    font-weight: bold;
}

form {
    display: flex;
    flex-direction: column;
    gap: 9px;
}

label {
    font-size: 10px;
    color: #c4cadb;
}

input,
select {
    width: 100%;
    height: 40px;
    background: #131a2d;
    border: 1px solid var(--border);
    border-radius: 11px;
    padding: 0 12px;
    color: white;
    font-size: 11px;
    outline: none;
}

input:focus,
select:focus {
    border-color: var(--lime);
}

input::placeholder {
    color: #737c95;
}

select option {
    background: var(--bg);
}

.hint {
    color: var(--muted);
    font-size: 10px;
    margin: 8px 0;
}

/* CONFIRMATION */

.confirmation {
    text-align: center;
    padding-top: 35px;
}

.success-icon {
    width: 65px;
    height: 65px;
    background: var(--lime);
    color: #101609;
    border-radius: 50%;
    display: grid;
    place-items: center;
    font-size: 38px;
    font-weight: bold;
    margin: 0 auto 25px;
    box-shadow: 0 0 0 12px #c7fa521a;
}

.success-label {
    color: var(--lime);
    font-size: 9px;
    letter-spacing: 1.3px;
    font-weight: bold;
    margin-bottom: 10px;
}

.confirmation h1 {
    font-size: 25px;
}

.center {
    text-align: center;
    margin: 12px 0 20px;
}

.ticket {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 18px;
    overflow: hidden;
    text-align: left;
    margin-bottom: 15px;
}

.ticket-header {
    background: #1c2542;
    padding: 13px;
    display: flex;
    justify-content: space-between;
    font-size: 9px;
    letter-spacing: 1px;
}

.ticket-header b {
    color: var(--lime);
}

.ticket-content {
    padding: 15px;
}

.ticket-content h2 {
    font-size: 18px;
    margin-bottom: 5px;
}

.ticket-content p {
    color: var(--muted);
    font-size: 10px;
}

.ticket-details {
    display: flex;
    justify-content: space-between;
    border-top: 1px solid var(--border);
    margin-top: 15px;
    padding-top: 12px;
    gap: 8px;
}

.ticket-details small {
    display: block;
    color: var(--muted);
    font-size: 8px;
    margin-bottom: 6px;
}

.ticket-details strong {
    font-size: 10px;
}

.day-card {
    display: flex;
    align-items: center;
    gap: 12px;
    text-align: left;
    background: var(--card);
    border: 1px solid var(--border);
    padding: 13px;
    border-radius: 15px;
    margin-bottom: 15px;
}

.day-card strong {
    font-size: 11px;
}

.day-card p {
    color: var(--muted);
    font-size: 9px;
    line-height: 1.5;
    margin-top: 5px;
}

/* RESPONSIVE */

@media (max-width: 800px) {
    body {
        padding: 15px;
    }

    .app-container {
        flex-direction: column;
        align-items: center;
    }

    .phone {
        width: min(100%, 390px);
        min-height: 750px;
    }
}

@media (max-width: 400px) {
    body {
        padding: 0;
        background: var(--bg);
    }

    .phone {
        width: 100%;
        border: none;
    }
}
</style>
</head>

<body>

<div class="app-container">

    <!-- SCREEN 1: EVENT DETAILS -->
    <section class="phone" id="event">

        <div class="status-bar">
            <span>9:41</span>
            <span>◆ ▰ ▰</span>
        </div>

        <header class="header">
            <span>←</span>
            <h3>Event details</h3>
            <span class="share">♧</span>
        </header>

        <main class="content">

            <div class="poster">
                <p>STUDENT SKILLS SUMMIT</p>
                <h1>Future<br>Ready</h1>
                <div class="poster-bottom">
                    <span>BENGALURU, INDIA</span>
                    <span>2026</span>
                </div>
                <div class="poster-art">◇</div>
            </div>

            <div class="event-info">
                <div class="info-item">
                    <div class="icon">▦</div>
                    <div>
                        <strong>Saturday, 21 November 2026</strong>
                        <small>10:00 AM – 4:00 PM IST</small>
                    </div>
                </div>

                <div class="info-item">
                    <div class="icon">⌖</div>
                    <div>
                        <strong>Bangalore International Centre</strong>
                        <small>Domlur, Bengaluru, Karnataka</small>
                    </div>
                </div>
            </div>

            <div class="heading">
                <h3>What you'll learn</h3>
                <span>FOR STUDENTS</span>
            </div>

            <p class="description">
                A hands-on day for Class 11–12 and college students
                exploring their next steps.
            </p>

            <div class="schedule">
                <div><b>10:00 AM</b> Career pathways panel</div>
                <div><b>11:30 AM</b> Design thinking workshop</div>
                <div><b>02:00 PM</b> Build your first portfolio</div>
            </div>

            <p class="note">No prior experience needed.</p>

        </main>

        <footer class="bottom">
            <div class="admission">
                <small>ADMISSION</small>
                <h2>Free</h2>
            </div>
            <a href="#registration" class="button">Register free →</a>
        </footer>

    </section>


    <!-- SCREEN 2: REGISTRATION -->
    <section class="phone" id="registration">

        <div class="status-bar">
            <span>9:41</span>
            <span>◆ ▰ ▰</span>
        </div>

        <header class="header">
            <a href="#event" style="color:white;text-decoration:none;">←</a>
            <h3>Registration</h3>
        </header>

        <main class="content">

            <div class="progress">
                <b>01 / 02</b>
                <span>ATTENDEE DETAILS</span>
            </div>

            <div class="progress-line">
                <div></div>
            </div>

            <h1 class="form-title">Reserve your seat</h1>

            <p class="description">
                One free student pass per attendee.
            </p>

            <div class="mini-event">
                <div class="icon">◫</div>
                <div>
                    <strong>Future Ready 2026</strong>
                    <small>21 Nov · 10:00 AM IST · Bengaluru</small>
                </div>
                <span>FREE</span>
            </div>

            <form action="#confirmation">

                <label>Full name</label>
                <input type="text" placeholder="Enter your full name" required>

                <label>Email address</label>
                <input type="email" placeholder="Enter your email" required>

                <label>School or college</label>
                <input type="text" placeholder="Enter your institution" required>

                <label>Education level</label>
                <select required>
                    <option value="">Select education level</option>
                    <option>Class 11</option>
                    <option>Class 12</option>
                    <option>Undergraduate</option>
                    <option>Postgraduate</option>
                </select>

                <p class="hint">
                    ✉ We'll send your student pass to this email address.
                </p>

                <button type="submit" class="button full-button">
                    Confirm registration →
                </button>

            </form>

        </main>

    </section>


    <!-- SCREEN 3: CONFIRMATION -->
    <section class="phone" id="confirmation">

        <div class="status-bar">
            <span>9:41</span>
            <span>◆ ▰ ▰</span>
        </div>

        <header class="header">
            <a href="#event" style="color:white;text-decoration:none;">×</a>
            <h3>Confirmation</h3>
        </header>

        <main class="content confirmation">

            <div class="success-icon">✓</div>

            <p class="success-label">REGISTRATION COMPLETE</p>

            <h1>You're registered!</h1>

            <p class="description center">
                Your free student pass is ready.
                A copy has been sent to your email.
            </p>

            <div class="ticket">

                <div class="ticket-header">
                    <span>STUDENT PASS</span>
                    <b>FR26-0148</b>
                </div>

                <div class="ticket-content">

                    <h2>Future Ready 2026</h2>

                    <p>
                        Bangalore International Centre, Bengaluru
                    </p>

                    <div class="ticket-details">

                        <div>
                            <small>ATTENDEE</small>
                            <strong>Student Name</strong>
                        </div>

                        <div>
                            <small>WHEN</small>
                            <strong>21 Nov · 10:00 AM IST</strong>
                        </div>

                    </div>

                </div>

            </div>

            <div class="day-card">

                <div class="icon">▦</div>

                <div>
                    <strong>On the day</strong>
                    <p>
                        Check-in opens at 9:30 AM IST.
                        Show this pass and your student ID
                        at the entrance.
                    </p>
                </div>

            </div>

            <a href="#event" class="button full-button">
                Back to event
            </a>

        </main>

    </section>

</div>

</body>
</html>

'''

## OUTPUT:
![alt text](<Screenshot 2026-12-13 204835.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
