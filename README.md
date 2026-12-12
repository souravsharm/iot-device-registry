# Browser-based IoT device registry

Register a device under a user’s name and view the saved devices in a table. The registry runs in the browser using JavaScript, jQuery and local storage.

## How it works

[The registration form](registry/register.html) collects the user and device names. [The script](registry/app.js) appends each pair to the local `devices` collection and opens [the device list](registry/device-list.html).

## Try it locally

Serve the repository from a local web server, then open `registry/register.html`. Add two devices, reload the list and check that both entries remain. Records are specific to that browser and origin. Clearing site data removes them.
