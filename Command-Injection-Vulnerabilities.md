# Command Injection Vulnerabilities

Semicolons (";") act as a critical resource in injection attacks, since they can separate commands from each other.

Below is a web application using grep to search through a text file.
Using the semicolon (picture 2), we can run separate commands, or using the pipe symbol, we could run just the command.
<img width=50% alt="Screenshot 2025-09-12 at 10 32 49 AM" src="https://github.com/user-attachments/assets/f88702ac-22e8-4a98-9370-1d3334fb1432" />
<img width=50% alt="Screenshot 2025-09-12 at 10 38 18 AM" src="https://github.com/user-attachments/assets/aeafde04-4480-4e23-a934-46f7c3892d70" />
