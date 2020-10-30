# Creating HTML voice widgets for the SEPIA client

## Introduction

So called **view frames** have been a tool available to the SEPIA cross-platform HTML client for a long time. They are used to display the tutorial and various settings pages where HTML content is dynamically loaded from files placed inside the client folder.  
Since **v0.23.0** the cross-platform HTML client (included in SEPIA-Home v2.5.1) has support for improved **custom view frames** that now fully integrate into the event-queue of the client. That means they have direct access to the microphone, to the client states (recording, talking, loading, etc.) and can manipulate the input text **before** it is sent to the SEPIA server. In addition the HTML files that contain the frame code can now be **loaded from a specific client folder AND from the SEPIA server**. There is a **new command** available via the Teach-UI called `control custom frame` that can be used open, close and control one of those frames.  
Old and new features combined make view frames a powerful tool now to create a custom voice widget.
