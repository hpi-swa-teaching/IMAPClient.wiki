# Example Usage: UI
Open the UI using the following command: `ICLoginDialog open.` Fill in your credentials and log in. In the Folder Overview, click a folder in the left pane to request the headers of all emails in that folder. The emails of that folder are then displayed in the right pane. Double-click an email to open a seperate window.

# Example Usage: Framework-style
Open a workspace and use the following commands to use the framework:

    endpoint := ICEndPoint new.
    endpoint ssl: false.
    endpoint connectTo: 'host adress' on: 143.
    endpoint login: 'username' using: 'password'.
    endpoint listAllFolders.
    endpoint rootFolder displayOnTranscript.

    inbox := endpoint rootFolder childFolders first.
    inbox fetchHeaders.
    inbox emails do: [ :each | each retrieveBody.
        Transcript show: each ]
