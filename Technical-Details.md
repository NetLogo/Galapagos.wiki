**NetLogo Web** is composed of two components (each of which is also coincidentally made up of two components).  
* There is the **Tortoise** project, which includes a NetLogo compiler and engine for running models in Javascript.  
* There is also the **Galapagos** project, which includes a view known as **Beak** for displaying models graphically in a web browser, as well as a web site for allowing users to select models (among other things).  

More information on the Tortoise architecture and technical details is available on the [Tortoise repository wiki](https://github.com/NetLogo/Tortoise/wiki/Architecture).  

## Galapagos

* Galapagos utilizes the [Play 2 web framework](https://playframework.com/) for hosting web pages, assets (like models), and also web services.
* All Galapagos pages use basic HTML and CSS for display and styling.  
* A NetLogo model uses several pieces to load, run, and display:
  * The Tortoise compiler is used to generate runnable Javascript from NetLogo code.
  * The Tortoise engine is used as a "runtime library" for executing model logic.  
  * The view for models, Beak, is written in CoffeeScript to process display updates and to handle user interaction.
  * [Ractive.js](https://ractive.js.org/) is used to specify user-interface components, such as widgets.
  * [Highcharts](https://www.highcharts.com/) is used for plotting.  

One interesting wrinkle for netlogoweb.org: instead of running a web server using the Play framework, when deploying for production we take a static snapshot of the necessary pages and files as rendered by Play and host those.  This helps keeps the actual production version of NetLogo Web running quickly and simply, while using few computing resources.  See [[Static Tortoise]] for more information on the process.  