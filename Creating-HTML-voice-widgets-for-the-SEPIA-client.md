# Creating HTML voice widgets for the SEPIA client

## Introduction

So called **view frames** have been a tool of the SEPIA cross-platform HTML client for a long time. They are used to display the tutorial and various settings pages by loading content dynamically from HTML files placed inside the client folder.  
Since **v0.23.0** the cross-platform HTML client (included in SEPIA-Home v2.5.1) now has support for improved **custom view frames** that fully integrate into the event-queue of the client. That means they have direct access to the microphone, to the client states (recording, talking, loading, etc.) and can manipulate the input text **before** it is sent to the SEPIA server. In addition the HTML files that contain the frame code can now be **loaded from a specific client folder AND from the SEPIA server** using a **new command** available via the Teach-UI called `control custom frame`.  
All this features combined make custom view frames a powerful new tool to create custom **voice widgets**.
