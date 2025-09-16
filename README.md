Bug report.

Bug 1305409 – Error 500 on Taskcluster tasks

Bug 1305409 Summary
Taskcluster jobs were intermittently failing with HTTP 500 errors when uploading artifacts (like log files) to S3. 
This caused broken automation runs across multiple platforms. The issue was not consistently reproducible and eventually stopped occurring,
so it was closed with the resolution WORKSFORME.

https://bugzilla.mozilla.org/show_bug.cgi?id=1305409

[1.docx](https://github.com/user-attachments/files/22370588/1.docx)
