## Web Server
Silojs can be ran as a web server in existing projects or Silojs applications.

To start the silo server change to root directory of your project and run `silo start`.

### Static Assets
Silojs will use `public` as the document root if the directory exists.
All static html pages, images, fonts, etc. should be stored in the `public` directory.


### Reacrt Component Rendering
Silojs is bundled with `@silo/react-ssr` middleware which performs server side rendering on React components. 
This feture is disabled by default. To use `react-ssr` specify the path to the React components directory.

`silo start --components src/components`

After specifying the `--components` option, any files ending in `.js` or `.jsx` will be indexed for server side rendering
and static site generation.


 