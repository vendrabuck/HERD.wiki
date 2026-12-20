# What HERD is

HERD is a booking system for a company's shared test equipment. It shows what exists, who has it, and when it is free.

If you have ever booked a conference room at work, you already understand most of it. HERD does the same thing for a room full of expensive test equipment, and it can also connect the equipment together for you.

## The problem it solves

Companies keep rooms full of expensive test equipment that their engineers share. Most of the time nobody can say what is in the room, who is using it, or when it will be free. HERD answers those questions, and lets an engineer book the equipment and have it connected from their desk.

Without something like HERD, the answers live in a spreadsheet or in one person's head. An engineer who needs equipment spends days finding out who has it. People hold on to equipment they are not using, because nothing promises it will be there when they need it again. The person who pays for the lab cannot show how much of it is used.

## What a person does with it

- **Look.** Open a web page and see the equipment you are allowed to use.
- **Book.** Reserve what you need for a set time. If something is taken, HERD says when it is free again.
- **Connect.** Draw how the pieces should be joined. HERD sets up those connections through the lab's own switches, so nobody walks into the lab to move a cable.
- **Ask in plain words.** Describe what you need and an AI assistant proposes a setup from the equipment that is free. A person reviews it before anything is booked.
- **Report.** See how the lab is used by person, by device, by group, and by day, and export the figures to a spreadsheet.

## Who gets something out of it

- An engineer books equipment without asking around.
- A lab manager stops being the only person who knows where everything is.
- The person who signs for the lab's budget gets usage figures to bring to the planning meeting.

## What it costs

Nothing. HERD is open source under the Apache 2.0 license. A company runs it on its own server.

## What it does not do

- It does not move physical cables. Equipment is cabled into the lab's switches once, by a person. After that HERD makes the connections through those switches.
- It only knows about work done through HERD. If someone logs in to a device directly, HERD does not see it, and its usage figures say so.
- The AI assistant needs an AI model that your company connects to it.
- HERD reaches each kind of equipment through a small piece of software called a driver. A lab supplies the driver for its own equipment, and the [driver guide](https://github.com/vendrabuck/HERD/blob/main/docs/DRIVERS.md) explains how.
- It is not a security product.

## See it

- [The user manual](https://vendrabuck.github.io/HERD/manual/), with real screenshots.
- [The latest release](https://github.com/vendrabuck/HERD/releases/latest).
- [How to start it](https://github.com/vendrabuck/HERD#quickstart). Someone comfortable with Docker can have it running in about 15 minutes.
- [The code](https://github.com/vendrabuck/HERD).

HERD is designed and built by Lane Nelms ([LinkedIn](https://www.linkedin.com/in/lane-nelms/), [GitHub](https://github.com/vendrabuck)). Questions are welcome as [issues](https://github.com/vendrabuck/HERD/issues).
