# Embedded Media Player

The embedded media player is a modular component of the [SEPIA Client app](https://github.com/SEPIA-Framework/sepia-html-client-app) (v0.24+) that integrates fully into the client media and controls interface. It is typically used to play streaming music or videos.

## How to Customize

There is one default media player widget and a few selected widgets for specific services. All of them can easily be customized just by editing/replacing the small HTML file located inside the [web folder](https://github.com/SEPIA-Framework/sepia-assist-server/tree/master/Xtensions/WebContent) (`Xtensions/WebContent/widgets/`) of the [SEPIA Assist-Server](https://github.com/SEPIA-Framework/sepia-assist-server).  
  
The client will load the widgets on-demand directly from your own server. This enables you to install updates or fixes in a more convenient way and enable them for all your clients at the same time.
