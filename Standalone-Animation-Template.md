The following only applies to v1 modules! If you're using a v2 module, the steps will be slightly different. This is a reminder that this wiki needs to be updated after v2 is finished and released.

1. Grab the module template, and do the usual setup work. (rename it, bower update, add output file for the activity file, change the title, etc.)
2. Delete the Title and Ending pages from index.kit. Create the single page that you want to work on, and add it to index.kit.
3. To make the code run immediately (no scrolling required), call the main activity coffeescript from the scripts.coffee file. Example - Under Pages:

`# @codekit-prepend 'pages/piston-seal-activity/piston-seal-purpose-activity.coffee'`

