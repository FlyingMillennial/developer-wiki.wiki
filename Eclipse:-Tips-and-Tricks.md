### Eclipse + Tomcat
- Figure out where the actual built classes are stored by eclipse
- Project > Clean is the "hit it with a wrench" option for clearing out ECLIPSE'S stuff
- Server > Clean cleans out the server and republishes it from eclipse
- A gotcha happens when eclipse doesn't correctly build everything, so nothing really gets deployed to Tomcat (but the server starts fine).  Cleaning out the Project from Eclipse and then cleaning the server gets everything back on solid ground.