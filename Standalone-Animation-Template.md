1. Grab the module template, and do the usual setup work. (rename it, bower update, add output file for the activity file, change the title, etc.)
2. Delete the Title and Ending pages from index.kit. Create the single page that you want to work on, and add it to index.kit.
3. To make the code run immediately (no scrolling required), call the main activity coffeescript from the scripts.coffee file. Example - Under Pages:

`# @codekit-prepend 'pages/piston-seal-activity/piston-seal-purpose-activity.coffee'`

